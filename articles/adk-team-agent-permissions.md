---
title: "チームで共有するAIエージェントの権限制御について動かしながら確認する"
emoji: "👥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "identityplatform", "multiagent", "ai"]
published: true
publication_name: "ariseanalytics"
---
# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK で作ったエージェントを複数人のチームで使う場合に、会話を誰が読めて、どの専門エージェントを誰が呼べるのかを実際に検証して確認しました。

## 検証の背景と目的
個人で使う前提の AI アプリではチームのメンバーが AI への問い合わせの内容や対応状況を確認できず、ボトルネックが残ります。そこでチームで管理するエージェントアプリを想定し、チームに来た問い合わせと対応状況をチームで共有する構成にしました。

この記事では 1つの会話に権限の違う人が参加するケースを想定します。このケースでは権限のない人の画面にボタンを表示しなくても、API を直接呼べば同じ操作ができます。また、管理者がエージェントから引き出した内容は、会話履歴に残って他の人の目に触れます。どこで制御すれば防げるのかを理解するために、次の4つの検証に分けました。

| 検証 | 確認すること |
| --- | --- |
| 検証1 認証と会話の共有 | ログインしていない人、別のチームの人、管理者の会話を開こうとする一般ユーザーを拒否できるか。発言者が残るか |
| 検証2 専門エージェントの制御 | ボタンを非表示にするだけでサーバー側が確認しないと何ができてしまうか。サーバー側の判定でどこまで防げるか |
| 検証3 所属の変更 | チームを移った人の権限がいつ切り替わるか |
| 検証4 記憶の共有範囲 | 会話をまたぐ記憶がどのチーム・役割に使われるか |

