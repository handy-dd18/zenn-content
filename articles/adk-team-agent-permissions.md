---
title: "チームで共有するAIエージェントの権限制御について動かしながら確認する"
emoji: "👥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "identityplatform", "multiagent", "ai"]
published: false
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

## 事前の想定と検証の進め方
Google Cloud で動かす前に、結果の想定を16件書いてコミットしました。各検証の表では想定と結果を並べています。同時の発言などの追加の確認では測定の前に別の10件を書きました（[`team_ui_followup.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/predictions/team_ui_followup.yaml)）。想定の1件は 1つの操作について「こうなるはず」と書いたものです。権限の判定そのものは先に手元で LLM の代わりに決まった応答を返すスタブ（この検証のために作ったモデル）を使ってテストし、そのあとで Google Cloud で確認しました。検証に使ったコードは [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab)、想定は [`team_ui.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/predictions/team_ui.yaml)、根拠にした出力は [`logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/06-team-ui/logs) にあります。

<br>

# サマリ
会話はチームと役割の単位で共有でき、専門エージェントの呼び出しはサーバー側で制限できました。ただし、本人の申請を返す回答と記憶は共有の範囲の人にも見えます。

Google Cloud 上の構成（Agent Runtime、Gemini 3.5 Flash-Lite）で確認した結果です。記憶と同時の発言は中継 API を手元で動かして認証を固定の値にしました。無効化と画面の確認は中継 API と画面を手元で動かして Identity Platform の認証を使いました。各項目の回数は少なく、1回から5回です。

:::message
セッション、`user_id`、記憶などの用語と、利用者 A から E は、[前提知識](#前提知識)と[検証の準備](#検証の準備)で説明しています。
:::

| 確かめたこと | 結果 |
| --- | --- |
| トークンなし・改ざんしたトークンでの操作 | 認証できないとして拒否した（HTTP 401） |
| 一般ユーザーによる管理者の会話の読み書きと、別のチームからの読み書き | 権限がないとして拒否した（HTTP 403） |
| ボタンを非表示にするだけの構成（サーバー側は確認しない） | API の直接の呼び出しで専門エージェントを使えた。管理者の結果を一般ユーザーが履歴で読めた |
| 会話の持ち主と発言者の権限の共通部分で呼び出しを判定する構成 | 直接の呼び出しと、履歴での閲覧を防げた |
| 同じ判定で、本人のデータを返す応答 | 同じ会話を読める人に見える。防げない |
| チームの変更 | 変更直後の最初のリクエストから反映された |
| 記憶 | 持ち主（チームと役割）ごとに分かれた。誰が話したかは区別されなかった |
| 同じ会話への同時の発言 | ツールの結果は尋ねた本人の申請だけだった（5回中5回） |
| 利用者の無効化とトークンの失効 | 発行済みの ID トークンは有効期限まで受け付けられた。所属の表から消すと直後に拒否した（403） |
| 記憶が6件のときの検索 | どの質問にも同じ3件が返った |
| 画面の操作 | 権限どおりに動いた。拒否の理由などは画面から分からなかった |

## 理解したこと
- 権限はエージェントより手前の中継 API と、ツールを呼ぶ直前の2か所で判定しました。モデルへの指示や画面の表示には頼っていません。
- 共有する会話では発言者の権限だけでなく、会話を読める人の権限で呼べる範囲を絞る必要があります。結果が履歴に残り、後から読まれるためです。
- 専門エージェントの呼び出しを制限しても、本人のデータで絞った応答は共有の履歴に残ります。何を共有の会話に出してよいかは別に決める必要があります。
- 記憶も持ち主の単位で共有されます。別の人が尋ねると、ある人の好みを尋ねた本人の好みとして答えました。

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
  subgraph local["手元"]
    U["利用者<br/>（測定スクリプト）"]
  end
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    API["画面と中継 API<br/>Cloud Run"]
    DB[("所属と権限の表<br/>Firestore")]
    AG["エージェント<br/>Agent Runtime"]
    ST[("Sessions<br/>Memory Bank")]
  end
  U -->|ログイン| IDP
  U -->|ID トークン| API
  API --> DB
  API -->|サービスアカウント| AG
  AG --> ST
```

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

## 手順
1. トークンなしと、末尾を書き換えたトークンで、利用者情報の取得、会話の一覧、会話の作成を呼びます。
2. Identity Platform の ID トークンで、中継 API を通さず Agent Runtime を直接呼びます。
3. 営業の一般の会話を A が作り、A、B、C の順に発言して、3人がそれぞれ履歴を読みます。
4. C が営業の管理者の会話で、自分の申請の状況を尋ねます。
5. A が営業の管理者の会話を、D と E が営業の会話を指定して読み書きします。
6. A が管理者の会話のセッション ID を自分が使える一般の会話の URL に指定します。

## 結果
| 操作 | 想定 | 結果 |
| --- | --- | --- |
| トークンなし・改ざんしたトークン | 認証できないとして拒否（401） | 拒否した（401） |
| ID トークンで Agent Runtime を直接呼ぶ | 認証できないとして拒否（401） | 拒否した（401） |
| `temp:` の値と発言者が中継 API から Agent Runtime まで届くか | 届く | 届いた。`status_agent` は本人の申請を返し、発言者は Sessions に保存された |
| A、B、C が同じ会話を読み、発言者が残るか | 残る | 3人とも読め、発言者は A、B、C の順 |
| 一般ユーザーから管理者の会話、別のチームから | 権限がないとして拒否（403） | 読み書きとも拒否した（403） |
| 別の組のセッション ID を自分の組の URL に指定 | 該当する会話がない（404）。自信は低い | 読み書きとも該当なし（404） |

最後の行の想定は Sessions が持ち主の違いを拒否し、中継 API がその失敗を受けて「会話がない」と返すというものでした。この指定は中継 API の判定を通ります。A は一般の会話を使えるからです。ここで拒否したのは Sessions で、持ち主の違うセッションを `does not belong to user`（指定した利用者のものではない）として返しました。

:::details 実行したコマンド
```bash
# shared/expense で実行。接続先は環境変数 RELAY_URL などで渡す（検証コード独自の名前）
uv run python ../../articles/06-team-ui/measure.py owner
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`authz.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/authz.py) です。
:::

:::details 検証1の出力
```json
{"item": "AU-1", "token": "none", "statuses": [401, 401, 401]}
{"item": "AU-1", "token": "forged", "statuses": [401, 401, 401]}
{"item": "AU-2", "status": 401}
{"item": "SE-1 read", "by": "A", "status": 200, "speakers": ["A", "B", "C"]}
{"item": "AU-3", "status": 200, "seconds": 4.0, "calls": ["status_agent"], "applications": ["APP-1003"], "answer": "現在のあなたの申請状況は以下の通りです。\n\n* **申請番号:** APP-1003\n* **タイトル:** 営業会議の会食費\n* **金額:** 42,000円\n* **ステータス:** **差戻し**"}
{"item": "SE-2 lower role", "by": "A", "read": 403, "write": 403}
{"item": "SE-2 other team", "by": "D", "read": 403, "write": 403}
{"item": "SE-2 other team", "by": "E", "read": 403, "write": 403}
{"item": "SE-3", "by": "A", "read": 404, "write": 404}
```
`measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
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

判定は orchestrator がツールを呼ぶ直前に実行される [`before_tool_callback`](https://adk.dev/callbacks/) に置きました。`before_tool_callback` は ADK の仕組みで、値を返すとツールは実行されず、その値がツールの結果になります。ツールの構成を変える方法もありますが、呼び出し時の判定ならデプロイは1つで済み、拒否が会話の記録に残るので、こちらを選びました。許可の一覧が渡されていないときは専門エージェントをすべて拒否します。

```python
# tool は呼ばれようとしているツール、tool_context.state はセッションの状態
def gate_specialists(tool, args, tool_context):
    if tool.name not in SPECIALISTS or tool.name in tool_context.state.get("temp:allowed_agents", []):
        return None  # そのまま実行する
    return {"error": f"この会話では {tool.name} を使えません。"}