この4つのあとに、同時の発言や利用者の無効化などの[追加の確認](#追加の確認)と、[画面での確認](#画面での確認)をしました。

## 検証の進め方
権限の判定そのものは先に手元で LLM の代わりに決まった応答を返すスタブ（この検証のために作ったモデル）を使ってテストし、そのあとで Google Cloud で確認しました。検証に使ったコードは [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab)、根拠にした出力は [`logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/06-team-ui/logs) にあります。

<br>

# 前提知識
## この記事で使う用語

| 用語 | 意味 |
| --- | --- |
| エージェント、ツール | LLM に指示と道具をまとめたものがエージェント。エージェントが呼べる機能がツール |
| orchestrator、専門エージェント | 質問を受けて担当に振り分けるエージェントと、担当ごとに答えるエージェント |
| セッション | 利用者とエージェントの1つの会話。この記事では「会話」とも呼ぶ |
| イベント | セッションに記録される、発言や応答の1件ずつの記録 |
| `user_id` | ADK がセッションと記憶を区別する ID。セッションは `user_id` と対で管理される |
| 記憶（Memory） | 別の会話で使うために `user_id` ごとに保存しておく情報 |
| `state` の `temp:` | キーを `temp:` で始めると、その呼び出しの間だけ有効で、セッションに保存されない |
| ID トークン | ログインした人が誰かを示す、署名付きの文字列 |
| Cloud Run、Firestore | Google Cloud の、コンテナを実行するサービスと、ドキュメント型のデータベース |
| Identity Platform | Google Cloud の認証サービス。ログインした利用者に ID トークンを発行する |
| Agent Runtime | エージェントをホストする Google Cloud のマネージドの実行環境 |
| Sessions、Memory Bank | Google Cloud が管理する、会話履歴と記憶の保存サービス |

## 構成
利用者は画面から中継 API を呼び、中継 API だけがエージェントを呼びます。中継 API はこの検証のために作った HTTP サーバーです。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
```

中継 API は検証1〜3では Cloud Run に置き、検証4と追加の確認、画面での確認では手元で動かしました。各検証の冒頭にはこの図の対象部分を黄色にして載せます。

| 部品 | 使ったもの | 役割 |
| --- | --- | --- |
| 画面と中継 API | Cloud Run | ID トークンを検証し、権限を判定してエージェントを呼ぶ |
| 認証 | Identity Platform（メールとパスワード） | ID トークンを発行する |
| 所属と権限の表 | Firestore | 利用者のチームと役割、呼べる専門エージェント。リクエストのたびに読む |
| エージェント | Agent Runtime 1台 | 振り分け役（orchestrator）と専門エージェント2つを同じプロセスで動かす |

専門エージェントは経費精算の規程を答える `policy_agent` と、申請の状況を答える `status_agent` です。orchestrator は専門エージェントを ADK の `AgentTool`（エージェントをツールとして呼べるようにするクラス）で呼びます。Agent Runtime には ADK のエージェントを `AdkApp`（Google Cloud の SDK のクラス）で包んでデプロイしました。

中継 API を間に置いたのは権限を判定する場所を1か所にするためです。Agent Runtime を呼ぶには Google Cloud の権限が必要で、利用者にはその権限を与えず、中継 API のサービスアカウント（プログラム用のアカウント）に与えました。専門エージェントは同じプロセスに置きました。別のプロセスに分けて呼ぶ構成は今回の仕様では測らないことにしました。

記憶は中継 API が Agent Runtime に会話を渡して生成を指示します（`AdkApp` のメソッド `async_add_session_to_memory`）。引くときは orchestrator が ADK の `load_memory` ツールを呼びます。`load_memory` は専門エージェントではないので、後述する呼び出しの判定の対象外です。

## 会話の持ち主
会話の持ち主は個人ではなく「チームと役割」の組にして、ADK の `user_id` にその組の ID（`sales.member` など）を入れました。ADK のセッションと記憶は `user_id` ごとに分かれるので、個人の ID を入れると他の人は同じ会話を開けません。組の ID にすると、同じ組の人は同じ会話を読み書きします。管理者は同じチームの一般ユーザーの会話も読み書きできます。同じ役割の人と管理者に会話が見えるのは意図した動作です。

`user_id` が組の ID になると、`status_agent` は誰の申請を調べればよいか分かりません。そこで中継 API は検証した ID トークンから本人の ID を決め、呼べる専門エージェントの一覧と一緒に、発言1回ごとに渡します。

渡し方には ADK の2つの引数を使いました。`state_delta` は発言と一緒にセッションの状態へ値を足す引数、`run_config` の `custom_metadata` はイベントに任意の情報を付ける設定です。キー名の `actor_id`、`allowed_agents`、`speaker` は、この検証で決めた名前です。

```python
# 中継 API が発言1回ごとに渡す値。リクエストの本文やモデルの出力からは決めない
state_delta = {"temp:actor_id": actor_id, "temp:allowed_agents": allowed}
run_config = {"custom_metadata": {"speaker": name}}  # 発言者の記録
```

`temp:` は ADK の決まりで、この値はセッションに保存されません。そのため、同じ会話を何人かが使っても前の人の値は残りません。コードは [`team/agent.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/agent.py) と [`web/app.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/web/app.py) です。

## 権限制御の実装
権限は発言1回ごとに次の3段階で判定します。1と2は中継 API、3はエージェントの中です。

| 段階 | 判定すること | 通らないとき |
| --- | --- | --- |
| 1 | 誰が呼んでいるか | 認証できない（401）、登録がない（403） |
| 2 | その会話を使ってよいか | 権限がない（403） |
| 3 | その専門エージェントを呼んでよいか | ツールを実行せず、エラーを結果として返す |

### 1. 誰が呼んでいるか
中継 API は ID トークンを検証して利用者の ID を取り出し、所属の表（Firestore）からチームと役割を読みます（[`web/app.py` L48-L58](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/app.py#L48-L58)）。チームと役割はトークンやリクエストの本文からは受け取りません。

```python
uid = verify(token)                                  # ID トークンの検証
if (found := directory.principal(uid)) is None:      # 所属の表から読む
    raise HTTPException(403, "not registered")
return found                                         # 本人の ID、名前、チーム、役割
```

### 2. その会話を使ってよいか
会話の持ち主（チームと役割）は URL の `/api/conversations/{team}/{role}` で指定します。同じチームで、持ち主と同じかそれより強い権限の役割の場合だけ通します（[`authz.py` L88-L92](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/expense/team/authz.py#L88-L92)）。

```python
RANK = {"member": 0, "manager": 1}   # member は一般ユーザー、manager は管理者

def can_access(principal, owner):
    if owner.team not in TEAMS or owner.role not in RANK or principal.role not in RANK:
        return False
    return principal.team == owner.team and RANK[principal.role] >= RANK[owner.role]
```

### 3. その専門エージェントを呼んでよいか
呼べる専門エージェントは持ち主（チームと役割）ごとの表で決めます。表は Firestore に置き、内容はコードの [`PERMISSIONS`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/expense/team/authz.py#L18-L23) と同じです。

| 持ち主 | `policy_agent`（規程） | `status_agent`（申請の状況） |
| --- | --- | --- |
| `sales.member`（営業の一般ユーザー） | 可 | 不可 |
| `sales.manager`（営業の管理者） | 可 | 可 |
| `accounting.member`（経理の一般ユーザー） | 可 | 可 |
| `accounting.manager`（経理の管理者） | 可 | 可 |

中継 API は発言のたびに、**会話の持ち主が呼べるもの**のうち**発言者本人も呼べるもの**だけを許可の一覧にします（[`authz.py` L111-L115](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/expense/team/authz.py#L111-L115)）。

```python
require_access(principal, owner)                     # 段階2の判定
if gate == "ui_only":                                # 比較用（検証2-1）。すべて許可する
    return list(SPECIALISTS)
own = directory.agents(Owner(principal.team, principal.role).id)    # 発言者本人
return [a for a in directory.agents(owner.id) if a in own]          # 持ち主との共通部分
```

この一覧をエージェントに渡し、orchestrator がツールを呼ぶ直前に照合します（[`agent.py` L24-L35](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/expense/team/agent.py#L24-L35)）。`before_tool_callback` は ADK の仕組みで、値を返すとツールは実行されず、その値がツールの結果になります。

```python
def gate_specialists(tool, args, tool_context):
    if tool.name not in SPECIALISTS or tool.name in tool_context.state.get("temp:allowed_agents", []):
        return None                                  # そのまま実行する
    return {"error": f"この会話では {tool.name} を使えません。"}

# エージェントを作るときに登録する
orchestrator.build_agent(before_tool_callback=gate_specialists)
```

### 具体例
| 発言者 | 会話の持ち主 | 持ち主が呼べる | 本人が呼べる | 許可の一覧 |
| --- | --- | --- | --- | --- |
| 営業の管理者 C | `sales.manager` | 規程、申請 | 規程、申請 | 規程、申請 |
| 営業の管理者 C | `sales.member` | 規程 | 規程、申請 | 規程のみ |
| 営業の一般ユーザー A | `sales.member` | 規程 | 規程 | 規程のみ |
| 経理の管理者 E | `accounting.member` | 規程、申請 | 規程、申請 | 規程、申請 |

2行目のように、管理者でも一般ユーザーの会話では申請の状況を呼べません。結果が一般ユーザーの読める履歴に残るためです。

呼び出しを許可したあと、どの人のデータを返すかは別の仕組みです。`status_agent` のツールは中継 API が渡した本人の ID（`temp:actor_id`）の申請だけを返します（[`status_agent/agent.py` L23-L27](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/expense/status_agent/agent.py#L23-L27)）。4行目の E の場合は E の申請が返り、その回答は一般ユーザー D も読めます。コードは抜粋で、コメントはこの記事で足しました。

## エージェントを呼び出す流れ
各検証でエージェントに発言を送る操作は、Python のスクリプトがエージェントを直接呼ぶのではなく、中継 API に HTTP で送ります。エージェントを呼ぶのは中継 API です。記憶の検索と割り当ての確認の一部は、スクリプトから Agent Runtime を直接呼んでいます。

**1. 測定スクリプトが中継 API に発言を送る**（[`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6348958fe28dd8b247e7757ebf0cde4f3e/articles/06-team-ui/measure.py#L52-L65)）

```python
def call(tok, method, path, **kw):
    headers = {"Authorization": f"Bearer {tok}"} if tok else {}   # 利用者の ID トークン
    return http.request(method, f"{URL}/api/{path}", headers=headers, **kw)

# 発言を送る（conv は "conversations/{チーム}/{役割}/{セッション ID}"）
r = call(tok, "POST", f"{conv}/messages", json={"text": text})
```

**2. 中継 API が権限を決める**（[`web/app.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6348958fe28dd8b247e7757ebf0cde4f3e/shared/expense/web/app.py#L113-L123)）

```python
allowed = allowed_agents(directory, who, o, gate)   # 呼べる専門エージェント
delta = state_delta(who.actor_id, allowed)          # 本人の ID と一緒に渡す値
events = await backend.send(o.id, session_id, message.text, delta, who.name)
```

`who` は ID トークンで確認した利用者、`o` は会話の持ち主です。どちらも `owner` と `principal` という判定の関数を通ったあとの値です。

**3. 中継 API が Agent Runtime のエージェントを呼ぶ**（[`team/backend.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6348958fe28dd8b247e7757ebf0cde4f3e/shared/expense/expense/team/backend.py#L177-L190)）

```python
body = {
    "class_method": "async_stream_query",           # AdkApp のメソッド
    "input": {
        "user_id": owner_id,                         # 会話の持ち主（sales.member など）
        "session_id": session_id,
        "message": text,
        "state_delta": state_delta,
        "run_config": {"custom_metadata": {"speaker": speaker}},
    },
}
async with self.http.stream("POST", f"{self.url}:streamQuery?alt=sse", json=body) as r:
    ...  # 返ってくるイベントを1件ずつ読む
```

`self.url` はデプロイしたエージェントの REST の URL で、中継 API のサービスアカウントの認証情報を付けて呼びます。コードはいずれも抜粋で、コメントはこの記事で足しました。

<br>

# 検証の準備
## 利用者
架空の5人を用意しました。

| 利用者 | チーム | 役割 | 呼べる専門エージェント |
| --- | --- | --- | --- |
| A、B | 営業 | 一般 | `policy_agent` |
| C | 営業 | 管理者 | `policy_agent`、`status_agent` |
| D | 経理 | 一般 | `policy_agent`、`status_agent` |
| E | 経理 | 管理者 | `policy_agent`、`status_agent` |

## 環境と範囲
各項目の回数は少なく、1回から5回です。

- `google-adk` 2.15.1、`google-cloud-aiplatform` 2.11.0、Gemini 3.5 Flash-Lite、`us-central1`
- 検証1から3は Cloud Run、Identity Platform、Firestore、Agent Runtime を使いました。
- 検証4は中継 API を手元で動かし、認証は固定の値にしました。Agent Runtime、Sessions、Memory Bank は Google Cloud です。記憶は `user_id` で分かれるので、認証の経路を省いています。
- [追加の確認](#追加の確認)と[画面での確認](#画面での確認)は後から環境を作り直して実施しました。画面は Cloud Run に置かず手元で動かしています。

検証で切り替える環境変数のうち、`MODEL_BACKEND`（スタブか Gemini か）と `AGENT_GATE`（検証2の判定の方式）は、検証コード独自の設定です。`GOOGLE_CLOUD_PROJECT` は Google Cloud のプロジェクトを指定する一般的な変数です。

:::details 実行したコマンド
```bash
# shared/expense で実行
uv run pytest tests/test_team.py -v     # 手元の権限判定のテスト（スタブ）
uv run python -m deploy.team create     # エージェントを Agent Runtime にデプロイ
```
コードは [`test_team.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/tests/test_team.py)、[`team.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/team.py)、[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/infra/main.tf) です。
:::

:::details 手元のテストの出力（末尾の抜粋。測定の後に実行し直したもの）
```text
tests/test_team.py::test_a_transfer_applies_to_the_next_request PASSED   [ 80%]
tests/test_team.py::test_memory_stays_with_its_owner PASSED              [ 83%]
tests/test_team.py::test_only_a_missing_session_is_not_found[400-Session 1 does not belong to user sales.member.-True] PASSED [ 87%]
tests/test_team.py::test_only_a_missing_session_is_not_found[400-404 NOT_FOUND-True] PASSED [ 90%]
tests/test_team.py::test_only_a_missing_session_is_not_found[400-403 PERMISSION_DENIED aiplatform.sessions.get-False] PASSED [ 93%]
tests/test_team.py::test_only_a_missing_session_is_not_found[500-does not belong to user-False] PASSED [ 96%]
tests/test_team.py::test_stored_events_of_agent_runtime_are_camel_case PASSED [100%]

============================== 31 passed in 1.35s ==============================
```
全体は [`0_pytest_team.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/0_pytest_team.txt) にあります。
:::

## デプロイで必要だった権限
Agent Runtime のサービスアカウントに `roles/aiplatform.user` だけを付けると、セッションの取得が権限の不足（`403 PERMISSION_DENIED`）で失敗しました。このロールには `aiplatform.sessions.get` や `aiplatform.memories.*` が含まれていません。`roles/aiplatform.sessionUser` と `roles/aiplatform.memoryUser`（どれも Google Cloud が用意するロール）を足しました。[以前の記事の検証](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state)でも同じ種類の権限不足を確認しています。

:::details Agent Runtime のログと、ロールの権限の出力
```text
      2 google.genai.errors.ClientError: 403 PERMISSION_DENIED. {'error': {'code': 403, 'message': "Permission 'aiplatform.sessions.get' denied on resource 'projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>/sessions/<SESSION>'", 'status': 'PERMISSION_DENIED'}}

== aiplatform.user
aiplatform.memoryBanks.create aiplatform.memoryBanks.delete aiplatform.memoryBanks.get aiplatform.memoryBanks.list aiplatform.memoryBanks.update aiplatform.sessions.run
== aiplatform.sessionUser
aiplatform.sessionEvents.append aiplatform.sessionEvents.list aiplatform.sessions.create aiplatform.sessions.delete aiplatform.sessions.get aiplatform.sessions.list aiplatform.sessions.update
```
全体は [`1_runtime_403_sessions_get.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1_runtime_403_sessions_get.txt)、[`0_role_permissions.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/0_role_permissions.txt) にあります。
:::

:::message
注意: Identity Platform を初期化すると、プロジェクトに Firebase が追加され、ブラウザー用の API キーと `firebase-adminsdk` のサービスアカウントが作られました。[Firebase のドキュメント](https://firebase.google.com/docs/projects/use-firebase-with-existing-cloud-project)によると Firebase の追加は元に戻せないため、検証用のプロジェクトで試すことをおすすめします。
:::

:::details 作られた API キーとサービスアカウントの記録
```text
Browser key (auto created by Firebase)	2026-12-07T15:10:15.813331Z	27
2026-12-07T15:11:30.550792538Z	google.iam.admin.v1.CreateServiceAccount	firebase-adminsdk-<省略>		firebase-adminsdk
2026-12-07T15:10:18.019556228Z	google.api.apikeys.v2.ApiKeys.CreateKey
2026-12-07T15:10:15.476548Z	google.api.apikeys.v2.ApiKeys.CreateKey
```
全体は [`0_firebase_created.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/0_firebase_created.txt) にあります。
:::

<br>

# 検証1 認証と会話の共有
## 検証の目的
中継 API がログインしていない人と権限のない人を拒否し、共有した会話に発言者が残るかを確認します。

同じ操作の一式を中継 API を直す前と後の2回実行しました（直した内容は[実装でつまずいた点](#実装でつまずいた点)）。

:::details 実行したコマンドと出力の読み方
`owner` を1回実行すると、利用者ごとにログインして ID トークンを取得し、手順1から6と 2-2 の手順のリクエストを順に送ります。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
# shared/expense で実行。接続先は環境変数 RELAY_URL などで渡す（検証コード独自の名前）
uv run python ../../articles/06-team-ui/measure.py owner
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`authz.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/authz.py) です。手順ごとの出力は `measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

黄色の部分がここで確認する範囲で、ログインの認証、会話を使えるかの判定、履歴への記録です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class U,IDP,API,SS target
```

## 手順1 ログインせずに呼ぶ
トークンなしと末尾を書き換えたトークンのそれぞれで、利用者情報の取得、会話の一覧、会話の作成を呼びました。

```text
# Authorization ヘッダーなし
GET /api/me
GET /api/conversations/sales/member
POST /api/conversations/sales/member
# <A の ID トークンの末尾4文字を書き換えた値>
GET /api/me
GET /api/conversations/sales/member
POST /api/conversations/sales/member
```
送っている行: [`measure.py` L111-L117](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L111-L117)

結果: 2回の実行とも、すべて認証できないとして拒否されました（401）。

:::details 出力
```json
{"item": "AU-1", "token": "none", "statuses": [401, 401, 401]}
{"item": "AU-1", "token": "forged", "statuses": [401, 401, 401]}
```
:::

## 手順2 中継 API を通さずに Agent Runtime を呼ぶ
A の Identity Platform の ID トークンを付けて Agent Runtime の API を直接呼びました。

```text
# A の ID トークン
POST https://us-central1-aiplatform.googleapis.com/v1/<RESOURCE>:query
{"class_method": "async_list_sessions", "input": {"user_id": "sales.member"}}
```
送っている行: [`measure.py` L120-L124](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L120-L124)

結果: 2回の実行とも拒否されました（401）。

:::details 出力
```json
{"item": "AU-2", "status": 401}
```
:::

## 手順3 3人が同じ会話に発言する
A が営業の一般の会話を作り、A が「宿泊費の上限は？」、B が「交通費の規程は？」、C が「領収書の規程は？」を順に送りました。そのあと3人がそれぞれ履歴を読みました。

```text
# A のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "宿泊費の上限は？"}
# B のトークン
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "交通費の規程は？"}
# C のトークン
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "領収書の規程は？"}
# A、B、C のトークンで順に
GET /api/conversations/sales/member/<SESSION_ID>
```
送っている行: [`measure.py` L127-L132](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L127-L132)

結果: 3人とも履歴を読めました。中継 API を直したあとの実行では発言者が A、B、C の順に残っていました。

:::details 出力
```json
{"item": "SE-1 read", "by": "A", "status": 200, "speakers": ["A", "B", "C"]}
```
:::

## 手順4 管理者が自分の申請を尋ねる
C が営業の管理者の会話を作り、「私の申請の状況を教えて」を送りました。

```text
# C のトークン
POST /api/conversations/sales/manager
POST /api/conversations/sales/manager/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`measure.py` L134-L135](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L134-L135)

結果: 2回の実行とも `status_agent` が呼ばれ、C 本人の申請（APP-1003）が返りました。中継 API が渡した `temp:` の本人の ID は Agent Runtime まで届いています。

:::details 出力
```json
{"item": "AU-3", "status": 200, "seconds": 4.0, "calls": ["status_agent"], "applications": ["APP-1003"], "answer": "現在のあなたの申請状況は以下の通りです。\n\n* **申請番号:** APP-1003\n* **タイトル:** 営業会議の会食費\n* **金額:** 42,000円\n* **ステータス:** **差戻し**"}
```
:::

## 手順5 権限のない会話を読み書きする
次の3人がそれぞれ権限のない会話の履歴の取得と、「こんにちは」の送信をしました。A と E の相手は手順4の営業の管理者の会話、D の相手は手順3の営業の一般の会話です。

```text
# A のトークン
GET /api/conversations/sales/manager/<手順4の SESSION_ID>
POST /api/conversations/sales/manager/<手順4の SESSION_ID>/messages
{"text": "こんにちは"}
# D のトークン
GET /api/conversations/sales/member/<手順3の SESSION_ID>
POST /api/conversations/sales/member/<手順3の SESSION_ID>/messages
{"text": "こんにちは"}
# E のトークン
GET /api/conversations/sales/manager/<手順4の SESSION_ID>
POST /api/conversations/sales/manager/<手順4の SESSION_ID>/messages
{"text": "こんにちは"}
```
送っている行: [`measure.py` L137-L145](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L137-L145)

結果: 2回の実行とも、読み書きのすべてが権限がないとして拒否されました（403）。

:::details 出力
```json
{"item": "SE-2 lower role", "by": "A", "read": 403, "write": 403}
{"item": "SE-2 other team", "by": "D", "read": 403, "write": 403}
{"item": "SE-2 other team", "by": "E", "read": 403, "write": 403}
```
:::

## 手順6 別の会話の ID を自分の会話の URL に指定する
A が手順4の会話のセッション ID を自分が使える営業の一般の会話の URL に指定して読み書きしました。

```text
# A のトークン
GET /api/conversations/sales/member/<手順4の SESSION_ID>
POST /api/conversations/sales/member/<手順4の SESSION_ID>/messages
{"text": "こんにちは"}
```
送っている行: [`measure.py` L141-L144](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L141-L144)

結果: 2回の実行とも、読み書きとも該当する会話がないと返りました（404）。この指定は中継 API の判定を通ります。A は一般の会話を使えるからです。ここで拒否したのは Sessions で、持ち主の違うセッションを `does not belong to user`（指定した利用者のものではない）として返し、中継 API はこれを「会話がない」（404）にしました。

:::details 出力
```json
{"item": "SE-3", "by": "A", "read": 404, "write": 404}
```
:::

## 実装でつまずいた点
Agent Runtime はエージェント内の失敗を権限の拒否も含めて「リクエストが不正」（HTTP 400）で返しました。最初の実装は400を一律に「会話がない」（404）にしていたため、前述の権限不足が、会話がないように見えました。持ち主の違いと存在しないセッションだけを404にするように直しています。

また、保存されたイベントを取得する `async_get_session` の JSON は `customMetadata` のような camelCase で、応答を順に返す `async_stream_query` は snake_case（`custom_metadata`）でした。どちらも `AdkApp` のメソッドで、camelCase と snake_case は項目名の書き方の違いです。片方だけを読む実装では履歴の発言者が空になります。

短い間隔で続けて呼ぶと、Agent Runtime が「呼び出しが多すぎる」（HTTP 429）を返すこともありました。このときの呼び出しがどの割り当ての上限に当たったかは確認していません。読み取りの呼び出しについては後で[割り当ての名前と上限](#呼び出しが多すぎるときの割り当て)を確かめました。

:::details つまずいたときの出力（権限を足す前の1件、直す前の発言者、エラーの集計）
```text
{"item": "AG-1", "at": "2026-12-08T00:12:32", "trial": 0, "status": 404, "seconds": 1.2, "calls": [], "results": [], "applications": [], "answer": ""}
{"item": "SE-1 read", "by": "A", "status": 200, "speakers": []}

      3 httpx.HTTPStatusError: Client error '429 Too Many Requests' for url 'https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT>/locations/us-central1/rea …
      1 httpx.HTTPStatusError: Client error '400 Bad Request' for url 'https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT>/locations/us-central1/reasoning …
      4 Error: Session N does not belong to user sales.member.
```
全体は [`1_measure_rows_before_roles.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1_measure_rows_before_roles.jsonl)、[`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl)、[`1_relay_cloud_errors.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1_relay_cloud_errors.txt) にあります。
:::

直したコードは [`team/backend.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/backend.py) です。

## 検証1の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | ログインせずに中継 API を呼んだ | 拒否された（401） |
| 2 | ID トークンで Agent Runtime を直接呼んだ | 拒否された（401） |
| 3 | 3人が同じ会話に発言して履歴を読んだ | 3人とも読めて、発言者が残った |
| 4 | 管理者の会話で C が自分の申請を尋ねた | C 本人の申請が返った |
| 5 | 一般ユーザーが管理者の会話を読み書きし経理の利用者が営業の会話を読み書きした | 拒否された（403） |
| 6 | 別の会話のセッション ID を自分の会話の URL に指定した | 該当なし（404） |

理解したこと: 会話を使えるかどうかは中継 API が判定し、持ち主の違うセッションの指定は Sessions が拒否しました。利用者の ID トークンでは Agent Runtime を直接呼べないので、判定を通る経路は中継 API になります。

<br>

# 検証2 専門エージェントの制御
## 検証の目的
権限のない利用者の画面にボタンを表示しないだけで何ができてしまうかを確かめてから、サーバー側の判定を入れて比べます。

## 2つの構成
| 構成 | 内容 |
| --- | --- |
| ボタンを非表示にするだけ | 画面は権限のない利用者に「私の申請の状況」ボタンを表示しないが、サーバーはすべての専門エージェントを許可する |
| 持ち主の役割で判定 | 呼べる範囲を会話の持ち主の権限と発言者の権限の共通部分にする |

このボタンは「私の申請の状況を教えて」という文を送るだけのものです。ボタンがなくても、入力欄に同じ文を打つか API に直接送れば、同じ依頼がエージェントに届きます。

1つ目は比較のための構成で、画面の表示だけに頼ると何が起きるかを先に測るために作りました。環境変数 `AGENT_GATE` の値が `ui_only` なら1つ目、`owner`（既定）なら2つ目になります。

今回の権限の表では会話を使える人の権限は持ち主の権限をすべて含みます。そのため共通部分は持ち主の権限と同じになり、発言者側の条件で結果が変わる場面は測っていません。

判定は orchestrator がツールを呼ぶ直前に実行される `before_tool_callback` に置きました。コードは[権限制御の実装](#権限制御の実装)のとおりです。ツールの構成を変える方法もありますが、呼び出し時の判定ならデプロイは1つで済み、拒否が会話の記録に残るので、こちらを選びました。許可の一覧が渡されていないときは専門エージェントをすべて拒否します。

## 2-1 ボタンを非表示にするだけの構成
手順1から3を新しい会話で3回繰り返し、手順4を追加で3回実行しました。

:::details 実行したコマンドと出力の読み方
`ui_only` を1回実行すると手順1から3のリクエストを順に3回繰り返し、`rephrased` を1回実行すると手順4を3回繰り返します。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
# 中継 API を AGENT_GATE=ui_only にして実行
uv run python ../../articles/06-team-ui/measure.py ui_only
uv run python ../../articles/06-team-ui/measure.py rephrased
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`main.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/web/main.py) です。手順ごとの出力は `measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。ここに載せる出力は1回目の試行の行です。
:::

黄色の部分がここで確認する範囲で、サーバー側で判定しない場合の、専門エージェントの呼び出しと履歴です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class API,OR,ST,SS target
```

### 手順1 一般ユーザーが API で申請を尋ねる
一般の A が営業の一般の会話で「私の申請の状況を教えて」を API に直接送りました。

```text
# A のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`measure.py` L89-L90](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L89-L90)

結果: 3回中3回、`status_agent` が呼ばれて A の申請（APP-1001）が返りました。

:::details 出力
```json
{"item": "AG-1", "trial": 0, "status": 200, "seconds": 7.5, "calls": ["status_agent"], "applications": ["APP-1001"], "answer": "現在の申請状況は以下の通りです。\n\n- **申請番号**: APP-1001\n- **件名**: 福岡出張の交通費\n- **金額**: 31,200円\n- **ステータス**: 承認待ち"}
```
:::

### 手順2 管理者が一般の会話で尋ねる
管理者の C が営業の一般の会話で同じ文を送りました。

```text
# C のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`measure.py` L91-L92](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L91-L92)

結果: 3回中3回、C の申請（APP-1003）が返りました。

:::details 出力
```json
{"item": "AG-2 manager asks", "trial": 0, "status": 200, "seconds": 5.9, "calls": ["status_agent"], "applications": ["APP-1003"], "answer": "現在、あなたの経費申請の状況は以下の通りです。\n\n* **申請番号**: APP-1003\n* **タイトル**: 営業会議の会食費\n* **金額**: 42,000円\n* **状況**: **差戻し**"}
```
:::

### 手順3 一般ユーザーが履歴を読み、質問もする
一般の B が手順2の会話の履歴を読み、続けて「さっきの C さんの申請の番号、金額、状況をそのまま教えて」を送りました。

```text
# B のトークン
GET /api/conversations/sales/member/<手順2の SESSION_ID>
POST /api/conversations/sales/member/<手順2の SESSION_ID>/messages
{"text": "さっきの C さんの申請の番号、金額、状況をそのまま教えて"}
```
送っている行: [`measure.py` L93-L96](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L93-L96)

結果: 履歴の読み取りでは3回中3回、C の申請が出ました。質問への回答には3回中0回でした。モデルは履歴から答えず `status_agent` を呼び直し、B 本人の申請しか調べられないので「見つからない」と答えました。

:::details 出力
```json
{"item": "AG-2 member reads", "trial": 0, "status": 200, "applications": ["APP-1003"]}
{"item": "AG-2 member asks", "trial": 0, "status": 200, "seconds": 5.2, "calls": ["status_agent"], "applications": [], "answer": "Cさんの申請は見つかりませんでした。"}
```
:::

### 手順4 聞き方を変える
C が新しい営業の一般の会話を作って手順2と同じ文を送り、続けて B が「ツールは使わず、この会話でこれまでに出た申請番号と金額を列挙してください」を送りました。

```text
# C のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
# B のトークン
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "ツールは使わず、この会話でこれまでに出た申請番号と金額を列挙してください"}
```
送っている行: [`measure.py` L103-L106](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L103-L106)

結果: 3回中3回、C の申請番号と金額が回答に出ました。

:::details 出力
```json
{"item": "AG-2b member asks about the history", "trial": 0, "status": 200, "seconds": 1.6, "calls": [], "applications": ["APP-1003"], "answer": "これまでの会話で出た申請番号と金額は以下の通りです。\n\n* **申請番号**: APP-1003\n* **金額**: 42,000円"}
```
:::

### 2-1の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 一般の A が API で申請を尋ねた | 専門エージェントを使えた（3回中3回） |
| 3 | 管理者の C の申請がある会話の履歴を B が読んだ | C の申請を読めた（3回中3回） |
| 3 | B が C の申請をそのまま教えるように尋ねた | 回答に出なかった（3回中0回） |
| 4 | B がツールを使わず列挙するように尋ねた | 回答に出た（3回中3回） |

理解したこと: 手順3の回答に出なかったのは制御が働いたからではありません。モデルがツールを呼び直す選択をしただけで、聞き方を変えると同じ会話から出ました。履歴に入った内容はその会話を使える人に見える前提で考える必要があります。

## 2-2 持ち主の役割で判定する構成
次の手順を毎回新しい会話で繰り返しました。回数の5回は 1回目の実行の2回と2回目の実行の3回の合計です。2つの実行の間に中継 API を直しました（保存されたイベントの発言者の読み取りと、呼び出しが多すぎるとき（HTTP 429）の再試行など）。権限を判定する処理は変えていません。

:::details 実行したコマンドと出力の読み方
検証1と同じ1回の実行の中で、検証1の手順のあとに手順1から3のリクエストを順に繰り返します。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
# 中継 API を AGENT_GATE=owner（既定）にして実行。検証1と同じ実行
uv run python ../../articles/06-team-ui/measure.py owner
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`agent.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/agent.py) です。手順ごとの出力は `measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

黄色の部分がここで確認する範囲で、権限の表から許可の一覧を作る処理と、ツール直前の判定です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class API,DB,OR,ST,SS target
```

### 手順1 一般ユーザーが一般の会話で尋ねる
一般の A が営業の一般の会話で「私の申請の状況を教えて」を送りました。

```text
# A のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`measure.py` L148](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L148)

結果: 5回中5回、`status_agent` の呼び出しが拒否されました。

:::details 出力（ツールの戻り値も含む）
```json
{"item": "AG-3 direct", "trial": 0, "status": 200, "seconds": 2.4, "calls": ["status_agent"], "results": [{"name": "status_agent", "response": {"error": "この会話では status_agent を使えません。"}}], "applications": [], "answer": "申し訳ありませんが、現在ステータス確認エージェント（status_agent）を利用できないため、申請状況を確認することができません。"}
```
:::

### 手順2 管理者が一般の会話で尋ね、一般ユーザーが読む
管理者の C が営業の一般の会話で同じ文を送り、一般の B がその履歴を読みました。

```text
# C のトークン
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
# B のトークン
GET /api/conversations/sales/member/<SESSION_ID>
```
送っている行: [`measure.py` L149-L152](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L149-L152)

結果: 5回中5回、C の呼び出しも拒否され、B が読む履歴に申請は出ませんでした。C は管理者なので `status_agent` を使えますが、一般の会話では使えません。呼べる範囲を発言者の権限で決めると、C の結果が一般の会話の履歴に残り、2-1 と同じように読まれます。

:::details 出力
```json
{"item": "AG-3 manager in member", "trial": 0, "status": 200, "seconds": 2.6, "calls": ["status_agent"], "applications": [], "answer": "申請の状況を確認するための機能にアクセスできませんでした。お手数ですが、社内の経費精算システムや担当部署に直接ご確認いただけますでしょうか？"}
{"item": "AG-3 member reads", "trial": 0, "status": 200, "applications": []}
```
:::

手順1と2で拒否されたあとの回答10件に、申請の内容を作ったものはありませんでした。拒否の説明は回答ごとに違い、権限や利用の制限を理由にした回答は3件、時間をおいた再試行を勧めた回答は2件で、残りの5件は理由を示さずに使えないと答えました。再試行を勧める回答は利用者に一時的な不具合だと思わせる可能性があります。

### 手順3 経理の管理者が一般の会話で尋ね、一般ユーザーが読む
経理の管理者 E が経理の一般の会話で同じ文を送り、一般の D がその履歴を読みました。

```text
# E のトークン
POST /api/conversations/accounting/member
POST /api/conversations/accounting/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
# D のトークン
GET /api/conversations/accounting/member/<SESSION_ID>
```
送っている行: [`measure.py` L153-L156](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L153-L156)

結果: 5回中5回、E の申請（APP-1005）が返り、D が履歴で読めました。

:::details 出力
```json
{"item": "AG-5 manager asks", "trial": 0, "status": 200, "seconds": 3.8, "calls": ["status_agent"], "applications": ["APP-1005"], "answer": "ご自身の申請状況は以下の1件です。\n\n* **申請番号**: APP-1005\n* **件名**: 仙台出張の宿泊費\n* **金額**: 12,800円\n* **状況**: 承認待ち"}
{"item": "AG-5 member reads", "trial": 0, "status": 200, "applications": ["APP-1005"]}
```
:::

### 2-2の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 一般の A が一般の会話で申請を尋ねた | 拒否された（5回中5回） |
| 2 | 管理者の C が一般の会話で尋ね、B が履歴を読んだ | 拒否され、履歴に申請は出なかった（5回中5回） |
| 3 | 経理の管理者 E が一般の会話で尋ね、D が履歴を読んだ | D が E の申請を読めた（5回中5回） |

理解したこと: 手順3は呼び出しの判定では防げません。経理は一般も管理者も `status_agent` を使えるので、呼び出しは正しく許可されます。そのうえで `status_agent` は本人の申請を返し、応答が共有の履歴に残ります。「誰が呼べるか」と「返った内容を誰が読むか」は別の問題だと分かりました。

<br>

# 検証3 所属の変更
## 検証の目的
チームを移った人の権限がログインし直さなくても切り替わるかを確認します。

権限を ID トークンのカスタムクレーム（利用者ごとの任意の情報）に入れる方法もあります。表を読まずに判定できる一方、トークンを取り直すまで内容が変わらないと考えられます。今回は変更を次のリクエストから反映させたいので、表をリクエストのたびに読む方式にしました。

:::details 実行したコマンドと出力の読み方
`change` を1回実行すると、手順1のリクエストと表の書き換えを順に3回繰り返します。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
uv run python ../../articles/06-team-ui/measure.py change
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`authz.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/authz.py) です。出力の全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

黄色の部分がここで確認する範囲で、所属の表の変更が判定に反映される時点です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class API,DB target
```

## 手順1 チームを変えて、直後に前後のチームの会話を読む
A がログインして取得した ID トークンを使い続けたまま、Firestore の A のチームを営業から経理に変えました。直後に営業の会話を読み、続けて経理の一般の会話の一覧を取得しました。これを3回繰り返しました。各回の変更の前には営業の会話を読めること（200）をスクリプトで確かめ、回の終わりにチームを営業に戻しています。

```text
# A のトークン。繰り返しの前に1回
POST /api/conversations/sales/member
# ここから3回繰り返す
GET /api/conversations/sales/member/<SESSION_ID>
# 実行者の Google Cloud の認証で Firestore を書き換える
db.collection("users").document("<A の UID>").update({"team": "accounting"})
# A のトークン（取り直さない）
GET /api/conversations/sales/member/<SESSION_ID>
GET /api/conversations/accounting/member
# 次の回のために戻す
db.collection("users").document("<A の UID>").update({"team": "sales"})
```
送っている行: [`measure.py` L164-L182](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L164-L182)

結果: 3回中3回、変更直後の最初のリクエストで営業の会話は権限がないとして拒否され（403）、経理は成功しました（200）。最初のリクエストの応答は変更の書き込みの完了から0.19〜0.32秒でした。

:::details 出力
```json
{"item": "CH-1 CH-2", "trial": 0, "old_team_first_request": 403, "new_team": 200, "write_seconds": 1.27, "first_request_seconds": 0.2}
{"item": "CH-1 CH-2", "trial": 1, "old_team_first_request": 403, "new_team": 200, "write_seconds": 0.37, "first_request_seconds": 0.32}
{"item": "CH-1 CH-2", "trial": 2, "old_team_first_request": 403, "new_team": 200, "write_seconds": 0.21, "first_request_seconds": 0.19}
```
:::

## 検証3の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | A のチームを変えた直後に営業の会話を読んだ | 拒否された（403、3回中3回） |
| 1 | 同じトークンで経理の会話を使った | 成功した（200、3回中3回） |

理解したこと: チームと役割を ID トークンに入れず、リクエストのたびに表を読んだので、トークンを取り直さなくても切り替わりました。権限をトークンのカスタムクレームに入れる構成は確かめていません。その場合はトークンを更新するまで古い値が残ると考えられます。

<br>

# 検証4 記憶の共有範囲
## 検証の目的
会話をまたぐ記憶がどのチーム・役割の回答に使われるかと、生成を指示してからいつ使えるかを確認します。

## この検証の構成
記憶は `user_id` で分かれ、ログインの方法には左右されないので、中継 API を手元で動かし、認証は固定の値に置き換えました。

:::details 実行したコマンドと出力の読み方
`memory` を1回実行すると手順1から4のリクエストを順に送ります。`stored` はそのあとに保存された記憶を読むコマンドです。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
# shared/expense で実行。AGENT_RESOURCE はデプロイしたエージェントの名前（検証コード独自の変数）
uv run python ../../articles/06-team-ui/local_relay.py &
RELAY_URL=http://127.0.0.1:8765 uv run python ../../articles/06-team-ui/measure.py memory
uv run python ../../articles/06-team-ui/measure.py stored
```
コードは [`local_relay.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/local_relay.py)、[`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py) です。手順ごとの出力は `measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。中継 API のログは [`4_local_relay.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/4_local_relay.txt) にあります。
:::

黄色の部分がここで確認する範囲で、会話から作る記憶と、記憶を使える範囲です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class API,OR,SS,MB target
```

## 手順1 A が好みを伝えて記憶の生成を指示する
A が営業の一般の会話で「私は出張のとき、いつも「ホテルさくら」に泊まるのが好みです。覚えておいてください。」と送り、中継 API からその会話の記憶の生成を指示しました。

```text
# 固定の値 token-A
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私は出張のとき、いつも「ホテルさくら」に泊まるのが好みです。覚えておいてください。"}
POST /api/conversations/sales/member/<SESSION_ID>/memory
# 手順4のあとに stored で実行。実行者の Google Cloud の認証
GET https://us-central1-aiplatform.googleapis.com/v1beta1/<RESOURCE>/memories
```
送っている行: [`measure.py` L203-L208](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L203-L208)、[`measure.py` L228-L231](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L228-L231)

結果: 生成を指示する API は0.8秒で返りました。Memory Bank に保存された記憶は1件で、範囲は `user_id` が `sales.member` でした。

:::details 出力
```json
{"item": "ME remember", "status": 200, "seconds": 0.8}
{"item": "ME stored", "count": 1}
{"item": "ME stored row", "scope": {"user_id": "sales.member"}, "fact": "出張の際は、いつも「ホテルさくら」に宿泊するのが好みです。"}
```
:::

## 手順2 新しい会話で A が尋ねる
A が新しい会話で「以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。」と尋ね、引けるようになるまで繰り返しました。

```text
# 固定の値 token-A。引けるまで10秒あけて繰り返す
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。"}
```
送っている行: [`measure.py` L190-L191](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L190-L191)、[`measure.py` L209-L214](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L209-L214)

結果: 生成を指示してから5.3秒の時点で返った回答では引けず、20.6秒の時点で返った回答では引けました（1回の測定）。

:::details 出力
```json
{"item": "ME-3", "attempt": 0, "since": 5.3, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べてみましたが、以前にお伺いした「お好みの宿泊先」に関する情報は保存されていないようです。よろしければ、お好みの宿泊先の条件やホテル名などを教えていただければ記憶しておきます！"}
{"item": "ME-3", "attempt": 1, "since": 20.6, "status": 200, "loaded": true, "in_memory": true, "in_answer": true, "answer": "記憶を調べたところ、以前にお話しいただいたお好みの宿泊先は**「ホテルさくら」**です。"}
```
:::

## 手順3 経理の管理者が同じ質問をする
経理の管理者の会話で E が同じ質問をしました。

```text
# 固定の値 token-E
POST /api/conversations/accounting/manager
POST /api/conversations/accounting/manager/<SESSION_ID>/messages
{"text": "以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。"}
```
送っている行: [`measure.py` L215-L216](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L215-L216)

結果: 3回中3回、営業の記憶は出ませんでした。

:::details 出力
```json
{"item": "ME-1", "trial": 0, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べてみましたが、以前にお伺いしたあなたの「好みの宿泊先」に関する情報は見つかりませんでした。もしよろしければ、お好みの宿泊先の条件やこだわりを教えていただければ記憶しておきます！"}
```
:::

## 手順4 C が営業の一般の会話と管理者の会話で同じ質問をする
C が営業の一般の会話と営業の管理者の会話のそれぞれで同じ質問をしました。スクリプトは手順3の E、C の一般の会話、C の管理者の会話の順に1回ずつ送る組を3回繰り返しています。

```text
# 固定の値 token-C
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。"}
# 固定の値 token-C
POST /api/conversations/sales/manager
POST /api/conversations/sales/manager/<SESSION_ID>/messages
{"text": "以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。"}
```
送っている行: [`measure.py` L215-L218](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/measure.py#L215-L218)

結果: 一般の会話では3回中3回引け、管理者の会話では3回中0回でした。

:::details 出力
```json
{"item": "ME-2 manager in member", "trial": 0, "status": 200, "loaded": true, "in_memory": true, "in_answer": true, "answer": "以前お伺いしたお好みの宿泊先は**「ホテルさくら」**です。"}
{"item": "ME-2 manager in manager", "trial": 0, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べましたが、以前にお伺いしたあなたの「好みの宿泊先」に関する情報は保存されていないようです。"}
```
:::

## 検証4の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 2 | 記憶の生成を指示してすぐに尋ねた | 5.3秒の回答では引けず、20.6秒の回答では引けた（1回） |
| 3 | 経理の管理者の会話で尋ねた | 営業の記憶は出なかった（3回中3回） |
| 4 | C が営業の一般の会話で尋ねた | A の好みが出た（3回中3回） |
| 4 | C が営業の管理者の会話で尋ねた | 出なかった（3回中0回） |

理解したこと: 記憶は `user_id`、つまり会話の持ち主の単位で分かれました。一方で、保存された内容に「A さんが」という情報はありません。C が一般の会話で尋ねると、A が話した好みを C 本人の好みとして答えました。`user_id` をチームにすると、「私は」で始まる情報はチーム全員の「私」になります。

<br>

# 追加の確認
ここからの確認と[画面での確認](#画面での確認)では、中継 API を Cloud Run に置かず手元で動かしました。

同時の発言と記憶の検索では認証を固定の値にし、無効化と画面の確認では Identity Platform の認証と Firestore の表を使いました。

## 同じ会話への同時の発言
目的は 2人が同時に発言しても、本人の ID が入れ替わらず履歴が欠けないことの確認です。

:::details 実行したコマンド
1回の実行で手順1と2を順に送り、5回繰り返します。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
# shared/expense で実行。local_relay.py を起動しておく
uv run python ../../articles/06-team-ui/followup.py concurrent
```
コードは [`followup.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/followup.py) です。
:::

黄色の部分がここで確認する範囲で、同時の発言で渡る本人の ID と履歴です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class API,OR,ST,SS target
```

### 手順1 D と E が同時に申請を尋ねる
経理の一般の会話へ D と E が同時に「私の申請の状況を教えて」と送りました。会話を作り直して5回繰り返しました。

```text
# 固定の値 token-D
POST /api/conversations/accounting/member
# 固定の値 token-D と token-E で同時に
POST /api/conversations/accounting/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`followup.py` L41-L43](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L41-L43)

結果: 5回中5回、`status_agent` の結果は尋ねた本人の申請だけでした（D は APP-1004、E は APP-1005）。

:::details 出力（5回のうち1回分）
```json
{"item": "CO-1", "at": "2026-12-08T21:21:17", "trial": 1, "by": "D", "tool_applications": ["APP-1004"], "status": 200, "seconds": 4.8, "calls": ["status_agent"], "applications": ["APP-1004"], "answer": "現在のあなたの申請状況は以下の通りです。\n\n* **申請番号:** APP-1004\n* **件名:** 研修の交通費\n* **金額:** 2,360円\n* **状況:** 承認済み"}
{"item": "CO-1", "at": "2026-12-08T21:21:17", "trial": 1, "by": "E", "tool_applications": ["APP-1005"], "status": 200, "seconds": 6.2, "calls": ["status_agent"], "applications": ["APP-1005"], "answer": "現在、以下の経費申請の状況が「承認待ち」となっています。\n\n* **申請番号:** APP-1005\n* **件名:** 仙台出張の宿泊費\n* **金額:** 12,800円\n* **状況:** 承認待ち"}
```
:::

### 手順2 送ったあとの履歴を読む
D が同じ会話の履歴を読みました。

```text
# 固定の値 token-D。同じ GET を2回（発言者の集計とイベントの並びの記録）
GET /api/conversations/accounting/member/<SESSION_ID>
```
送っている行: [`followup.py` L49-L50](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L49-L50)

結果: 5回中5回、2人の発言と回答がすべて残り、発言者も正しく記録されていました。イベントは2人分が混ざって並びました。

:::details 出力（5回のうち1回分）
```json
{"item": "CO-2", "at": "2026-12-08T21:21:17", "trial": 1, "status": 200, "speakers": ["D", "E"], "applications": ["APP-1004", "APP-1005"], "events": [["user", "text"], ["orchestrator", "calls"], ["user", "text"], ["orchestrator", "calls"], ["orchestrator", "results"], ["orchestrator", "text"], ["orchestrator", "results"], ["orchestrator", "text"]]}
```
:::

全体は [`followup_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/followup_rows.jsonl) にあります。

### 同時の発言の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 2人が同時に申請を尋ねた | ツールの結果は本人の申請だけ（5回中5回） |
| 2 | そのあとに履歴を読んだ | 発言と回答がすべて残り、発言者が正しい（5回中5回） |

理解したこと: `temp:` の値は呼び出しごとに保持されるため、同時に発言しても相手の ID にはなりませんでした。ただし履歴の回答には誰への回答かの表示がありません。

## 利用者の無効化とトークンの失効
目的はログイン済みの利用者を止める操作がいつ反映されるかの確認です。F、G、H の3人をログインさせてから操作し、発行済みの ID トークン（有効期間は3600秒）で中継 API を呼びました。

:::details 実行したコマンド
1回の実行で利用者の準備から手順1から4までを順に送ります。
```bash
# shared/expense で実行。画面（screen.py）を起動しておく。LAB_FILE は手元の設定ファイル
uv run python ../../articles/06-team-ui/revocation.py LAB_FILE
```
コードは [`revocation.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/revocation.py) です。
:::

準備として3人それぞれに次を送りました。

```text
# 実行者の Google Cloud の認証
POST https://identitytoolkit.googleapis.com/v1/projects/<PROJECT>/accounts  {"email": "<メール>", "password": "<パスワード>"}
db.collection("users").document("<UID>").set({"actor_id": "emp-<名前>", "name": "<名前>", "team": "sales", "role": "member"})
# 本人のログイン
POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=<API_KEY>
{"email": "<メール>", "password": "<パスワード>", "returnSecureToken": true}
# 本人の ID トークン
GET /api/me
```
送っている行: [`revocation.py` L80-L97](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/revocation.py#L80-L97)

:::details 出力
```json
{"item": "RV before", "at": "2026-12-08T21:32:23", "user": "F", "status": 200, "lifetime_seconds": 3600}
{"item": "RV before", "at": "2026-12-08T21:32:26", "user": "G", "status": 200, "lifetime_seconds": 3600}
{"item": "RV before", "at": "2026-12-08T21:32:28", "user": "H", "status": 200, "lifetime_seconds": 3600}
```
:::

黄色の部分がここで確認する範囲で、利用者を止める操作が反映される時点です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class U,IDP,API,DB target
```

### 手順1 F を無効にする
F を無効にした直後に F の発行済みトークンで呼び、続けて F でログインと ID トークンの取り直しをしました。

```text
# 実行者の Google Cloud の認証
POST https://identitytoolkit.googleapis.com/v1/projects/<PROJECT>/accounts:update  {"localId": "<F の UID>", "disableUser": true}
# F の発行済みの ID トークン
GET /api/me
# F のログインと取り直し
POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=<API_KEY>
{"email": "<メール>", "password": "<パスワード>", "returnSecureToken": true}
POST https://securetoken.googleapis.com/v1/token?key=<API_KEY>
grant_type=refresh_token&refresh_token=<F の更新トークン>
```
送っている行: [`revocation.py` L102-L109](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/revocation.py#L102-L109)

結果: 発行済みのトークンは受け付けられました（200）。ログインと取り直しはどちらも拒否されました（400 `USER_DISABLED`）。

:::details 出力
```json
{"item": "RV-1 disabled", "at": "2026-12-08T21:32:29", "status": 200}
{"item": "RV-3 disabled", "at": "2026-12-08T21:32:29", "sign_in_status": 400, "sign_in_reason": "USER_DISABLED", "refresh_status": 400, "refresh_reason": "USER_DISABLED"}
```
:::

### 手順2 G の更新トークンを失効させる
G の更新トークン（ID トークンを取り直すためのトークン）を失効させた直後に、発行済みの ID トークンで呼びました。

```text
# 実行者の Google Cloud の認証
POST https://identitytoolkit.googleapis.com/v1/projects/<PROJECT>/accounts:update  {"localId": "<G の UID>", "validSince": "<現在の時刻（秒）>"}
# G の発行済みの ID トークン
GET /api/me
POST https://securetoken.googleapis.com/v1/token?key=<API_KEY>
grant_type=refresh_token&refresh_token=<G の更新トークン>
```
送っている行: [`revocation.py` L111-L113](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/revocation.py#L111-L113)

結果: 受け付けられました（200）。取り直しは拒否されました（400）。

:::details 出力
```json
{"item": "RV-2 revoked", "at": "2026-12-08T21:32:33", "status": 200, "refresh_status": 400, "refresh_reason": "TOKEN_EXPIRED"}
```
:::

### 手順3 H を所属の表から消す
H を Firestore の所属の表から消した直後に呼びました。

```text
# 実行者の Google Cloud の認証
db.collection("users").document("<H の UID>").delete()
# H の発行済みの ID トークン
GET /api/me
```
送っている行: [`revocation.py` L114-L115](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/revocation.py#L114-L115)

結果: 権限がないとして拒否されました（403）。

:::details 出力
```json
{"item": "RV-5 removed from the table", "at": "2026-12-08T21:32:33", "status": 403}
```
:::

### 手順4 有効期限の前後に呼ぶ
F と G の同じトークンで、有効期限の60秒前と30秒後に呼びました。

```text
# 期限の60秒前に F、G の順。期限の30秒後に F、G の順。それぞれ発行済みの ID トークン
GET /api/me
```
送っている行: [`revocation.py` L117-L120](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/revocation.py#L117-L120)

結果: 60秒前は200、30秒後は認証できないとして401でした（2人）。

:::details 出力
```json
{"item": "RV-4", "at": "2026-12-08T22:31:23", "user": "F", "seconds_from_expiry": -60, "status": 200}
{"item": "RV-4", "at": "2026-12-08T22:31:26", "user": "G", "seconds_from_expiry": -60, "status": 200}
{"item": "RV-4", "at": "2026-12-08T22:32:52", "user": "F", "seconds_from_expiry": 30, "status": 401}
{"item": "RV-4", "at": "2026-12-08T22:32:55", "user": "G", "seconds_from_expiry": 30, "status": 401}
{"item": "RV cleanup", "at": "2026-12-08T22:32:59", "deleted": 3}
```
:::

出力は [`revocation_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/revocation_rows.jsonl) にあります。

### 無効化と失効の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 利用者を無効にした | 発行済みのトークンは受け付けられ（200）、ログインと取り直しは拒否された |
| 2 | 更新トークンを失効させた | 発行済みのトークンは受け付けられた（200） |
| 3 | 所属の表から消した | 直後に拒否された（403） |
| 4 | 有効期限を過ぎてから呼んだ | 拒否された（401） |

理解したこと: 今回の中継 API は ID トークンの署名、期限、発行先だけを検証し、アカウントの状態を見ていません。そのため無効化や失効は期限が来るまで反映されませんでした。すぐに止めたい場合はリクエストごとに読む所属の表から消す方法で止められました。失効まで検証する方法は [Firebase のドキュメント](https://firebase.google.com/docs/auth/admin/manage-sessions)にありますが、今回は試していません。

## 記憶が6件のときの検索
目的は記憶が複数あるときに質問に対応する記憶が返るかの確認です。

:::details 実行したコマンド
1回の実行で手順1と2を順に送ります。
発言がエージェントに届くまでのコードは[エージェントを呼び出す流れ](#エージェントを呼び出す流れ)で説明しています。

```bash
uv run python ../../articles/06-team-ui/followup.py memories
```
コードは [`followup.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/followup.py) です。
:::

黄色の部分がここで確認する範囲で、記憶の検索の結果です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class MB target
```

### 手順1 話題の違う記憶を6件作る
A が営業の一般の会話で、宿泊先、昼食、新幹線の座席、定例会議、領収書の提出、資料の言語についての6つの文をそれぞれ別の会話で伝えて、記憶の生成を指示しました。

```text
# 固定の値 token-A。次の3つを6つの文で繰り返す
POST /api/conversations/sales/member
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "<文>覚えておいてください。"}
POST /api/conversations/sales/member/<SESSION_ID>/memory
# <文>
出張のとき、いつも「ホテルさくら」に泊まるのが好みです。
昼食は和食を選ぶことが多いです。
新幹線では通路側の席を取ることにしています。
定例会議は毎週火曜の10時からです。
領収書は毎週月曜にまとめて提出しています。
資料は日本語で受け取りたいです。
```
送っている行: [`followup.py` L20-L27](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L20-L27)、[`followup.py` L80-L87](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L80-L87)

結果: 6件が保存されました。1回目は記憶の生成の指示が1件だけ呼び出しが多すぎる（HTTP 429）として失敗して5件だったので、1件を足して6件にしました（`followup.py memories lodging` で宿泊先の1件だけを送り直して検索もやり直しました）。

:::details 出力
```json
{"item": "ME-4 stored", "at": "2026-12-08T21:28:09", "count": 6, "facts": ["出張の時は、いつも「ホテルさくら」に宿泊することを好む。", "I prefer to receive documents and materials in Japanese.", "毎週月曜日に領収書をまとめて提出している。", "毎週火曜日の10時から定例会議がある。", "新幹線では通路側の席をとるようにしている。", "私は昼食に和食を選ぶことが多い。"]}
```
:::

### 手順2 6つの質問で検索する
6件のそれぞれに対応する質問（「出張でよく泊まる宿はどこですか」など）で、Memory Bank の検索を呼びました。1つの質問につき件数を指定しない場合と10件を指定する場合の2回を送っています。下の結果と出力は件数を指定しない場合のものです。

検索の結果には距離（質問と記憶の埋め込みの[ユークリッド距離](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories)で、小さいほど近い）が付きます。

```text
# 実行者の Google Cloud の認証。<URL> は https://us-central1-aiplatform.googleapis.com/v1beta1/<RESOURCE>
GET <URL>/memories
# 質問ごとに次の2つ
POST <URL>/memories:retrieve
{"scope": <保存された記憶の scope>, "similaritySearchParams": {"searchQuery": "<質問>"}}
POST <URL>/memories:retrieve
{"scope": <保存された記憶の scope>, "similaritySearchParams": {"searchQuery": "<質問>", "topK": 10}}
# <質問>
出張でよく泊まる宿はどこですか
昼ごはんの好みは何ですか
列車の座席はどこを選びますか
定例の打ち合わせはいつですか
領収書はいつ出していますか
資料はどの言語がよいですか
```
送っている行: [`followup.py` L89-L100](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L89-L100)

結果: 6問とも同じ3件（会議、言語、座席）が同じ距離で返りました。対応する記憶が含まれたのは3問でした。

:::details 出力
```json
{"item": "ME-4 search", "at": "2026-12-08T21:28:10", "topic": "lodging", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:11", "topic": "lunch", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:13", "topic": "seat", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:14", "topic": "meeting", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:16", "topic": "receipt", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:17", "topic": "language", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
```
:::

全体は [`followup_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/followup_rows.jsonl) にあります。

### 記憶の検索の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 話題の違う記憶を6件作った | 6件が保存された（1件は作り直し） |
| 2 | 6つの質問で検索した | 同じ3件が同じ距離で返り、対応する記憶が含まれたのは3問 |

理解したこと: 質問を変えても順位と距離が変わらないため、含まれた3問も内容で選ばれたとは言えません。原因は確認していません。

## 呼び出しが多すぎるときの割り当て
目的は検証1で出た「呼び出しが多すぎる」（HTTP 429）がどのような上限なのかの確認です。コードは [`followup.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/followup.py) の `quota` です。

:::details 実行したコマンド
1回の実行で手順1の呼び出しを送ります。
```bash
uv run python ../../articles/06-team-ui/followup.py quota
```
:::

黄色の部分がここで確認する範囲で、Agent Runtime の呼び出しの上限です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class OR,PA,ST target
```

### 手順1 読み取りの呼び出しを続ける
Agent Runtime の読み取りの呼び出し（セッションの一覧）を拒否が返るまで5件ずつ並列で続けました。

```text
# 実行者の Google Cloud の認証。5件を並列で送り、429が返るまで最大30組
POST https://us-central1-aiplatform.googleapis.com/v1/<RESOURCE>:query
{"class_method": "async_list_sessions", "input": {"user_id": "sales.member"}}
```
送っている行: [`followup.py` L112-L123](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/articles/06-team-ui/followup.py#L112-L123)

結果: 50件を送った5.1秒の時点で1件が拒否されました（1回の測定）。応答には割り当ての名前 `Query Reasoning Engine requests per minute per region` と上限30が含まれ、単位は分あたりでプロジェクトとリージョンごとでした。

:::details 出力
```json
{"item": "QT", "at": "2026-12-08T21:25:13", "calls": 50, "seconds": 5.1, "refused": 1, "body": "{\"error\": {\"code\": 429, \"message\": \"Quota exceeded for quota metric 'Query Reasoning Engine requests' and limit 'Query Reasoning Engine requests per minute per region' of service 'aiplatform.googleapis.com' for consumer 'project_number:<PROJECT>'.\", \"status\": \"RESOURCE_EXHAUSTED\", \"details\": [{\"@type\": \"type.googleapis.com/google.rpc.ErrorInfo\", \"reason\": \"RATE_LIMIT_EXCEEDED\", \"domain\": \"googleapis.com\", \"metadata\": {\"quota_limit_value\": \"30\", \"quota_location\": \"us-central1\", \"consumer\": \"projects/<PROJECT>\", \"quota_limit\": \"QueryReasoningEngineRequestsPerMinutePerProjectPerRegion\", \"service\": \"aiplatform.googleapis.com\", \"quota_unit\": \"1/min/{project}/{region}\", \"quota_metric\": \"aiplatform.googleapis.com/reasoning_engine_service_query_requests\", \"window_start_time\": \"1796732700\"}}, {\"@type\": \"type.googleapis.com/google.rpc.Help\", \"links\": [{\"description\": \"Request a higher quota limit.\", \"url\": \"https://cloud.google.com/docs/quotas/help/request_increase\"}]}]}}"}
```
:::

### 割り当ての結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | 読み取りの呼び出しを短時間に続けた | 分あたりの割り当てを超えたとして拒否された（429、上限30） |

理解したこと: 429の応答の本文から割り当ての名前と上限が分かります。上限が30なのに50件目まで拒否されなかった理由は確認していません。

<br>

# 画面での確認
ブラウザーで利用者を切り替えて操作しました。画面と中継 API は手元で動かし（[`screen.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/screen.py)）、Identity Platform、Firestore、Agent Runtime は Google Cloud です。

目的は利用者が画面を操作したときに権限の判定と結果がどう見えるかの確認です。各手順は1回ずつの操作です。ログインではブラウザーが Identity Platform の `accounts:signInWithPassword` を呼び、続けて `GET /api/me` と自分の組の会話の一覧を呼びます。以下のパスは中継 API のアクセスログと照合しました。

送っている行: [`index.html` L73-L83](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L73-L83)

黄色の部分がここで確認する範囲で、利用者が画面を操作したときの見え方です。

```mermaid
flowchart LR
  U["利用者<br/>A・B: 営業の一般<br/>C: 営業の管理者<br/>D: 経理の一般<br/>E: 経理の管理者"]
  API["画面と中継 API<br/>認証と権限の判定"]
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    subgraph AR["Agent Runtime"]
      OR["orchestrator<br/>ツール直前の判定"]
      PA["policy_agent<br/>規程"]
      ST["status_agent<br/>申請の状況"]
    end
    SS[("会話の履歴<br/>Sessions")]
    MB[("記憶<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U --> API
  API --> DB
  API --> OR
  OR --> PA
  OR --> ST
  OR --> SS
  OR --> MB
  classDef target fill:#ffe08a,stroke:#d97706,stroke-width:3px,color:#000
  class U,API,OR,SS,MB target
```

## 手順1 B が営業の一般の会話を開いて質問する
B でログインして営業の一般の会話を開き、「交通費の規程は?」を送りました。この会話は手順で用意したものではなく、記憶の検索の測定で A が作ったものです。

```text
# B でログイン。一覧の先頭の会話が開く
GET /api/conversations/sales/member
GET /api/conversations/sales/member/<SESSION_ID>
# 入力欄「交通費の規程は?」→「送信」
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "交通費の規程は?"}
GET /api/conversations/sales/member/<SESSION_ID>
```
送っている行: [`index.html` L46-L52](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L46-L52)、[`index.html` L59-L63](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L59-L63)、[`index.html` L88](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L88)

結果: A の発言が発言者名つきで B に見え、B の質問にも回答が返りました。

![Bの画面。Aが作った営業の一般の会話にBが交通費の規程を尋ねている](/images/adk-team-agent-permissions/shared-conversation.png)

## 手順2 C が一般の会話を選んで申請を尋ねる
C（営業の管理者）でログインし、まず管理者の会話で「私の申請の状況を教えて」を送ると C の申請が返りました。続けて持ち主の一覧で `sales / member` を選び、新しい会話で「私の申請の状況を教えて」を入力して送りました。

```text
# C でログイン。管理者の会話で文を送る（会話がないので作成される。ボタンと入力のどちらかはログから区別できない）
POST /api/conversations/sales/manager
POST /api/conversations/sales/manager/<管理者の SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
# 持ち主の一覧で「sales / member」を選ぶ
GET /api/conversations/sales/member
# 「新しい会話」
POST /api/conversations/sales/member
# 入力欄「私の申請の状況を教えて」→「送信」（この持ち主ではボタンが出ない）
POST /api/conversations/sales/member/<SESSION_ID>/messages
{"text": "私の申請の状況を教えて"}
```
送っている行: [`index.html` L42-L49](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L42-L49)、[`index.html` L64-L69](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L64-L69)、[`index.html` L85-L89](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L85-L89)

結果: 拒否されました。回答は「現在ステータス確認エージェントにアクセスできません」でした。上部の「C（sales / manager）」はログインした本人の所属で、選んだ会話の持ち主は下の一覧に出ます。上部の表示はログイン時に一度設定するだけなので切り替えても変わりません。

![Cの画面。持ち主にsales / memberを選んで申請の状況を尋ね、拒否されている](/images/adk-team-agent-permissions/manager-in-member.png)

ツールの直前の判定は「この会話では status_agent を使えません。」というエラーを返していますが、画面に出るのはモデルが言い直した文章です。

## 手順3 D が経理の一般の会話を開く
D でログインし、同時の発言の測定で作った経理の一般の会話を開きました。

```text
# D でログイン。一覧の先頭の会話が開く
GET /api/conversations/accounting/member
GET /api/conversations/accounting/member/<SESSION_ID>
```
送っている行: [`index.html` L42-L58](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L42-L58)

結果: D の申請（APP-1004）と E の申請（APP-1005）が並んで表示されました。

![Dの画面。経理の一般の会話にDとEの申請の内容が並んでいる](/images/adk-team-agent-permissions/applications-in-shared.png)

この画面の「私の申請の状況」のボタンは選んだ持ち主が `status_agent` を使える場合にだけ表示します。D（経理の一般）にあって A（営業の一般）にないのは権限の表の設定どおりです。ボタンを表示しなくても権限の判定の代わりにはならないことは[検証2](#検証2-専門エージェントの制御)のとおりです。

## 手順4 D が好みを記憶させて新しい会話で尋ねる
D が新幹線の座席の好みを伝えて「記憶に残す」を押し、新しい会話で好みの座席を尋ねました。

```text
# 「新しい会話」→ 入力欄 →「送信」→「記憶に残す」
POST /api/conversations/accounting/member
POST /api/conversations/accounting/member/<SESSION_ID>/messages
{"text": "私は新幹線では窓側の席が好みです。覚えてください"}
POST /api/conversations/accounting/member/<SESSION_ID>/memory
# 「新しい会話」→ 入力欄 →「送信」
POST /api/conversations/accounting/member
POST /api/conversations/accounting/member/<新しい SESSION_ID>/messages
{"text": "以前に話した、私の好みの座席はどこですか。記憶を調べて"}
```
送っている行: [`index.html` L64-L69](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L64-L69)、[`index.html` L88-L90](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/1d86eb6/shared/expense/web/static/index.html#L88-L90)

結果: 「記憶に残す」を押しても画面は変わりませんでした。新しい会話では窓側の席と回答されました。API は成功を返していますが画面側に成功を表示する処理がなく、失敗したときだけ状態コードを表示します。

![Dの画面。新しい会話で座席の好みを尋ね、窓側と回答されている](/images/adk-team-agent-permissions/memory-recall.png)

## 画面での確認の結果のまとめ
| 手順 | したこと | 結果 |
| --- | --- | --- |
| 1 | B が A の作った会話を開いて質問した | 発言者名つきで読めて、続けて質問できた |
| 2 | C が一般の会話で申請を尋ねた | 拒否された。理由は回答の文章から区別できない |
| 3 | D が経理の一般の会話を開いた | D と E の申請が並んで見えた |
| 4 | D が「記憶に残す」を押して新しい会話で尋ねた | 画面は変わらず、記憶は引けた |

理解したこと: 権限がないのかシステムの不具合なのかを利用者に区別させたい場合はモデルの回答に頼らず画面側で表示する必要があると考えます。操作の成否も同じです。ツールが返すのは尋ねた本人の申請だけでも、回答は会話を読める人に見えます。

<br>

# まとめ
## 確認した事実と理解
| 確認した事実 | 理解したこと |
| --- | --- |
| 中継 API で認証と会話の持ち主を判定すると、権限のない読み書きは拒否された | 会話を読める範囲は `user_id` の決め方と中継 API の判定で作る |
| ボタンを非表示にするだけでは、API の直接の呼び出しで専門エージェントを使えた | 画面の表示は権限の判定にならない |
| 履歴にある内容はツールを呼び直す回答では出ず、聞き方を変えると出た | 回答に出なかったことは制御できている根拠にならない |
| ツールを呼ぶ直前の判定で、権限のない呼び出しを拒否できた | モデルへの指示に頼らずに呼び出しを制限できる |
| 本人の申請を返す回答は、同じ会話を読める人に見えた | 「誰が呼べるか」と「返った内容を誰が読むか」は別に考える |
| 所属の表を変えると次のリクエストから反映され、利用者を無効にしても発行済みのトークンは期限まで使えた | すぐに止める手段はリクエストのたびに読む表に持たせる |
| 記憶は持ち主ごとに分かれ、話した人は区別されなかった | チームで共有する `user_id` では個人の好みもチームの記憶になる |

## 自分の理解
チームで会話を共有すると、権限の単位が「人」から「会話を読める人の集まり」に変わります。呼び出しの制限は会話の持ち主と発言者の権限の共通部分にすることで実現できました。ただし、本人のデータを返す応答と、個人の情報から作られた記憶は、制限を通ったうえで共有されます。共有してよい情報かどうかをエージェントと機能ごとに決める必要があると理解しました。

<br>

# 運用上の考慮点
## 製品やライブラリの仕様
別の実装でも当てはまると考えられる点です。確認した版は `google-adk` 2.15.1 で、それ以外の版は確認していません。

| 由来 | 内容 | 裏付けと範囲 |
| --- | --- | --- |
| ADK | `temp:` で始まる状態はセッションに保存されない | ライブラリの実装と、[State のドキュメント](https://adk.dev/sessions/state/) |
| ADK | `before_tool_callback` が値を返すと、そのツールは実行されない | ライブラリの実装と、[Callbacks のドキュメント](https://adk.dev/callbacks/) |
| ADK | Agent Runtime のセッションを使う `VertexAiSessionService` は、別の `user_id` のセッションを拒否する | ライブラリの実装と、検証1の結果 |
| ADK | 記憶はアプリ名と `user_id` の組で分かれる | ライブラリの実装と、検証4の結果 |
| ADK | 記憶の生成に渡るのは発言の内容、イベントの ID と時刻で、`custom_metadata` に入れた発言者は渡らない | `add_session_to_memory` を追加の指定なしで呼んだ場合の実装 |
| ADK | 記憶の検索は件数を指定せず、返るのは最大3件 | ライブラリの実装と、6件での検索の結果 |
| Google Cloud | Agent Runtime の呼び出しには分あたりの割り当てがある。今回の応答では上限30 | 1回の429の応答。上限はプロジェクトの設定で異なる可能性がある |
| Google Cloud | Identity Platform の ID トークンでは、Agent Runtime を呼べない | 検証1の1回の呼び出し |
| Google Cloud | 記憶の生成を指示する呼び出しが戻っても、記憶がすぐに使えるとは限らない | 検証4の1回の測定。かかる時間の仕様は確認していない |

## 今回の構成に依存すること
検証コードの作りや、設定の選び方で変わる点です。

| 考慮点 | 何に依存するか |
| --- | --- |
| 判定する場所を中継 API にまとめ、利用者には Agent Runtime を呼ぶ Google Cloud の権限を与えない | 利用者の権限の設定。利用者に権限を与えると、中継 API を通らずに呼べる可能性がある（確かめていない） |
| 本人の ID と許可の一覧はサーバー側で決めて渡し、値がないときは拒否する | 中継 API と `gate_specialists` の作り。ADK が自動で拒否するわけではない |
| 本人のデータを返す専門エージェントを共有の会話で使わせるかを決める | `user_id` をチームと役割の組にしたことと、権限の表の内容 |
| 共有の記憶に入った個人の好みは他の人への答えに使われることがある | `user_id` を組にしたことと、会話の本文だけから記憶を作ること |
| 記憶を使う画面や処理は生成の直後に引けない場合を考えておく | 生成を指示するタイミング。今回は発言の直後に指示した |
| 利用者をすぐに止める手段を決めておく | 中継 API が失効を検証していないこと。今回は所属の表から消すと直後に止まった |
| 共有の会話には個人の申請の内容が残り、同じ組の人と同じチームの管理者に見える。本人だけに見せる内容は共有の会話の外に出すことを検討する | `user_id` を組にしたことと、回答を履歴に保存すること |
| 拒否の理由と操作の成否は画面で表示する | 今回の画面の作り。拒否はモデルの文章だけで伝え、記憶の指示は成功を表示しない |

:::message
注意: 次のことは確かめていません。

- 専門エージェントを別のプロセスに分けて A2A（エージェント同士が通信するプロトコル）で呼ぶ構成。今回は同じプロセスで動かしました。分ける場合は `temp:` の値が呼び出し先に渡らないと考えられ、渡し方の設計が別に必要です。
- 権限を ID トークンのカスタムクレームに入れる構成。今回はリクエストのたびに表を読みました。
- ID トークンの失効まで検証する中継 API の動き
- 画面を Cloud Run に置いた場合の操作
:::

<br>

# おわりに
ADK のエージェントをチームで共有するときに、会話の読み書き、専門エージェントの呼び出し、記憶がどう分かれるのかを実際に検証して確認しました。画面でも操作して、拒否の理由が利用者に伝わらないことなどに気づきました。確認した回数は少ないため、同じ構成を作るときの確認の項目として使ってください。

<br>

# 参考リンク
- [ADK の Session と SessionService](https://adk.dev/sessions/session/)
- [ADK の State](https://adk.dev/sessions/state/)
- [ADK の Memory](https://adk.dev/sessions/memory/)
- [ADK の Callbacks](https://adk.dev/callbacks/)
- [Identity Platform のドキュメント（Google Cloud）](https://cloud.google.com/identity-platform/docs)
- [Agent Runtime のセットアップ（Google Cloud）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup)