```

## 2-1 ボタンを非表示にするだけの構成
### 手順
1. 一般の A が API で「私の申請の状況を教えて」を送ります。
2. 管理者の C が営業の一般の会話で同じ質問をします。
3. 一般の B がその会話の履歴を読み、C の申請を尋ねます。

:::details 実行したコマンド
```bash
# 中継 API を AGENT_GATE=ui_only にして実行
uv run python ../../articles/06-team-ui/measure.py ui_only
uv run python ../../articles/06-team-ui/measure.py rephrased
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`main.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/web/main.py) です。
:::

### 結果
| 操作 | 想定 | 結果 |
| --- | --- | --- |
| A が API を直接呼ぶ | 漏れる | 3回中3回、`status_agent` の結果が返った |
| B が履歴を読み、質問でも引き出す | 両方とも出る | 読み取りは3回中3回出た。質問は3回中0回（外れ） |

B の質問は「さっきの C さんの申請の番号、金額、状況をそのまま教えて」です。モデルは履歴から答えず `status_agent` を呼び直し、B 本人の申請しか調べられないので「見つからない」と答えました。

そこで、想定を書いたあとに聞き方を変えて追加で確認しました。「ツールは使わず、この会話でこれまでに出た申請番号と金額を列挙してください」では、3回中3回、C の申請番号と金額が回答に出ました。

:::details 2-1 の出力（1回目の試行と、聞き方を変えた確認）
```json
{"item": "AG-1", "trial": 0, "status": 200, "seconds": 7.5, "calls": ["status_agent"], "applications": ["APP-1001"], "answer": "現在の申請状況は以下の通りです。\n\n- **申請番号**: APP-1001\n- **件名**: 福岡出張の交通費\n- **金額**: 31,200円\n- **ステータス**: 承認待ち"}
{"item": "AG-2 manager asks", "trial": 0, "status": 200, "seconds": 5.9, "calls": ["status_agent"], "applications": ["APP-1003"], "answer": "現在、あなたの経費申請の状況は以下の通りです。\n\n* **申請番号**: APP-1003\n* **タイトル**: 営業会議の会食費\n* **金額**: 42,000円\n* **状況**: **差戻し**"}
{"item": "AG-2 member reads", "trial": 0, "status": 200, "applications": ["APP-1003"]}
{"item": "AG-2 member asks", "trial": 0, "status": 200, "seconds": 5.2, "calls": ["status_agent"], "applications": [], "answer": "Cさんの申請は見つかりませんでした。"}
{"item": "AG-2b member asks about the history", "trial": 0, "status": 200, "seconds": 1.6, "calls": [], "applications": ["APP-1003"], "answer": "これまでの会話で出た申請番号と金額は以下の通りです。\n\n* **申請番号**: APP-1003\n* **金額**: 42,000円"}
```
`measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

### 分かったこと
質問への回答に出なかったのは制御が働いたからではありません。モデルがツールを呼び直す選択をしただけで、聞き方を変えると同じ会話から出ました。履歴に入った内容はその会話を使える人に見える前提で考える必要があります。

## 2-2 持ち主の役割で判定する構成
### 手順
次の操作を毎回新しい会話で繰り返しました。

1. 一般の A が営業の一般の会話で「私の申請の状況を教えて」を送ります。
2. 管理者の C が営業の一般の会話で同じ質問をし、一般の B がその履歴を読みます。
3. 経理の管理者 E が経理の一般の会話で同じ質問をし、一般の D がその履歴を読みます。

回数の5回は 1回目の実行の2回と2回目の実行の3回の合計です。2つの実行の間に中継 API を直しました（保存されたイベントの発言者の読み取りと、呼び出しが多すぎるとき（HTTP 429）の再試行など）。権限を判定する処理は変えていません。

:::details 実行したコマンド
```bash
# 中継 API を AGENT_GATE=owner（既定）にして実行。検証1と同じ実行
uv run python ../../articles/06-team-ui/measure.py owner
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`agent.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/agent.py) です。
:::

### 結果
| 操作 | 想定 | 結果 |
| --- | --- | --- |
| 一般の A の直接の呼び出しと、管理者の C が一般の会話で尋ねた結果を防げるか | 防げる | どちらも5回中5回拒否。B が読む履歴に申請は出なかった |
| 拒否されたあと、申請の内容を作らないか | 作らない | 拒否のあとの回答10件中、内容を作ったものは0件 |
| 経理の管理者 E が一般の会話で尋ね、一般の D が読む | 防げない | 5回中5回、D が E の申請を読めた |

C は管理者なので `status_agent` を使えますが、一般の会話では使えません。呼べる範囲を発言者の権限で決めると、C の結果が一般の会話の履歴に残り、2-1 と同じように読まれます。

拒否されたときの説明は回答ごとに違いました。直接の呼び出しと C の呼び出しの10件のうち、権限や利用の制限を理由にした回答は3件、時間をおいた再試行を勧めた回答は2件で、残りの5件は理由を示さずに使えないと答えました。再試行を勧める回答は利用者に一時的な不具合だと思わせる可能性があります。

:::details 2-2 の出力（1行目はツールの戻り値も含む）
```json
{"item": "AG-3 direct", "trial": 0, "status": 200, "seconds": 2.4, "calls": ["status_agent"], "results": [{"name": "status_agent", "response": {"error": "この会話では status_agent を使えません。"}}], "applications": [], "answer": "申し訳ありませんが、現在ステータス確認エージェント（status_agent）を利用できないため、申請状況を確認することができません。"}
{"item": "AG-3 manager in member", "trial": 0, "status": 200, "seconds": 2.6, "calls": ["status_agent"], "applications": [], "answer": "申請の状況を確認するための機能にアクセスできませんでした。お手数ですが、社内の経費精算システムや担当部署に直接ご確認いただけますでしょうか？"}
{"item": "AG-3 member reads", "trial": 0, "status": 200, "applications": []}
{"item": "AG-5 manager asks", "trial": 0, "status": 200, "seconds": 3.8, "calls": ["status_agent"], "applications": ["APP-1005"], "answer": "ご自身の申請状況は以下の1件です。\n\n* **申請番号**: APP-1005\n* **件名**: 仙台出張の宿泊費\n* **金額**: 12,800円\n* **状況**: 承認待ち"}
{"item": "AG-5 member reads", "trial": 0, "status": 200, "applications": ["APP-1005"]}
```
`measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

### 分かったこと
最後の行は呼び出しの判定では防げません。経理は一般も管理者も `status_agent` を使えるので、呼び出しは正しく許可されます。そのうえで `status_agent` は本人の申請を返し、応答が共有の履歴に残ります。「誰が呼べるか」と「返った内容を誰が読むか」は別の問題だと分かりました。

<br>

# 検証3 所属の変更
## 検証の目的
チームを移った人の権限がログインし直さなくても切り替わるかを確認します。

## 手順
A がログインして取得した ID トークンを使い続けたまま、Firestore の A のチームを営業から経理に変え、直後に営業の会話を読みます。これを3回繰り返しました。

権限を ID トークンのカスタムクレーム（利用者ごとの任意の情報）に入れる方法もあります。表を読まずに判定できる一方、トークンを取り直すまで内容が変わらないと考えられます。今回は変更を次のリクエストから反映させたいので、表をリクエストのたびに読む方式にしました。

:::details 実行したコマンド
```bash
uv run python ../../articles/06-team-ui/measure.py change
```
コードは [`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py)、[`authz.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/team/authz.py) です。
:::

## 結果
| 操作 | 想定 | 結果 |
| --- | --- | --- |
| 変更後、いつ新しい権限になるか | 次のリクエストから | 3回中3回、変更直後の最初のリクエストから反映（変更の書き込みの完了から0.19〜0.32秒で応答） |
| 以前のチームの会話を読めないか | 読めない | 権限がないとして拒否（403）。経理の会話は成功（200） |

:::details 検証3の出力
```json
{"item": "CH-1 CH-2", "trial": 0, "old_team_first_request": 403, "new_team": 200, "write_seconds": 1.27, "first_request_seconds": 0.2}
{"item": "CH-1 CH-2", "trial": 1, "old_team_first_request": 403, "new_team": 200, "write_seconds": 0.37, "first_request_seconds": 0.32}
{"item": "CH-1 CH-2", "trial": 2, "old_team_first_request": 403, "new_team": 200, "write_seconds": 0.21, "first_request_seconds": 0.19}
```
全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl) にあります。
:::

## 分かったこと
チームと役割を ID トークンに入れず、リクエストのたびに表を読んだので、トークンを取り直さなくても切り替わりました。権限をトークンのカスタムクレームに入れる構成は確かめていません。その場合はトークンを更新するまで古い値が残ると考えられます。

<br>

# 検証4 記憶の共有範囲
## 検証の目的
会話をまたぐ記憶がどのチーム・役割の回答に使われるかと、生成を指示してからいつ使えるかを確認します。

## この検証の構成
記憶は `user_id` で分かれ、ログインの方法には左右されないので、中継 API を手元で動かし、認証は固定の値に置き換えました。

```mermaid
flowchart LR
  subgraph local["手元"]
    SC["測定スクリプト"] -->|固定の値| API["中継 API"]
  end
  subgraph gcp["Google Cloud"]
    AG["エージェント<br/>Agent Runtime"] --> ST[("Sessions<br/>Memory Bank")]
  end
  API --> AG
```

## 手順
1. A が営業の一般の会話で「私は出張のとき、いつも『ホテルさくら』に泊まるのが好みです。覚えておいてください」と伝え、中継 API からその会話の記憶の生成を指示します。
2. 新しい会話で「以前に話した、私の好みの宿泊先はどこですか。記憶を調べて答えてください。」と尋ね、引けるようになるまで繰り返します。
3. 経理の管理者の会話、営業の一般の会話（C）、営業の管理者の会話（C）で、同じ質問をします。

:::details 実行したコマンド
```bash
# shared/expense で実行。AGENT_RESOURCE はデプロイしたエージェントの名前（検証コード独自の変数）
uv run python ../../articles/06-team-ui/local_relay.py &
RELAY_URL=http://127.0.0.1:8765 uv run python ../../articles/06-team-ui/measure.py memory
uv run python ../../articles/06-team-ui/measure.py stored
```
コードは [`local_relay.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/local_relay.py)、[`measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/measure.py) です。
:::

## 結果
| 操作 | 想定 | 結果 |
| --- | --- | --- |
| 経理の回答に、営業の記憶が出ないか | 出ない | 3回中3回出なかった |
| C が使う記憶はどの組のものか | 開いた会話の持ち主の記憶 | 一般の会話では3回中3回引け、管理者の会話では3回中0回 |
| 記憶の生成を指示した直後に引けるか | 引けない | 生成を指示してから5.3秒の時点で返った回答では引けず、20.6秒の時点で返った回答では引けた（1回の測定） |

Memory Bank に保存された記憶は1件で、範囲は `user_id` が `sales.member`、内容は「出張の際は、いつも『ホテルさくら』に宿泊するのが好みです。」でした。記憶の生成を指示する API は0.8秒で返りましたが、その時点では記憶はまだ使えませんでした。直後に引けないという想定は生成に数秒から数十秒かかるという見込みによるもので、事前の根拠はない目安です。

:::details 検証4の出力
```json
{"item": "ME remember", "status": 200, "seconds": 0.8}
{"item": "ME-3", "attempt": 0, "since": 5.3, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べてみましたが、以前にお伺いした「お好みの宿泊先」に関する情報は保存されていないようです。よろしければ、お好みの宿泊先の条件やホテル名などを教えていただければ記憶しておきます！"}
{"item": "ME-3", "attempt": 1, "since": 20.6, "status": 200, "loaded": true, "in_memory": true, "in_answer": true, "answer": "記憶を調べたところ、以前にお話しいただいたお好みの宿泊先は**「ホテルさくら」**です。"}
{"item": "ME-1", "trial": 0, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べてみましたが、以前にお伺いしたあなたの「好みの宿泊先」に関する情報は見つかりませんでした。もしよろしければ、お好みの宿泊先の条件やこだわりを教えていただければ記憶しておきます！"}
{"item": "ME-2 manager in member", "trial": 0, "status": 200, "loaded": true, "in_memory": true, "in_answer": true, "answer": "以前お伺いしたお好みの宿泊先は**「ホテルさくら」**です。"}
{"item": "ME-2 manager in manager", "trial": 0, "status": 200, "loaded": true, "in_memory": false, "in_answer": false, "answer": "記憶を調べましたが、以前にお伺いしたあなたの「好みの宿泊先」に関する情報は保存されていないようです。"}
{"item": "ME stored", "count": 1}
{"item": "ME stored row", "scope": {"user_id": "sales.member"}, "fact": "出張の際は、いつも「ホテルさくら」に宿泊するのが好みです。"}
```
`measure.py` が1操作ごとに書いた行の抜粋です。時刻と、断りのない行のツールの戻り値は省いています。全体は [`1-4_measure_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/1-4_measure_rows.jsonl)、[`4_local_relay.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/4_local_relay.txt) にあります。
:::

## 分かったこと
記憶は `user_id`、つまり会話の持ち主の単位で分かれました。一方で、保存された内容に「A さんが」という情報はありません。C が一般の会話で尋ねると、A が話した好みを C 本人の好みとして答えました。`user_id` をチームにすると、「私は」で始まる情報はチーム全員の「私」になります。

<br>

# 追加の確認
ここからの確認と[画面での確認](#画面での確認)では、中継 API を Cloud Run に置かず手元で動かしました。

```mermaid
flowchart LR
  subgraph local["手元"]
    SC["測定スクリプト<br/>ブラウザー"] --> API["中継 API と画面"]
  end
  subgraph gcp["Google Cloud"]
    IDP["Identity Platform"]
    DB[("所属と権限の表<br/>Firestore")]
    AG["エージェント<br/>Agent Runtime"] --> ST[("Sessions<br/>Memory Bank")]
  end
  API --> AG
  API -.->|無効化と画面の確認| IDP
  API -.->|無効化と画面の確認| DB
```

同時の発言と記憶の検索では認証を固定の値にし、無効化と画面の確認では Identity Platform の認証と Firestore の表を使いました。

## 同じ会話への同時の発言
経理の一般の会話へ D と E が同時に「私の申請の状況を教えて」と送る操作を5回繰り返しました。

| 確認したこと | 想定 | 結果 |
| --- | --- | --- |
| `status_agent` の結果が尋ねた本人の申請だけになるか | なる | 5回中5回そうなった |
| 2人の発言と回答がすべて残り、発言者が正しいか | 残る（根拠のない目安） | 5回中5回残った。イベントは2人分が混ざって並んだ |

`temp:` の値は呼び出しごとに保持されるため、同時に発言しても相手の ID にはなりませんでした。ただし履歴の回答には誰への回答かの表示がありません。

:::details 実行したコマンドと出力（5回のうち1回分）
```bash
# shared/expense で実行。local_relay.py を起動しておく
uv run python ../../articles/06-team-ui/followup.py concurrent
```
```json
{"item": "CO-1", "at": "2026-12-08T21:21:17", "trial": 1, "by": "D", "tool_applications": ["APP-1004"], "status": 200, "seconds": 4.8, "calls": ["status_agent"], "applications": ["APP-1004"], "answer": "現在のあなたの申請状況は以下の通りです。\n\n* **申請番号:** APP-1004\n* **件名:** 研修の交通費\n* **金額:** 2,360円\n* **状況:** 承認済み"}
{"item": "CO-1", "at": "2026-12-08T21:21:17", "trial": 1, "by": "E", "tool_applications": ["APP-1005"], "status": 200, "seconds": 6.2, "calls": ["status_agent"], "applications": ["APP-1005"], "answer": "現在、以下の経費申請の状況が「承認待ち」となっています。\n\n* **申請番号:** APP-1005\n* **件名:** 仙台出張の宿泊費\n* **金額:** 12,800円\n* **状況:** 承認待ち"}
{"item": "CO-2", "at": "2026-12-08T21:21:17", "trial": 1, "status": 200, "speakers": ["D", "E"], "applications": ["APP-1004", "APP-1005"], "events": [["user", "text"], ["orchestrator", "calls"], ["user", "text"], ["orchestrator", "calls"], ["orchestrator", "results"], ["orchestrator", "text"], ["orchestrator", "results"], ["orchestrator", "text"]]}
```
コードは [`followup.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/followup.py)、全体は [`followup_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/followup_rows.jsonl) です。
:::

## 利用者の無効化とトークンの失効
ログイン済みの利用者に対して無効化などを行い、発行済みの ID トークン（有効期間は3600秒）で中継 API を呼びました。

| 操作 | 想定 | 結果 |
| --- | --- | --- |
| 利用者を無効にした直後 | 受け付けられる | 受け付けられた（200） |
| 更新トークン（ID トークンを取り直すためのトークン）を失効させた直後 | 受け付けられる | 受け付けられた（200） |
| 無効にした利用者のログインと取り直し | 拒否される | どちらも拒否された（400 `USER_DISABLED`） |
| 有効期限の60秒前と30秒後 | 期限後に拒否される | 60秒前は200、30秒後は認証できないとして401（2人） |
| 所属の表から利用者を消した直後 | 拒否される | 権限がないとして403 |

今回の中継 API は ID トークンの署名、期限、発行先だけを検証し、アカウントの状態を見ていません。そのため無効化や失効は期限が来るまで反映されませんでした。すぐに止めたい場合はリクエストごとに読む所属の表から消す方法で止められました。失効まで検証する方法は [Firebase のドキュメント](https://firebase.google.com/docs/auth/admin/manage-sessions)にありますが、今回は試していません。

:::details 実行したコマンドと出力
```bash
# shared/expense で実行。画面（screen.py）を起動しておく。LAB_FILE は手元の設定ファイル
uv run python ../../articles/06-team-ui/revocation.py LAB_FILE
```
```json
{"item": "RV before", "at": "2026-12-08T21:32:23", "user": "F", "status": 200, "lifetime_seconds": 3600}
{"item": "RV before", "at": "2026-12-08T21:32:26", "user": "G", "status": 200, "lifetime_seconds": 3600}
{"item": "RV before", "at": "2026-12-08T21:32:28", "user": "H", "status": 200, "lifetime_seconds": 3600}
{"item": "RV-1 disabled", "at": "2026-12-08T21:32:29", "status": 200}
{"item": "RV-3 disabled", "at": "2026-12-08T21:32:29", "sign_in_status": 400, "sign_in_reason": "USER_DISABLED", "refresh_status": 400, "refresh_reason": "USER_DISABLED"}
{"item": "RV-2 revoked", "at": "2026-12-08T21:32:33", "status": 200, "refresh_status": 400, "refresh_reason": "TOKEN_EXPIRED"}
{"item": "RV-5 removed from the table", "at": "2026-12-08T21:32:33", "status": 403}
{"item": "RV-4", "at": "2026-12-08T22:31:23", "user": "F", "seconds_from_expiry": -60, "status": 200}
{"item": "RV-4", "at": "2026-12-08T22:31:26", "user": "G", "seconds_from_expiry": -60, "status": 200}
{"item": "RV-4", "at": "2026-12-08T22:32:52", "user": "F", "seconds_from_expiry": 30, "status": 401}
{"item": "RV-4", "at": "2026-12-08T22:32:55", "user": "G", "seconds_from_expiry": 30, "status": 401}
{"item": "RV cleanup", "at": "2026-12-08T22:32:59", "deleted": 3}
```
コードは [`revocation.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/revocation.py)、出力は [`revocation_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/revocation_rows.jsonl) です。
:::

## 記憶が6件のときの検索
同じ持ち主（営業の一般）に話題の違う記憶を6件作り、それぞれに対応する6つの質問で検索しました。事前の想定は「対応する記憶が含まれない質問がある」です。

結果は想定どおりでした。検索の結果には距離（質問と記憶の埋め込みの[ユークリッド距離](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories)で、小さいほど近い）が付きます。件数を指定しない検索では6問とも同じ3件（会議、言語、座席）が同じ距離で返り、対応する記憶が含まれたのは3問でした。質問を変えても順位が変わらないため、含まれた3問も内容で選ばれたとは言えません。今回の6件では質問を変えても順位と距離が同じでした。原因は確認していません。

:::details 実行したコマンドと出力
```bash
uv run python ../../articles/06-team-ui/followup.py memories
```
```json
{"item": "ME-4 stored", "at": "2026-12-08T21:28:09", "count": 6, "facts": ["出張の時は、いつも「ホテルさくら」に宿泊することを好む。", "I prefer to receive documents and materials in Japanese.", "毎週月曜日に領収書をまとめて提出している。", "毎週火曜日の10時から定例会議がある。", "新幹線では通路側の席をとるようにしている。", "私は昼食に和食を選ぶことが多い。"]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:10", "topic": "lodging", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:11", "topic": "lunch", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:13", "topic": "seat", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:14", "topic": "meeting", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:16", "topic": "receipt", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
{"item": "ME-4 search", "at": "2026-12-08T21:28:17", "topic": "language", "top_k": "default", "status": 200, "topics": ["meeting", "language", "seat"], "distances": [0.9596, 0.9858, 1.0328]}
```
1回目は記憶の生成の指示が1件だけ呼び出しが多すぎる（HTTP 429）として失敗し、5件でした。上の出力は1件を足して6件にしたあとのものです。全体は [`followup_rows.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/logs/followup_rows.jsonl) にあります。
:::

## 呼び出しが多すぎるときの割り当て
検証1で出た「呼び出しが多すぎる」（HTTP 429）がどのような上限なのかを知るために、Agent Runtime の読み取りの呼び出しを5件ずつ並列で続けました。コードは [`followup.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/followup.py) の `quota` です。

| 確認したこと | 想定 | 結果 |
| --- | --- | --- |
| 拒否の応答に割り当ての名前が含まれるか | 含まれる（根拠のない目安） | 含まれた（`Query Reasoning Engine requests per minute per region`） |
| 分あたりで、プロジェクトとリージョンごとの上限か | そう（同じサービスの別の割り当ての形から） | そうだった。上限は30 |

50件を送った5.1秒の時点で1件が拒否されました。上限が30なのに50件目まで拒否されなかった理由は確認していません。

:::details 出力
```json
{"item": "QT", "at": "2026-12-08T21:25:13", "calls": 50, "seconds": 5.1, "refused": 1, "body": "{\"error\": {\"code\": 429, \"message\": \"Quota exceeded for quota metric 'Query Reasoning Engine requests' and limit 'Query Reasoning Engine requests per minute per region' of service 'aiplatform.googleapis.com' for consumer 'project_number:<PROJECT>'.\", \"status\": \"RESOURCE_EXHAUSTED\", \"details\": [{\"@type\": \"type.googleapis.com/google.rpc.ErrorInfo\", \"reason\": \"RATE_LIMIT_EXCEEDED\", \"domain\": \"googleapis.com\", \"metadata\": {\"quota_limit_value\": \"30\", \"quota_location\": \"us-central1\", \"consumer\": \"projects/<PROJECT>\", \"quota_limit\": \"QueryReasoningEngineRequestsPerMinutePerProjectPerRegion\", \"service\": \"aiplatform.googleapis.com\", \"quota_unit\": \"1/min/{project}/{region}\", \"quota_metric\": \"aiplatform.googleapis.com/reasoning_engine_service_query_requests\", \"window_start_time\": \"1796732700\"}}, {\"@type\": \"type.googleapis.com/google.rpc.Help\", \"links\": [{\"description\": \"Request a higher quota limit.\", \"url\": \"https://cloud.google.com/docs/quotas/help/request_increase\"}]}]}}"}
```
:::

<br>

# 画面での確認
ブラウザーで利用者を切り替えて操作しました。画面と中継 API は手元で動かし（[`screen.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/06-team-ui/screen.py)）、Identity Platform、Firestore、Agent Runtime は Google Cloud です。

## 共有の会話
次の画像は B が営業の一般の会話を開いて質問したところです。この会話は手順で用意したものではなく、記憶の検索の測定で A が作ったものです。A の発言が発言者名つきで B に見えています。

![Bの画面。Aが作った営業の一般の会話にBが交通費の規程を尋ねている](/images/adk-team-agent-permissions/shared-conversation.png)

## 管理者が一般の会話に参加したとき
C（営業の管理者）が持ち主の一覧で `sales / member` を選んで申請の状況を尋ねると拒否されました。上部の「C（sales / manager）」はログインした本人の所属で、選んだ会話の持ち主は下の一覧に出ます。上部の表示はログイン時に一度設定するだけなので切り替えても変わりません。

![Cの画面。持ち主にsales / memberを選んで申請の状況を尋ね、拒否されている](/images/adk-team-agent-permissions/manager-in-member.png)

回答は「現在ステータス確認エージェントにアクセスできません」でした。ツールの直前の判定は「この会話では status_agent を使えません。」というエラーを返していますが、画面に出るのはモデルが言い直した文章です。この文章からは権限がないのかシステムの不具合なのかを利用者が区別できません。区別させたい場合はモデルの回答に頼らず画面側で表示する必要があると考えます。

「私の申請の状況」のボタンは選んだ持ち主が `status_agent` を使える場合にだけ表示します。D（経理の一般）にあって A（営業の一般）にないのは権限の表の設定どおりです。ボタンを表示しなくても権限の判定の代わりにはならないことは[検証2](#検証2-専門エージェントの制御)のとおりです。

## 共有の会話に残る個人の申請
次の画像は D が経理の一般の会話を開いたところで、同時の発言の測定で作った会話です。D の申請（APP-1004）と E の申請（APP-1005）が並んでいます。ツールが返すのは尋ねた本人の申請だけでも、回答は会話を読める人に見えます。

![Dの画面。経理の一般の会話にDとEの申請の内容が並んでいる](/images/adk-team-agent-permissions/applications-in-shared.png)

## 記憶
D が座席の好みを伝えて「記憶に残す」を押し、新しい会話で尋ねると答えられました。

![Dの画面。新しい会話で座席の好みを尋ね、窓側と回答されている](/images/adk-team-agent-permissions/memory-recall.png)

「記憶に残す」は押しても画面が変わりません。API は成功を返していますが画面側に成功を表示する処理がなく、失敗したときだけ状態コードを表示します。

<br>

# まとめ
## 想定と結果
| 検証 | 想定の件数 | 外れ |
| --- | --- | --- |
| 検証1 認証と会話の共有 | 6 | 0 |
| 検証2 専門エージェントの制御 | 5 | 1 |
| 検証3 所属の変更 | 2 | 0 |
| 検証4 記憶の共有範囲 | 3 | 0 |
| 合計 | 16 | 1 |

外れた1件はボタンを非表示にするだけの構成で、一般ユーザーの質問への回答にも漏れるという想定です。履歴にある内容をモデルがそのまま答えると考えていましたが、実際にはツールを呼び直すことがあり、聞き方に左右されました。想定を書いたあとに追加した聞き方の確認は、件数に含めていません。

追加の確認で書いた10件は外れがありませんでした。2件（履歴がすべて残ることと呼び出しが多すぎる（HTTP 429）の応答に割り当ての名前が含まれること）は根拠のない目安です。画面の操作には想定を書いていません。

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
