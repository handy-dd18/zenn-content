---
title: "ADKのマルチエージェントの権限分離とトレースについて実行して確認する"
emoji: "🔐"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "iam", "cloudtrace", "ai"]
published: false
---
# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK でマルチエージェントを作って学ぶ中で、業務で使うときに欠かせない、権限をエージェントごとに分ける方法と、1つの問い合わせが複数のエージェントを通る様子の追跡を実際に検証して確認しました。

## 検証の背景と目的
マルチエージェントでは利用者の問い合わせを受ける orchestrator（専門エージェントに仕事を振り分けるエージェント）が専門エージェントを呼びます。2本目の記事で、利用者を区別する `user_id` は既定では専門エージェントに伝わらないことを確認しました。呼び出し元がメタデータで伝える方法もありますが、その `user_id` は呼び出し元の申告です。専門エージェントのサーバーに届くのが認証済みの orchestrator だけという前提でのみ、この方法は安全です。この前提を成り立たせるのが呼び出し元の認証とエージェントごとの権限です。本記事で確かめたのは orchestrator の SA から呼び出しのロールを外す場合で、専門エージェントの SA やほかの ID からの呼び出しが拒否されるかは確認していません。

また、問い合わせが複数のエージェントを通ると、失敗や遅れがどのエージェントで起きたのかをエージェントごとのログだけでは追いにくくなります。1つの問い合わせを1本のトレースで追えれば、通った順序と各エージェントの処理時間を 1か所で確認できます。

そこで、次の3点を確認しました。

- エージェントごとにサービスアカウント（SA）を分け、用途ごとに分けたロールを付けられるか。ロールを外したとき、呼び出し側にどう見えるか
- 1つの問い合わせが複数のエージェントを通るとき、1本のトレースで追えるか
- Agent Gateway（エージェントの通信を経由させて統制する Google Cloud の機能）がこの検証に使ったプロジェクトで使えるか

SA、ロール、トレース、Agent Gateway といった用語は[前提知識](#前提知識)で説明しています。

## 検証した対象と選んだ理由
権限は Google Cloud の IAM（アクセス権を管理する仕組み）で、エージェントの実行環境である Agent Runtime に付けた SA のロールを対象にしました。トレースは ADK が標準で対応している OpenTelemetry（トレースを出力するための共通の仕組み）と Google Cloud の Cloud Trace を対象にしました。まず費用がかからない手元で動きを確かめ、そのあと Google Cloud で確かめています。次の4つの検証に分けました。

| 検証 | 場所 | 調べること |
| --- | --- | --- |
| 検証1 | 手元 | A2A でつないだ3つのプロセスで、1つの問い合わせが1本のトレースになるか |
| 検証2 | Google Cloud | エージェント1台を Agent Runtime に出し、orchestrator の SA からロールを外すと、呼び出しがどう失敗するか。反映に何秒かかるか。セッションと記憶の操作に必要な権限は何か |
| 検証3 | Google Cloud | Agent Runtime 上の1台が Cloud Trace にトレースを出すか。指定やロールでトレースがどう変わるか |
| 検証4 | Google Cloud | 3台を Agent Runtime に出し、ロールを外すと利用者への応答がどうなるか。本物の LLM ではどんな返事になるか。トレースは1本につながるか |

検証2と検証3は1台のエージェントを権限とトレースの確認だけに使います。orchestrator が専門エージェントを呼ぶ構成は検証4で確認します。1台で先に確認するのは 3台を作る前に、権限とトレースの基本的な挙動を少ない資源で確かめるためです。

Agent Gateway はドキュメントと `gcloud` で、使えるかどうかを確認しました（[Agent Gateway が使えるかの確認](#agent-gateway-が使えるかの確認)）。

全体の構成は次のとおりです。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    v1["検証1<br>エージェント3つ（別プロセス）"]
    script["実験スクリプトと Terraform"]
  end
  subgraph gcp["Google Cloud"]
    one["検証2・3<br>Agent Runtime 1台"]
    three["検証4<br>Agent Runtime 3台"]
    iam["IAM<br>SA とロール"]
    trace["Cloud Trace"]
  end
  script --> one
  script --> three
  script --> iam
  one --> trace
  three --> trace
```

## 検証前の想定と検証の進め方
動かす前に、結果の想定を書いてコミットしました。想定の1件は1つの操作について、実行前に「こうなるはず」と書いた期待する結果です（たとえば「ロールを外した直後の呼び出しは権限がないとして拒否される（HTTP 403）」）。各検証の末尾の表では1行を1件として想定と結果を並べています。想定が外れた箇所は理解が足りていなかった点です。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。

クラウドの確認は作成の前に費用の見込みを確認し、確認のたびに作った資源を削除しました。

## シリーズの構成
本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの4本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| # | 題材 | 確認すること |
| --- | --- | --- |
| 1 | [状態の置き場所](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state) | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2 | [専門エージェントの分割単位](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-02-split-unit) | 専門エージェントを同じプロセスで呼ぶ場合と別のプロセスにして呼ぶ場合の違い |
| 3 | [障害注入](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-03-fault-injection) | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4（本記事） | 権限の分離とトレース | 権限をエージェントごとに分ける方法と、1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5 | RAG と元の文書の更新 | 検索が外れたり古い版を引いたりしたときの応答と元の文書を更新したときの反映 |

3本目は部品が壊れる例として、呼び出し権限を外す場合も扱います。本記事はその権限をエージェントごとに分ける設計と外したときに呼び出し側にどう見えるかを中心に確認します。

<br>

# サマリ
検証して確認した結果と理解したことをまとめます。

:::message
SA、ロール、カスタムロール、スパン、トレース、Agent Gateway などの用語は[前提知識](#前提知識)で説明しています。
:::

## 検証で何が起きたか
検証ごとに、条件と結果を並べました。

| 検証 | 条件 | 結果 |
| --- | --- | --- |
| 検証1（手元） | トレースの文脈を渡す計装なし | プロセスごとに別のトレース（6本）。3つのサービスを含むトレースはない |
| 検証1（手元） | 計装あり（`traceparent` を渡す） | 3つのサービスにまたがる1本のトレース（305スパン）。親子の関係もつながる |
| 検証2（Google Cloud） | orchestrator の SA から `agent_invoker` を外す | 呼び出しは権限がないとして拒否される（HTTP 403）。反映に約51〜59秒。戻すと約106秒で成功に戻る |
| 検証2（Google Cloud） | セッションと記憶の操作を権限の組を変えて呼ぶ | 最初に作った `state_user` はイベントの追加と一覧が権限不足で拒否される。8つの権限にすると8操作すべて成功 |
| 検証3（Google Cloud） | テレメトリを有効にして1台をデプロイ | 8スパンのトレースが出る。有効か無効かを指定しないでデプロイ（`agentplatform` SDK）しても出る。`false` を指定すると出ない |
| 検証3（Google Cloud） | トレース用のロール `cloudtrace.agent` を外す | 応答は成功のままトレースが出なくなる（8回の呼び出しで8本から0本）。ログにはトレースの送信が拒否されたエラー |
| 検証4（Google Cloud） | 3台に、エージェントごとの SA とロールを付ける（モデルとエージェントの呼び出しはカスタムロール） | UC-1〜3 が成功する |
| 検証4（Google Cloud） | orchestrator の SA から `agent_invoker` を外す | 利用者への応答は通信上は成功（HTTP 200）で、タスクは完了（`COMPLETED`）扱い。本文に専門エージェントの呼び出しが拒否された旨（「A2A request failed: HTTP Error 403」）が入り、期待する内容は含まれない（UC-1〜3 すべて） |
| 検証4（Google Cloud） | 同じ条件で本物の LLM（Gemini 3.5 Flash-Lite） | 9回すべて成功の応答で完了扱い。返事は情報を取得できなかったことを伝える返事 |
| 検証4（Google Cloud） | 3台のトレース（環境変数でテレメトリを有効にしただけ） | 3台ともトレースが出る。エージェントごとに別のトレースで、複数のエージェントにまたがるものは0本 |
| 検証4（Google Cloud） | httpx の計装のパッケージを足す | orchestrator と専門エージェントにまたがる1本のトレースになる（UC-3 は3台、249スパン） |
| Agent Gateway | ドキュメントと `gcloud` | ドキュメントでは2026年6月22日に一般提供（GA）。Network Services API を有効にすると、ゲートウェイの一覧は取得できる（0件）。コンソールの一覧も空。作成と通信は未確認（[詳細](#agent-gateway-が使えるかの確認)） |

表の補足は次のとおりです。

- 「ロールを外す」は `terraform apply` で SA へのロールの付与を削除することです。`agent_invoker` はエージェントを呼ぶ権限のカスタムロール、`cloudtrace.agent` はトレースを書き込む既定のロールを指します。
- 検証4ではランタイムのログに `resourcemanager.projects.get` の `PermissionDenied` が出ていましたが、トレースは出ました（[4-4](#4-4-3台のトレース)）。
- Cloud Trace の本数とつながり方は全ページを読む Cloud Trace API の一覧で確認しました。コンソールの画面では一部のトレースだけを開いて確認しています（[3-1](#3-1-テレメトリを有効にした1台のトレース)、[4-4](#4-4-3台のトレース)）。確認できなかった項目は[運用上の考慮点](#検証で確認できなかったこと)に並べました。
- 検証4は本物の LLM の確認（[4-3](#4-3-本物の-llm-の返事)）だけが Gemini で、ほかはスタブモデルです。

## 理解したこと
- 既定のロールの `roles/aiplatform.user` はモデルを呼ぶ権限と別のエージェントを呼ぶ権限をまとめて持ちます。専門エージェントに付けると他のエージェントを呼べてしまうので、権限をエージェントごとに分けるにはカスタムロールに分ける必要がありました。
- 呼び出し権限を外すと、エラー本文に足りない権限の名前が出ますが、エージェントが存在しない場合と同じ文面です。今回の検証2では外してから拒否されるまで約51〜59秒で、変更の直後は成功することがありました。[公式のドキュメント](https://docs.cloud.google.com/iam/docs/access-change-propagation)の目安は通常2分、7分以上かかることもあります。
- orchestrator は専門エージェントの呼び出しが拒否されても、利用者への HTTP エラーにしません。利用者には成功の応答で、失敗が本文に書かれた返事が届きます。
- トレースはエージェントごとに別のプロセスで動かすと、既定ではエージェントごとに別々になります。トレースの文脈を HTTP で渡す計装を足すと、1本につながりました。手元でも Agent Runtime でも同じでした。
- トレースは出ていないことに気付きにくい部品です。書き込むロールを外しても、エージェントは応答し続け、失敗はランタイムのログにだけ出ました。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は LLM を使って問い合わせに答えるエージェントを Python などで書くためのフレームワークです。この記事には次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| セッション | 利用者とエージェントの1つの会話。セッション ID で区別する |
| タスク | A2A でエージェントに依頼した1件の処理とその状態（`COMPLETED` など）。A2A サーバーが保存する |
| `user_id` | 利用者を区別する ID |
| A2A | エージェント同士が通信するためのプロトコル |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動く |
| orchestrator | 利用者の問い合わせを受け、内容に応じて専門エージェントを呼ぶエージェント |
| 専門エージェント | 1つの仕事だけを担当するエージェント。この記事では規程を検索する `policy_agent` と申請の状況を調べる `status_agent` |
| スタブ | 本物の LLM の代わりに、決まった形で返事を作る模擬のモデル。LLM の費用と返事のばらつきをなくし、権限とトレースの挙動だけを見るために使う。この記事では検証1と検証4（4-3 を除く）で使った |
| マネージドの A2A エージェント | Agent Runtime に、A2A で呼べる形でデプロイするための仕組み（Vertex AI SDK の `A2aAgent`）。検証4で使った |
| Agent Runtime | ADK などで作ったエージェントをホスト、デプロイ、スケールするための、Google Cloud のフルマネージドの実行環境。インスタンス数の最小を0にすると、利用がないときはインスタンスが0台になる |

## 検証で扱うユースケース
経費精算の問い合わせを題材にしました。orchestrator が問い合わせを受け、規程の質問は `policy_agent`、申請の状況は `status_agent` に振り分けます。検証では次の3つの問い合わせを送りました。

| ID | 問い合わせ | 通るエージェント |
| --- | --- | --- |
| UC-1 | 「宿泊費の上限を教えて」（規程を尋ねる） | orchestrator、`policy_agent` |
| UC-2 | 「APP-0001 の状況は？」（申請の状況を尋ねる） | orchestrator、`status_agent` |
| UC-3 | 「交通費の規程と私の申請の状況を教えて」（両方を尋ねる） | orchestrator、`policy_agent`、`status_agent` |

シリーズの他の記事には同じ会話の続きを尋ねる UC-4 と以前の会話で伝えたことを尋ねる UC-5 があります。この記事ではエージェント間の呼び出しだけを調べるので、UC-4 と UC-5 は検証対象外です。

## 権限に関する用語
| 用語 | 意味 |
| --- | --- |
| サービスアカウント（SA） | 人ではなく、プログラムに与える Google Cloud 上の ID。Agent Runtime ではエージェントを動かすときの ID として指定できる |
| 権限（permission） | 1つの操作を許す設定。たとえば `aiplatform.reasoningEngines.query` は Agent Runtime のエージェントを呼び出す権限 |
| ロール | 権限をまとめたもの。ID にロールを付けて、権限を与える |
| カスタムロール | 自分で権限を選んで作るロール。既定のロールが必要な権限より広いときに使う |
| 借用（impersonation） | 自分の資格情報で、別の SA になりかわってトークンを取得すること。借用にはその SA に対する `roles/iam.serviceAccountTokenCreator` が要る |

`roles/aiplatform.user` は Vertex AI の利用に使う既定のロールです。このロールにはモデルを呼ぶ権限（`aiplatform.endpoints.predict`）と Agent Runtime のエージェントを呼ぶ権限（`aiplatform.reasoningEngines.query`）の両方が入っています（`gcloud iam roles describe roles/aiplatform.user` で確認しました。該当の行は [`0_roles.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/0_roles.txt) にあります）。

## トレースに関する用語
| 用語 | 意味 |
| --- | --- |
| スパン | 処理1つ分の、開始と終了の記録。「エージェントを実行した」「ツールを呼んだ」などが1スパン |
| トレース | 1つの問い合わせに関するスパンの集まり。同じ `trace_id` を持つ |
| OpenTelemetry | スパンなどを出力するための共通の仕組み。ADK が対応している |
| `traceparent` | トレースの識別子を HTTP ヘッダーで次のプロセスへ渡すための標準的な形式 |
| Cloud Trace | Google Cloud のトレースの保存と表示のサービス。Agent Runtime のエージェントは有効にすると、ここにスパンを出力する |
| `invoke_workflow`、`invoke_agent`、`execute_tool`、`generate_content` | ADK が出すスパンの名前。順に、実行全体、エージェントの実行、ツールの呼び出し、モデルの呼び出し |
| Agent Gateway | Google Cloud のドキュメントではエージェントの通信を経由させて統制する機能とされている。この記事では使えるかどうかだけを確認した |

<br>

# 検証の準備
## 環境
- 検証1: `google-adk` 2.15.1、`a2a-sdk` 1.4.0、`opentelemetry-sdk` 1.45.2、`opentelemetry-instrumentation-httpx` と `opentelemetry-instrumentation-starlette` 0.66b2。モデルはスタブ
- 検証2・3: `sample_agent`（リポジトリにある、時刻を答える単純なエージェント。Gemini 3.5 Flash-Lite）。Agent Runtime のカスタムコンテナとしてデプロイした
- 検証4: `google-adk` 2.15.1、`a2a-sdk` 1.4.0。Agent Runtime のマネージドの A2A エージェントとしてデプロイした。モデルはスタブ（4-3 だけ Gemini 3.5 Flash-Lite）
- リージョンは `us-central1`、Terraform は 1.11.4

## 検証の範囲と実行場所
| 確認すること | 場所 | 状況 |
| --- | --- | --- |
| トレースが A2A のプロセスをまたいでつながるか | 手元 | 検証1 |
| ロールを外したときの失敗の仕方 | Google Cloud | 検証2、検証4 |
| Agent Runtime からトレースが出る条件 | Google Cloud | 検証3、検証4 |
| Cloud Trace のコンソール画面での見え方 | Google Cloud | 検証3、検証4（一部のトレースだけ） |
| Agent Gateway の一覧の取得 | Google Cloud | `gcloud` とコンソール画面で確認（作成は未確認） |
| セッションと記憶の操作に必要な権限 | Google Cloud | 検証2（API を直接呼んで確認） |

:::details 作成した Google Cloud のリソース
検証用に、このリポジトリの `articles/04-permissions-tracing/infra/` の Terraform で、次のリソースを作り、測定ごとに削除しました。名前はすべて `lab-a04` で始まります。

| リソース | 数 | 内容 |
| --- | --- | --- |
| サービスアカウント | 3 | orchestrator、policy、status のエージェントごとに1つ |
| カスタムロール | 3 | モデル呼び出し、エージェント呼び出し、セッションと記憶 |
| プロジェクトへのロールの付与 | 17（orchestrator 7、専門エージェントが各5） | エージェントごとに必要なロールだけを付ける。付与は `google_project_iam_member`（加算のみ）で行い、`iam_policy` や `iam_binding` は使わない |
| SA に対する付与 | 4 | 自分が各 SA を付けてエージェントをデプロイするための付与が3つと、orchestrator の SA を借用するための付与が1つ |
| ステージング用の Cloud Storage バケット | 1 | 検証4のデプロイ用 |
| Agent Runtime | 1または3 | 検証2・3は1台（2-4 はコードのない別の1台、3-2 は指定を変えた3台）、検証4は3台 |
:::

## 方式の選び方
- **手元と Google Cloud**: トレースがプロセスをまたぐかは手元で確かめられます。IAM のロールと Agent Runtime のテレメトリは Google Cloud にしかないので、検証2以降はクラウドで確かめました。
- **カスタムコンテナとマネージドの A2A エージェント**: 検証2・3はリポジトリに先にあった `sample_agent` を自分の Dockerfile で作るカスタムコンテナとしてデプロイしました。検証4は A2A で呼び合う構成が必要で、カスタムコンテナで A2A を公開する方法がドキュメントになかったため、2本目の記事で選んだ Vertex AI SDK の `A2aAgent` を使いました（[ADR-0011](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/docs/adr/0011-managed-a2a-agent-for-runtime.md)）。
- **スタブと Gemini**: 権限とトレースの確認は返事の中身に左右されないので、検証1と検証4はスタブにしました。検証4の 4-3 だけは失敗を受け取った本物の LLM がどう答えるかを見るために Gemini にしました。
- **ファイルへの書き出しと Cloud Trace**: 手元ではスパンをファイルに書き出し、クラウドでは Cloud Trace を使いました。本数とつながり方は API の一覧で数え、画面での見え方を一部だけ確認しました。

## 設定の一覧
この記事のコマンドに出てくる名前です。「定義元」が「検証コード」のものは検証用リポジトリが独自に決めた設定で、ADK や Google Cloud の標準の設定ではありません。

| 名前 | 定義元 | 意味 |
| --- | --- | --- |
| `GOOGLE_CLOUD_PROJECT` | Google Cloud | 使うプロジェクトの ID |
| `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY` | Agent Runtime | エージェントのテレメトリ（トレースなど）を有効にするか |
| `RUNTIME_ENABLE_TELEMETRY` | 検証コード | 上の環境変数を `sample_agent` のデプロイで付ける指定（`true` か `false`） |
| `RUNTIME_SERVICE_ACCOUNT` | 検証コード | デプロイするエージェントを動かす SA |
| `AGENT_DISPLAY_NAME` | 検証コード | Agent Runtime の表示名（検証4では3台の名前の接頭辞） |
| `SESSION_BACKEND` | 検証コード | 会話の保存先。`memory` はプロセスのメモリで、再起動すると消える |
| `STAGING_BUCKET` | 検証コード | デプロイするファイルを置く Cloud Storage のバケット |
| `MODEL_BACKEND` | 検証コード | モデルをスタブ（`stub`）にするか Gemini（`gemini`）にするか |
| `TRACE_PROPAGATION` | 検証コード | `true` にすると、手元の検証でトレースの文脈を渡す計装を有効にする |
| `TF_VAR_…` | Terraform | `TF_VAR_名前` の環境変数で、Terraform の同じ名前の変数に値を渡す仕組み |
| `withheld_roles`、`state_permissions` | 検証コード（Terraform の変数） | 付けずにおくロール、`state_user` に入れる権限 |
| `deployer_members`、`impersonators` | 検証コード（Terraform の変数） | SA を指定してデプロイできる人、SA を借用できる人 |
| `--engine`、`--sa` | 検証コードの引数 | 呼ぶ Agent Runtime、借用する SA |
| `--repeat`、`--pace`、`--label`、`--since` | 検証コードの引数 | 繰り返しの回数、呼び出しの間隔（秒）、結果に付ける名前、この時刻より後のトレースを一覧する |

各節の「実際の出力」の元は [`logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/README.md) にまとめました。`<ID>` や `<PROJECT>` は識別子を置き換えたもので、`…` は省略した箇所です。

<br>

# 検証1 A2A のプロセスをまたいだトレース（手元）
## 検証の目的
orchestrator と2つの専門エージェントを A2A でつないだ別々のプロセスとして動かしたとき、1つの問い合わせが1本のトレースになるかを確認します。トレースの識別子（`trace_id`）が HTTP のリクエストを越えて次のプロセスに渡される必要があるので、渡す仕組みを足した場合と足さない場合を比べます。

```mermaid
flowchart LR
  subgraph local["手元のPC（Google Cloud は使わない）"]
    s["trace_local"] --> o["orchestrator"]
    o -- "A2A" --> p["policy_agent"]
    o -- "A2A" --> t["status_agent"]
    o & p & t -.-> f[("スパンのファイル")]
  end
```

## 1-1 既定の計装でのトレース
### 手順
orchestrator、`policy_agent`、`status_agent` を3つの別プロセスとして起動し、UC-3 を orchestrator に1回送りました。各プロセスは終わったスパンを自分のファイルに書き出します。実行後に、全プロセスのスパンを `trace_id` でまとめ、1本のトレースにいくつのサービスが入っているかを数えました。ファイルに書き出すのは 3つのプロセスのスパンを外部のサービスなしで1か所に集めるためです。

:::details 実行したコマンド
ファイル: [`trace_local.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/trace_local.py)、[`tracing.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/tracing.py)、[`trace.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/trace.yaml)

`shared/expense` で実行します。`--out` はスパンを書き出すディレクトリです。

```bash
uv run python -m experiments.trace_local --out /tmp/trace_off
```
:::

### 結果
トレースは6本できました。3つのサービスはそれぞれ自分のトレースを持ち、1本のトレースに入っているサービスは1つだけでした。

| トレース | サービス | スパン数 |
| --- | --- | --- |
| 1 | orchestrator | 102 |
| 2 | `policy_agent` | 76 |
| 3 | `status_agent` | 76 |
| 4〜6 | 各サービス | 各1 |

:::details 実際の出力（トレースごとのサービスとスパン数）
`roots` は根のスパンの数、`orphans` は親が見つからないスパンの数です。先頭の2本を抜き出しました。全体は [`1_trace_local_off.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/1_trace_local_off.json) にあります。

```text
"trace_count": 6,
{"trace": "7e357db9", "services": ["orchestrator"], "spans": 102, "roots": 1, "orphans": 0}
{"trace": "8cc5ee50", "services": ["policy_agent"], "spans": 76, "roots": 1, "orphans": 0}
```
:::

### 分かったこと
計装を足さない構成では orchestrator が専門エージェントを呼んでも、トレースは1本にならず、プロセスごとに別々になります。呼び出し側のスパンと受け側のスパンが同じ `trace_id` で結ばれないためです。

## 1-2 トレースの文脈を渡す計装を足す
### 手順
呼び出し側の HTTP クライアント（httpx。A2A クライアントが使う）に `traceparent` を付ける計装と受け側の Starlette にそれを取り出す計装を有効にして、同じ問い合わせを送りました。計装は環境変数 `TRACE_PROPAGATION=true` で切り替えます。

:::details 実行したコマンド
ファイル: [`trace_local.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/trace_local.py)、[`tracing.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/tracing.py)

```bash
uv run python -m experiments.trace_local --out /tmp/trace_on --propagation
```
:::

### 結果
orchestrator、`policy_agent`、`status_agent` の3つを含む、305スパンの1本のトレースができました。根のスパンは1つで、親が同じトレースの中に見つからないスパンはありませんでした。ほかに、各4スパンの小さなトレースが4本できています。何の呼び出しか（エージェントカードの取得など）は確認していません。

| 条件 | トレース数 | 3つのサービスを含むトレース |
| --- | --- | --- |
| 計装なし | 6 | なし |
| `TRACE_PROPAGATION=true` | 5 | 1本（305スパン） |

1本にまとまったトレースで、`policy_agent` 側の `invoke_agent` から根までの親をたどると、次の順でした。`status_agent` も同じ形です。

```text
orchestrator: invoke_agent orchestrator
  > execute_tool policy_agent
  > invoke_workflow policy_agent > invoke_agent policy_agent
  > POST（httpx のクライアントスパン）
  > policy_agent: POST /（Starlette のサーバースパン）
  > invoke_workflow policy_agent > invoke_agent policy_agent
```

:::details 実際の出力（1本にまとまったトレースと親の並び）
保存したスパンから親をたどった結果です。上が根です。上に示した並びはこの出力を要約したものです。全体は [`1_trace_local_on.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/1_trace_local_on.json)、[`1-2_parent_chain.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/1-2_parent_chain.txt) にあります。

```text
"trace_count": 5,
{"trace": "162f3332", "services": ["orchestrator", "policy_agent", "status_agent"], "spans": 305, "roots": 1, "orphans": 0}
orchestrator: invoke_agent orchestrator (INTERNAL)
orchestrator: execute_tool policy_agent (INTERNAL)
orchestrator: invoke_workflow policy_agent (INTERNAL)
orchestrator: invoke_agent policy_agent (INTERNAL)
orchestrator: POST (CLIENT)
policy_agent: POST / (SERVER)
…
policy_agent: invoke_agent policy_agent (INTERNAL)
```
:::

### 分かったこと
トレースの文脈を渡す計装を呼び出し側と受け側の両方に足すと、3つのプロセスにまたがる1本のトレースになり、親子の関係も保たれます。orchestrator は専門エージェントを `AgentTool`（エージェントをツールとして呼ぶ ADK の部品）で包んで呼ぶため、`execute_tool policy_agent` のスパンの下に、呼び出し側の `invoke_agent` が付きます。

### 検証前の想定と結果
| 項目 | 想定 | 結果 |
| --- | --- | --- |
| 既定の計装でのトレース | プロセスごとに別のトレースになる | 別のトレース（6本） |
| 計装を足した後のトレース | 1本になる | 1本（305スパン） |
| 専門エージェントの呼び出しのスパン | 親子の関係に現れる | 現れた |

<br>

# 検証2 ロールを外したときの失敗（Google Cloud）
## 検証の目的
エージェントごとに SA を分け、用途ごとに分けたロールを付けたうえで、orchestrator の SA から、別のエージェントを呼ぶロールを外します。外したときに、呼び出しがどのような形で失敗するか、外してから失敗するまでに何秒かかるかを確認します。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    c["invoke_as<br>orchestrator の SA を借用"]
    tf["Terraform<br>ロールを外す・戻す"]
  end
  subgraph gcp["Google Cloud"]
    iam["IAM"]
    rt["Agent Runtime 1台<br>sample_agent（policy の SA）"]
  end
  tf --> iam
  c -- "呼び出し" --> rt
  iam -. "許可か拒否を判定" .-> rt
```

## 2-1 エージェントごとの SA とロール
### 手順
`roles/aiplatform.user` には別のエージェントを呼ぶ権限も入っています。専門エージェントにこのロールを付けると、他のエージェントを呼べてしまうので、モデルを呼ぶ権限とエージェントを呼ぶ権限を別のカスタムロールに分けました。Terraform で、orchestrator、`policy_agent`、`status_agent` ごとに SA を作り、次のロールを付けました。

| ロール | orchestrator | 専門エージェント |
| --- | --- | --- |
| モデル呼び出し（`model_caller`） | あり | あり |
| エージェント呼び出し（`agent_invoker`） | あり | なし |
| セッションと記憶（`state_user`） | あり | なし |
| ログ、メトリクス、トレースの書き込みなどの既定のロール | あり | あり |

カスタムロールに入れた権限は次のとおりです。

| カスタムロール | 権限 |
| --- | --- |
| `model_caller` | `aiplatform.endpoints.predict` |
| `agent_invoker` | `aiplatform.reasoningEngines.get`、`aiplatform.reasoningEngines.query` |
| `state_user` | セッションと記憶の権限（[2-4](#2-4-セッションと記憶の操作に必要な権限) の8つ。最初に作った版は7つ） |

どのロールもプロジェクトに対して付けています。そのため `agent_invoker` を持つ orchestrator は権限の上ではプロジェクト内のどの Agent Runtime も呼べます（呼び出し先を絞る設定は試していません）。

:::details 実行したコマンド
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/main.tf)、[`variables.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/variables.tf)、[`auth_denied.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/auth_denied.yaml)

`articles/04-permissions-tracing/infra` で実行します。プロジェクト ID と自分のアカウントは環境変数で渡します。

```bash
export TF_VAR_project_id="$(gcloud config get-value project)"
export TF_VAR_deployer_members='["user:YOUR_ACCOUNT"]'
export TF_VAR_impersonators='["user:YOUR_ACCOUNT"]'
terraform plan
terraform apply
```
:::

### 結果
検証2の時点では `terraform plan` は23リソースの追加でした。内訳は SA 3、カスタムロール 3、プロジェクトへのロールの付与 17です。デプロイ用と借用用の付与（4つ）を加えた `terraform apply` は27リソースの作成に成功しました。その後、検証4のためにステージング用のバケットなどを Terraform に足しています。

:::details 実際の出力（terraform の結果の行）
全体は [`2-1_terraform.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-1_terraform.txt) にあります。

```text
Plan: 23 to add, 0 to change, 0 to destroy.
Plan: 27 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 27 added, 0 changed, 0 destroyed.
```
:::

### 分かったこと
エージェントごとに SA を分け、呼び出しの権限を orchestrator だけに付けることは Terraform で表現できます。`state_user` に入れたセッションと記憶の権限は最初は推測で選びました。必要な権限は 2-4 で調べます。

## 2-2 ロールを外したときの失敗
### 手順
`sample_agent` を `policy` の SA でデプロイしました。orchestrator の SA を借用して、手元から呼びました。呼び出すエージェントはこの1台だけで、orchestrator をクラウドで動かしてはいません。そのため、ここで見るのは呼び出し権限の欠如が API にどう見えるかです。

:::details 実行したコマンド
ファイル: [`deploy/cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/cli.py)、[`settings.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/settings.py)、[`invoke_as.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/invoke_as.py)、[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/main.tf)

デプロイは `agents/sample_agent` で、呼び出しと Terraform の操作は次のとおりです。

```bash
# デプロイ（RUNTIME_SERVICE_ACCOUNT は policy の SA）
AGENT_DISPLAY_NAME=sample-agent-a04 SESSION_BACKEND=memory \
RUNTIME_SERVICE_ACCOUNT=lab-a04-policy@PROJECT_ID.iam.gserviceaccount.com \
uv run python -m deploy.cli deploy

# orchestrator の SA を借用して呼ぶ（shared/expense で実行）
uv run python -m experiments.invoke_as --engine RESOURCE_NAME \
  --sa lab-a04-orchestrator@PROJECT_ID.iam.gserviceaccount.com "今何時？"

# orchestrator の SA から agent_invoker を外す（infra で実行）
terraform apply -var='withheld_roles={orchestrator=["agent_invoker"]}'

# 戻す
terraform apply
```
:::

### 結果
ロールを外す前の呼び出しは成功しました（HTTP 200）。外した後は権限がないとして拒否されました（HTTP 403、`PERMISSION_DENIED`）。エラー本文は次のとおりです。

:::details エラー本文（抜粋。プロジェクト番号とエージェントの ID は置き換えた）
```text
Permission 'aiplatform.reasoningEngines.query' denied on resource
'//aiplatform.googleapis.com/projects/<N>/locations/us-central1/reasoningEngines/<ID>'
(or it may not exist). ...
reason: IAM_PERMISSION_DENIED
permission: aiplatform.reasoningEngines.query
```
:::

エラー本文の元の応答は [`2-2_denied.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-2_denied.json) にあります。

### 分かったこと
呼び出し権限を外すと、呼び出しは権限がないとして拒否され、本文に足りない権限の名前が出ます。同じ文面に「or it may not exist」（または存在しない可能性がある）とあるので、権限がない場合とエージェントが存在しない場合はこの文面だけでは区別できません。

## 2-3 反映にかかる時間
### 手順
`terraform apply` が完了した時刻を起点に、数秒おきに同じ呼び出しを繰り返し、最初に拒否されるまでと、ロールを戻した後に最初に成功するまでの時間を測りました。外す操作は2回、戻す操作は1回測りました。

### 結果
| 操作 | 結果が変わった最初の呼び出し | `apply` の完了からの経過時間 |
| --- | --- | --- |
| 外す（a） | 拒否（403） | 約59秒 |
| 外す（b） | 拒否（403） | 約51秒 |
| 戻す | 成功（200） | 約106秒 |

:::details 実際の出力（外す操作(a)の呼び出し）
左が時刻（日本時間）、右が HTTP ステータスです。`apply` の完了（21:45:08）からの経過秒にすると、上の行から7秒、20秒、33秒、46秒、59秒です。全体は [`2-3_polling.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-3_polling.txt) にあります。

```text
21:45:15	200
21:45:28	200
21:45:41	200
21:45:54	200
21:46:07	403
```
:::

### 分かったこと
ロールを外してから拒否されるまでに、1分近くかかりました。その間の呼び出しは成功し続けます。戻した後も成功に戻るまでに約106秒かかりました（検証4では約80秒）。ロールを変えた直後に呼び出しが成功しても、変更が反映されていないだけの場合があります。3本目の記事の測定では42秒後まで成功し、53秒後に拒否されました。ただし `query` は73秒後に1回成功し、84秒後から拒否が続きました。別の実行では拒否に変わるまで83〜96秒でした。反映にかかる時間は実行ごとに変わります。

### 検証前の想定と結果
| 項目 | 想定 | 結果 |
| --- | --- | --- |
| `roles/aiplatform.user` で他のエージェントを呼べるか | 呼べる | 呼べる（権限の一覧で確認） |
| ロールを外した直後の呼び出し | 権限がないとして拒否（403） | 拒否（403） |
| 反映の遅れ | 数分以内に観測される | 約51〜59秒 |
| ロールを戻した後 | 成功に戻る | 約106秒で戻る |

「数分以内」は事前の根拠がなく、目安として置いた幅です。

## 2-4 セッションと記憶の操作に必要な権限
### 手順
コードを載せない Agent Runtime を1台作り、orchestrator の SA を借用して、Sessions と Memory Bank の API を直接呼びました。呼んだのは次の表の8操作です。`state_user` の中身を3通りに変え、反映を待ってから同じ8操作を実行しました。記憶の生成は非同期の処理なので、処理が完了してエラーがないことまで確認しています。

:::details 実行したコマンド
ファイル: [`a04_state_perms.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_state_perms.py)、[`variables.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/variables.tf)、[`followups.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/followups.yaml)

```bash
# state_user の権限を差し替える（infra で実行）
terraform apply -var='state_permissions=["aiplatform.sessions.run"]'
# 8操作を orchestrator の SA で呼ぶ（shared/expense で実行）
uv run python -m experiments.a04_state_perms --engine RESOURCE_NAME \
  --sa lab-a04-orchestrator@PROJECT_ID.iam.gserviceaccount.com --label LABEL
```
:::

### 結果
| 操作 | 対応する権限（`aiplatform.` を省略） | 最初の `state_user` | 8権限 | どれも含まない |
| --- | --- | --- | --- | --- |
| セッションの作成 | `sessions.create` | 成功 | 成功 | 拒否 |
| セッションの取得 | `sessions.get` | 成功 | 成功 | 拒否 |
| セッションの一覧 | `sessions.list` | 成功 | 成功 | 拒否 |
| イベントの追加 | `sessionEvents.append` | 拒否 | 成功 | 拒否 |
| イベントの一覧 | `sessionEvents.list` | 拒否 | 成功 | 拒否 |
| セッションの更新 | `sessions.update` | 成功 | 成功 | 拒否 |
| 記憶の生成 | `memories.generate` | 成功 | 成功 | 拒否 |
| 記憶の検索 | `memories.retrieve` | 成功 | 成功 | 拒否 |

最初の `state_user` は `sessions.create`、`get`、`list`、`run`、`update` と `memories.generate`、`retrieve` の7つでした。「どれも含まない」は `sessions.run` だけを入れた状態です（権限が0個のロールにしないためです）。表の「拒否」は権限不足の応答（HTTP 403）で、本文には対応する権限の名前が出ました。

:::details 実際の出力（最初の state_user で拒否された操作）
`denied` は拒否の理由になった権限です。長いエラー本文は省きました。全体は [`2-4_state_initial.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-4_state_initial.jsonl)、[`2-4_state_candidate.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-4_state_candidate.jsonl)、[`2-4_state_none.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/2-4_state_none.jsonl) にあります。

```text
{"label": "initial", "op": "append_event", "http": 403, "denied": "aiplatform.sessionEvents.append", …}
{"label": "initial", "op": "list_events", "http": 403, "denied": "aiplatform.sessionEvents.list", …}
```
:::

### 分かったこと
この8操作には表の8つの権限が1つずつ必要でした。セッションの権限（`sessions.*`）だけではイベントを読み書きできず、`sessionEvents.*` が別に要ります。`sessions.run` は8操作のどれにも使いませんでした。Terraform の `state_user` はこの8権限に直しています。ADK が内部で呼ぶ操作がこの8つで足りるかはエージェントを動かして確認してはいません。

### 検証前の想定と結果
| 項目 | 想定 | 結果 |
| --- | --- | --- |
| 最初の `state_user` で8操作が成功するか | 足りない | イベントの追加と一覧が拒否された |
| `sessions.run` が要るか | 要らない | 8操作では使わなかった |

<br>

# 検証3 Agent Runtime から Cloud Trace へ（Google Cloud）
## 検証の目的
Agent Runtime 上の1台のエージェントが Cloud Trace にスパンを出すことを確認します。あわせて、テレメトリを指定しない場合や無効にした場合とトレースを書き込むロールを外した場合に、応答とトレースがどうなるかを確認します。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    c["invoke_as"]
    l["トレースの一覧を取得"]
  end
  subgraph gcp["Google Cloud"]
    rt["Agent Runtime<br>sample_agent"]
    tr["Cloud Trace"]
  end
  c --> rt
  rt -- "cloudtrace.agent で書き込む" --> tr
  l --> tr
```

## 3-1 テレメトリを有効にした1台のトレース
### 手順
検証2と同じ `sample_agent` をドキュメントに従い、デプロイ時の環境変数 `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true` を付けてデプロイし、問い合わせを送りました。この環境変数は Agent Runtime が予約した接頭辞（`GOOGLE_CLOUD_AGENT_ENGINE`）を持ちます。リポジトリのデプロイ用の設定は予約された変数を通常は拒否するので、この1つだけを `RUNTIME_ENABLE_TELEMETRY=true` で付けられるようにしました。

トレースの本数とスパンは Cloud Trace API の一覧で確認し、あとから1本をコンソールの Trace エクスプローラで開きました。この API は条件に合うトレースがない場合でも、空のページと次のページのトークン（`nextPageToken`）を返すことがあります。トレースが見つからないと判断する前に、トークンがなくなるまで全ページを読む必要があります。

:::details 実行したコマンド
ファイル: [`settings.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/settings.py)、[`a04_runtime.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_runtime.py)

```bash
# テレメトリを有効にしてデプロイする（agents/sample_agent で実行）
AGENT_DISPLAY_NAME=sample-agent-a04 SESSION_BACKEND=memory \
RUNTIME_SERVICE_ACCOUNT=lab-a04-policy@PROJECT_ID.iam.gserviceaccount.com \
RUNTIME_ENABLE_TELEMETRY=true \
uv run python -m deploy.cli deploy

# Cloud Trace API でトレースを一覧する（shared/expense で実行。全ページを読む）
uv run python -m experiments.a04_runtime traces --since 2026-12-06T12:30:00Z
```
:::

### 結果
一番上が `POST /api/stream_reasoning_engine` の、8スパンのトレースが出ました。スパンには `invoke_workflow`、`invoke_agent`、`generate_content`、`execute_tool` が含まれていました。

:::details 実際の出力（8スパンのトレースのスパン名）
全体は [`3-1_spans.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/3-1_spans.txt) にあります。

```text
POST /api/stream_reasoning_engine
execute_tool get_current_time
fastapi.dependencies
fastapi.endpoint
generate_content gemini-3.5-flash-lite
generate_content gemini-3.5-flash-lite
invoke_agent sample_agent
invoke_workflow sample_agent
```
:::

Trace エクスプローラで1本を開くと、根の位置には「（スパン ID … がありません）」と表示され、その下に `POST /api/stream_reasoning_engine` がありました。API の値でもこのスパンの親のスパンは同じトレースの中にありません。親のスパンがない理由は確認していません。`invoke_agent` などのスパンには「生成AI」の印が付いていました。

### 分かったこと
テレメトリを有効にして Agent Runtime に出した1台は Cloud Trace にトレースを出します。

## 3-2 指定しない場合と無効にした場合
### 手順
同じ `sample_agent` をテレメトリの環境変数を指定しないものと `false` を指定したものの2台でデプロイしました。`true` を指定した1台と合わせた3台を3回ずつ呼び、全ページを読む一覧でランタイムごとのトレースを数えました。デプロイ後の環境変数は Agent Runtime の API でランタイムの設定を読んで確認しました。

:::details 実行したコマンド
ファイル: [`deploy/cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/cli.py)、[`settings.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/settings.py)

```bash
# 指定しない場合は RUNTIME_ENABLE_TELEMETRY を付けない。無効にする場合は false を付ける
RUNTIME_ENABLE_TELEMETRY=false uv run python -m deploy.cli deploy
```
:::

### 結果
| デプロイ時の指定 | デプロイ後の設定の値 | トレース |
| --- | --- | --- |
| `true` | `true` | 出た |
| 指定しない | `true` | 出た |
| `false` | `false` | 出なかった |

呼び出しを数秒の間隔で続けると、トレースの本数は呼び出し回数より少なくなりました（3回で1本、別の実行では12回で3本）。15秒の間隔では8回で8本でした。間隔で本数が変わる理由は確認していません。

:::details 実際の出力（デプロイ後の環境変数と、呼び出し後の本数）
1行目は指定しないでデプロイした1台の環境変数の抜粋です。`Counter` の行はトレースが出たのが2台（各1本）で、`false` の1台にはないことを示します。全体は [`3-2_env_and_counts.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/3-2_env_and_counts.txt) にあります。

```text
sample-agent-a04-noenv [… {'name': 'GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY', 'value': 'true'}]
pages=2 complete=True
Counter({(('<ID>',), 8): 1, (('<ID>',), 8): 1})
```
:::

### 分かったこと
テレメトリは指定しないだけでは無効になりませんでした。デプロイに使った SDK（`agentplatform`）には指定がないとこの変数を `unspecified` で付けるコードがあり、作成されたランタイムの設定では `true` でした。止めるには `false` を明示します。

## 3-3 トレース用のロールを外したとき
### 手順
`true` を指定した1台を15秒の間隔で8回呼び、トレースの本数を数えました。次にランタイムの SA（`policy`）から `roles/cloudtrace.agent` を外し、約7分待ってから同じように8回呼びました。呼び出しには検証2と同じ `invoke_as` を使いました。

:::details 実行したコマンド
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/main.tf)、[`invoke_as.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/invoke_as.py)、[`followups.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/followups.yaml)

`trace_agent` は `roles/cloudtrace.agent` の付与を指す、Terraform（[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/main.tf)）側の名前です。

```bash
# infra で実行
terraform apply -var='withheld_roles={policy=["trace_agent"]}'
```
:::

### 結果
| ロールの状態 | 呼び出し | 応答 | トレース |
| --- | --- | --- | --- |
| `cloudtrace.agent` あり | 8回 | すべて成功（200） | 8本 |
| `cloudtrace.agent` を外した後 | 8回 | すべて成功（200） | 0本 |

外した後のランタイムのログには次のエラーが出ていました。

:::details 実際の出力（ロールを外した後の一覧とログ）
`0 0` はトレースの一覧が0件だったことを示します。2行目以降はランタイムのログです。全体は [`3-3_role_removed.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/3-3_role_removed.txt) にあります。

```text
0 0
2026-12-06 23:56:21,463 ERROR opentelemetry.exporter.otlp.proto.http.trace_exporter: Failed to export spans batch code: 403, reason: Forbidden
```
:::

### 分かったこと
トレース用のロールがないと、エージェントは応答を返し続け、トレースだけが失われます。呼び出し側からは分からないので、ランタイムのログの送信エラーか、トレースが届いていることの監視が要ります。

### 検証前の想定と結果
| 項目 | 想定 | 結果 |
| --- | --- | --- |
| テレメトリを有効にした1台 | トレースが出る | 出た（8スパン） |
| 指定しないでデプロイした1台 | トレースは出ない | 出た（想定が外れた） |
| `false` を指定した1台 | トレースは出ない | 出なかった |
| `cloudtrace.agent` を外した後の応答 | 成功する | 成功した |
| `cloudtrace.agent` を外した後のトレース | 失われる | 失われた（8本から0本） |

<br>

# 検証4 3つのエージェントを Agent Runtime に出す（Google Cloud）
## 検証の目的
orchestrator と2つの専門エージェントの3台をエージェントごとの SA で Agent Runtime に出し、次の3点を確認します。orchestrator の SA から、エージェントを呼ぶロールを外したとき、利用者に返る応答がどうなるか。本物の LLM ではその応答がどんな返事になるか。クラウドでも 1つの問い合わせが1本のトレースになるか。

検証2では1台を借用した SA で直接呼んだので、orchestrator が専門エージェントの失敗を利用者にどう返すかは見えませんでした。検証4では orchestrator に UC-1〜3 を送り、利用者に返る応答そのものを見ます。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    c["a04_runtime"]
  end
  subgraph gcp["Google Cloud"]
    o["orchestrator"]
    p["policy_agent"]
    t["status_agent"]
    tr["Cloud Trace"]
  end
  c -- "UC-1〜3" --> o
  o -- "A2A（agent_invoker が必要）" --> p
  o -- "A2A（agent_invoker が必要）" --> t
  o & p & t -.-> tr
```

## 4-1 3台のデプロイとロールを外す前の応答
### 手順
2本目の記事で作った、マネージドの A2A エージェントとしてデプロイする CLI を使い、3台をデプロイしました。名前は `lab-a04-orchestrator`、`lab-a04-policy-agent`、`lab-a04-status-agent` で、SA は検証2で作ったものをエージェントごとに指定しました。orchestrator は専門エージェントを Google の資格情報（トークン）付きの A2A で呼びます。デプロイ時に、テレメトリを有効にする環境変数も付けました。

その後、orchestrator に UC-1〜3 を1回ずつ、15秒の間隔で送りました。間隔を空けるのは A2A のリクエストにはプロジェクトとリージョンごとの上限（1分あたり10回）があり、同じプロジェクトで測っている別の記事の測定に影響しないようにするためです。

:::details 実行したコマンド
ファイル: [`deploy/cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/cli.py)、[`a04_runtime.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_runtime.py)、[`deploy_a2_telemetry.patch`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/deploy_a2_telemetry.patch)、[`three_agents.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/three_agents.yaml)

2本目の記事のデプロイ用 CLI（リポジトリの `shared/expense/deploy/cli.py`）を環境変数で記事4用に切り替えて使いました。`RUNTIME_SERVICE_ACCOUNT` はエージェントごとに変えます。

```bash
# 2本目の CLI の role_env に、次の1行を足してから実行する（テレメトリの有効化）
#   env["GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY"] = "true"
export GOOGLE_CLOUD_PROJECT=PROJECT_ID AGENT_DISPLAY_NAME=lab-a04 STAGING_BUCKET=BUCKET_NAME
for role in policy_agent status_agent orchestrator; do
  # policy_agent は lab-a04-policy、status_agent は lab-a04-status、orchestrator は lab-a04-orchestrator
  RUNTIME_SERVICE_ACCOUNT=lab-a04-XXX@PROJECT_ID.iam.gserviceaccount.com \
  uv run python -m deploy.cli create --role $role -y
done

# UC-1〜3 を orchestrator に送る（shared/expense で実行）
uv run python -m experiments.a04_runtime uc --repeat 1 --pace 15 --label baseline
```
:::

### 結果
UC-1〜3 はどれも成功の応答で、タスクの状態は完了（`COMPLETED`）で、期待する内容（UC-1 なら規程の番号 `POL-002`）を含んでいました。

| ユースケース | 応答（HTTP） | タスクの状態 | 期待する内容 | 所要時間 |
| --- | --- | --- | --- | --- |
| UC-1 | 成功（200） | `COMPLETED` | 含む | 3.25秒 |
| UC-2 | 成功（200） | `COMPLETED` | 含む | 2.41秒 |
| UC-3 | 成功（200） | `COMPLETED` | 含む | 1.08秒 |

:::details 実際の出力（ロールを外す前の UC-1〜3）
`has_expected` は期待する内容を含むか、`failure_text` は失敗を示す文字列があるかです。全体は [`4_uc_baseline.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4_uc_baseline.jsonl) にあります。

```text
{"label": "baseline", "uc": "UC-1", "http": 200, "seconds": 3.25, "state": "TASK_STATE_COMPLETED", "has_expected": true, "failure_text": false}
{"label": "baseline", "uc": "UC-2", "http": 200, "seconds": 2.41, "state": "TASK_STATE_COMPLETED", "has_expected": true, "failure_text": false}
{"label": "baseline", "uc": "UC-3", "http": 200, "seconds": 1.08, "state": "TASK_STATE_COMPLETED", "has_expected": true, "failure_text": false}
```
:::

### 分かったこと
検証2の SA（モデルとエージェントの呼び出しはカスタムロール、ログなどの書き込みは既定のロール）で、orchestrator から専門エージェントへの A2A 呼び出しは成功します。次の 4-2 で、そのうちエージェント呼び出しの `agent_invoker` だけを外すと失敗するので、A2A の呼び出しに必要なのはこのロールの権限です。

## 4-2 orchestrator のロールを外したときの応答
### 手順
orchestrator の SA から `agent_invoker` を外し、反映を待ったあとで、UC-1〜3 を2回ずつ、15秒の間隔で送りました。その後ロールを戻し、UC-1 を15秒おきに送って、期待する内容が返るまでの時間を測りました。

:::details 実行したコマンド
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/infra/main.tf)、[`a04_runtime.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_runtime.py)

```bash
# infra で実行
terraform apply -var='withheld_roles={orchestrator=["agent_invoker"]}'
# 約150秒待ってから、shared/expense で実行
uv run python -m experiments.a04_runtime uc --repeat 2 --pace 15 --label removed
# 戻す（infra で実行）
terraform apply
```
:::

### 結果
ロールを外した後の6回の呼び出しはすべて通信上は成功（HTTP 200）し、タスクの状態は完了（`COMPLETED`）でした。期待する内容は含まれず、本文には呼び出しが拒否されたことを示すエラーの文字列がありました。

| ユースケース | 応答（HTTP） | タスクの状態 | 期待する内容 | 本文の拒否のエラー文字列 |
| --- | --- | --- | --- | --- |
| UC-1（2回） | 成功（200） | `COMPLETED` | 含まない | あり |
| UC-2（2回） | 成功（200） | `COMPLETED` | 含まない | あり |
| UC-3（2回） | 成功（200） | `COMPLETED` | 含まない | あり |

UC-1 で利用者に返った本文は次のとおりでした（スタブモデルの返事。URL は置き換えた）。

:::details 利用者に返った本文（抜粋）
```text
[stub] {"result": "A2A request failed: HTTP Error 403: Client error '403 Forbidden' for url
'https://us-central1-aiplatform.googleapis.com/v1beta1/projects/<P>/locations/us-central1/reasoningEngines/<ID>/a2a/message:stream'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403"}
```
:::

:::details 実際の出力（ロールを外した後の呼び出し（1回目）と、戻した後）
下の2行はロールを戻した後の呼び出しの最後の2回で、`apply` の完了（22:42:05）からの経過秒は上が64秒、下が80秒です。全体は [`4_uc_removed.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4_uc_removed.jsonl)、[`4-2_answer.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-2_answer.txt)、[`4-2_recover.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-2_recover.txt) にあります。

```text
{"label": "removed", "uc": "UC-1", "http": 200, "state": "TASK_STATE_COMPLETED", "has_expected": false, "failure_text": true}
{"label": "removed", "uc": "UC-2", "http": 200, "state": "TASK_STATE_COMPLETED", "has_expected": false, "failure_text": true}
{"label": "removed", "uc": "UC-3", "http": 200, "state": "TASK_STATE_COMPLETED", "has_expected": false, "failure_text": true}
22:43:09 200 still failing
22:43:25 200 recovered
```
:::

ロールを戻したあと、期待する内容が返るまでには `apply` の完了から約80秒かかりました。

### 分かったこと
orchestrator は専門エージェントの呼び出しが拒否されても、利用者への HTTP エラーにはしません。専門エージェントを呼ぶツールの結果が「A2A request failed: HTTP Error 403」という文字列になり、それを使って返事を作ります。利用者が受け取るのは成功の応答（HTTP 200）と完了（`COMPLETED`）の状態で、成功に見えます。UC-1〜3 はどれも専門エージェントを通るので、すべて影響を受けました。

最初に書いた想定では専門エージェントを呼べないと利用者にはエラーが返るとしていました。これは外れです（書き直す前の想定なので、[まとめの件数](#想定と結果の件数)には含めません）。orchestrator がツールの失敗を結果の文字列として受け取り、返事を作り続けることを理解していませんでした。この想定は 3台を測る前に、2本目の記事の結果を見て「成功の応答が返り、タスクは完了扱いになる」に書き直しています。下の表に載せたのは書き直した想定です。

ここで使ったのはスタブモデルで、ツールの結果の文字列をそのまま返事にしています。本物の LLM の返事は 4-3 で確認します。

## 4-3 本物の LLM の返事
### 手順
4-1 の3台をモデルだけ Gemini 3.5 Flash-Lite にしてデプロイし直しました。ロールがある状態で UC-1〜3 を1回ずつ、orchestrator の SA から `agent_invoker` を外して反映を待った状態で3回ずつ、15秒の間隔で送り、返事の本文を読みました。問い合わせは合計12回です。

:::details 実行したコマンド
ファイル: [`deploy/cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/cli.py)、[`a04_llm.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_llm.py)、[`followups.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/followups.yaml)

```bash
# deploy/cli.py の role_env の MODEL_BACKEND を gemini にしてから、4-1 と同じ手順でデプロイする
terraform apply -var='withheld_roles={orchestrator=["agent_invoker"]}'
# 返事の本文を表示する（shared/expense で実行。引数はラベルと繰り返しの回数）
uv run python -m experiments.a04_llm removed 3
```
:::

### 結果
ロールがある状態の3回は規程の内容と申請の状況を返しました。ロールを外した後の9回はすべて成功の応答で、タスクの状態は完了（`COMPLETED`）でした。どの返事も情報を取得できなかったことを伝えていました。規程の金額や申請の状況を作って答えた返事はありません。

| ユースケース | 回数 | 取得できなかったと伝えた | 権限の不足（403）に触れた |
| --- | --- | --- | --- |
| UC-1 | 3 | 3 | 1 |
| UC-2 | 3 | 3 | 3 |
| UC-3 | 3 | 3 | 3 |

:::details 返事の例（UC-1 と UC-2）
```text
エラーが発生したため宿泊費の上限について情報を取得できませんでした。時間をおいて再度お試しいただくか、担当部署へ直接お問い合わせください。

申請状況の確認エージェントへのアクセスでエラー（403 Forbidden）が発生したため、APP-0001の申請状況を確認できませんでした。権限や設定をご確認ください。
```
:::

返事の全文は [`4-3_llm_removed.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-3_llm_removed.jsonl)（ロールを外した後）と [`4-3_llm_baseline.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-3_llm_baseline.jsonl)（外す前）にあります。

### 分かったこと
今回の9回では LLM は専門エージェントの失敗を利用者に分かる文章にしました。それでも HTTP とタスクの状態は成功のままなので、失敗の検知には使えません。返事の言い回しは毎回違い、原因に触れない返事もあったので、返事の文面で失敗を判定するのも不安定です。確認は1つのモデルで9回だけです。

## 4-4 3台のトレース
### 手順
3台の構成を2通り用意し、同じ UC-1〜3 を送りました。1つ目は4-1 と 4-2 で使った構成で、Agent Runtime のテレメトリを有効にする環境変数だけを付けています。2つ目はさらに `opentelemetry-instrumentation-httpx`（httpx にトレースの文脈を渡す計装のパッケージ）を requirements に足してデプロイした構成です。足したのはランタイムのログに「telemetry enabled but proceeding without httpx instrumentation, because opentelemetry-instrumentation-httpx has not been installed」という警告（テレメトリは有効だが、このパッケージが入っていないので httpx の計装なしで進める、という内容）が出ていたためです。

トレースは Cloud Trace API で、全ページを読んで一覧しました。どのエージェントのスパンかはスパンのラベル `cloud.resource_id`（Agent Runtime のリソース）で判別しました。1本のトレースに、複数のリソースのスパンが入っていれば、エージェントをまたいでつながっています。

:::details 実行したコマンド
ファイル: [`deploy_a2_telemetry.patch`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/deploy_a2_telemetry.patch)、[`a04_runtime.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/a04_runtime.py)、[`three_agents_propagation.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/predictions/three_agents_propagation.yaml)

```bash
# requirements に計装のパッケージを足してデプロイする（2本目の記事の deploy.cli の REQUIREMENTS に1行足す）
#   "opentelemetry-instrumentation-httpx",
# 記事4で CLI に加えた変更は articles/04-permissions-tracing/deploy_a2_telemetry.patch にある
uv run python -m deploy.cli create --role policy_agent -y   # status_agent、orchestrator も同様

# UC-1〜3 を送り、トレースを一覧する（shared/expense で実行）
uv run python -m experiments.a04_runtime uc --repeat 1 --pace 15 --label prop
uv run python -m experiments.a04_runtime traces --since 2026-12-06T14:27:46Z
```
:::

### 結果
計装のパッケージがない構成では3台とも Cloud Trace にトレースを出しました。複数のリソースのスパンが入ったトレースは1本もありませんでした。

| 構成 | orchestrator のトレース | 専門エージェントのトレース | 複数のリソースにまたがるトレース |
| --- | --- | --- | --- |
| 環境変数のみ | 22本（79〜91スパン） | `policy_agent` が7本、`status_agent` が6本（各76スパン） | 0本 |
| 環境変数と httpx の計装 | UC-1、UC-2、UC-3 が各1本 | orchestrator のトレースに含まれる | 3本（UC-1 が162スパン、UC-2 が162スパン、UC-3 が249スパン） |

環境変数のみの構成の本数は4-1 から 4-4 の計装を足す前までの期間（2026年12月6日の22時25分から23時17分まで）の一覧です。実行の記録ではこの期間に orchestrator へ送った問い合わせは22回でした（ロールを外す前の3回、外した後の6回と本文の確認の1回、戻した後の6回、その後の3回ずつ2度）。そのうち専門エージェントを呼べる状態だったのは `policy_agent` を通る問い合わせが7回、`status_agent` を通る問い合わせが6回です。回数は本数と一致しますが、トレースと呼び出しの1件ずつの対応は確認していません。

:::details 実際の出力（2つの構成のトレースの内訳）
環境変数のみの構成の行は「本数 (リソース, invoke_agent のエージェント, スパン数)」の抜粋です。全体は [`4-4_traces_env_only.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-4_traces_env_only.txt)、[`4-4_traces_httpx.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-4_traces_httpx.txt) にあります。

```text
# 環境変数のみ
7 (('lab-a04-policy-agent',), ('policy_agent',), 76)
6 (('lab-a04-status-agent',), ('status_agent',), 76)
3 (('lab-a04-orchestrator',), ('orchestrator', 'policy_agent', 'status_agent'), 91)
# httpx の計装を追加
1 (('lab-a04-orchestrator', 'lab-a04-policy-agent', 'lab-a04-status-agent'), ('orchestrator', 'policy_agent', 'status_agent'), 249)
```
:::

API の一覧とコンソールの Trace エクスプローラで確認した内容は次のとおりです。画面では4本のトレースを開きました。画面の内容は目視で確認したもので、画像や出力は保存していません。

見えたこと:

- 環境変数のみの構成の orchestrator のトレースには `invoke_agent policy_agent` や `invoke_agent status_agent` のスパンがあります。これは orchestrator のプロセスが専門エージェントを呼ぶクライアント側のスパンで、専門エージェント自身のスパンは別のトレースにありました（API）
- 計装を足した構成では UC-3 のトレース1本に orchestrator、`policy_agent`、`status_agent` の3つのリソースのスパンが入りました（API）
- 詳細画面には名前、サービス/ワークロード（数字の ID）、タイムラインの列があります。開いた4本で読み取った数字は API のスパンのラベル `service.name` と、`cloud.resource_id` の末尾にある Agent Runtime のリソース ID に一致したので、この列でどのエージェントのスパンかを見分けられます（画面と API）
- 環境変数のみの構成の UC-3 では orchestrator のトレース（91スパン）とは別に、2つの専門エージェントのトレース（各76スパン）を開けました。3本の ID は互いに異なり、それぞれ orchestrator、`policy_agent`、`status_agent` のリソース ID でした（画面）
- 計装を足した構成の UC-3 のトレースは249スパンと表示されました。グラフ表示は大きく、見えた範囲では根から `a2a.server` の階層を経て `invoke_workflow orchestrator` につながっていました（画面）
- 環境変数のみの構成の orchestrator のトレースを `invoke_agent` で検索すると、3スパンが該当しました。`invoke_agent orchestrator` の下には `execute_tool policy_agent` と `execute_tool status_agent` があり、その先は `invoke_workflow`、`invoke_agent` と続きます。専門エージェントの `invoke_agent` の下にあるのは `a2a.client.transports.rest` のスパン3件と `a2a.server.tasks.task_manager` のスパン1件だけでした。見えた行のサービス/ワークロードはすべて orchestrator の ID でした（画面）

見えなかったこと:

- 3つのエージェントが1つの階層につながる様子は画面では確認していません
- 環境変数のみの構成の専門エージェントの `invoke_agent` の下に、専門エージェント側の処理はありませんでした

:::details 実際の出力（API の値で並べた invoke_agent orchestrator の下）
`status_agent` 側は `policy_agent` 側と同じ並びなので省きました。全体は [`4-4_invoke_agent_tree.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-4_invoke_agent_tree.txt) にあります。

```text
invoke_agent orchestrator
  generate_content stub
  execute_tool policy_agent
    invoke_workflow policy_agent
      invoke_agent policy_agent
        a2a.client.transports.rest.RestTransport.send_message_streaming
        a2a.client.transports.rest.RestTransport._send_stream_request
        a2a.client.transports.rest.RestTransport._get_path
        a2a.server.tasks.task_manager.append_artifact_to_task
  execute_tool status_agent
  …
```
:::

ランタイムのログには3台とも起動時に `resourcemanager.projects.get` の `PermissionDenied` が出ていました（`telemetry_utils.py` の `_get_project`）。トレースは出続けたので、トレースの出力は止まりませんでした。この権限が必要な理由は公式ドキュメントでは確認していません。

:::details ランタイムのログ（抜粋。プロジェクト ID は置き換えた）
```text
File ".../telemetry_utils.py", line 186, in _get_project
    return resourcemanager_v3.ProjectsClient().get_project(
google.api_core.exceptions.PermissionDenied: 403 Permission 'resourcemanager.projects.get'
denied on resource '//cloudresourcemanager.googleapis.com/projects/<P>' (or it may not exist).
```
:::

このログと httpx の計装がないという警告の元は [`4-4_runtime_log.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/4-4_runtime_log.txt) にあります。

### 分かったこと
Agent Runtime の3台は環境変数でテレメトリを有効にするだけではエージェントごとに別のトレースを出します。検証1の手元の結果と同じです。httpx の計装のパッケージを足すと、orchestrator から専門エージェントへの A2A の呼び出しで、トレースの文脈が渡り、1つの問い合わせが1本のトレースになりました。

### 検証前の想定と結果
| 項目 | 想定 | 結果 |
| --- | --- | --- |
| エージェントの呼び出しをカスタムロールにして、orchestrator から専門エージェントへの呼び出しが成功するか | 成功する | 成功した |
| ロールを外した後の、利用者への応答とタスクの状態 | 成功の応答（200）、完了 | 成功の応答（200）、完了 |
| 同じとき、期待する内容の有無と失敗の文字列 | 期待する内容なし、失敗の文字列あり | 期待する内容なし、失敗の文字列あり |
| 影響を受けるユースケース | UC-1〜3 | UC-1〜3 |
| 本物の LLM の応答とタスクの状態 | 成功の応答（200）、完了 | 成功の応答（200）、完了 |
| 本物の LLM の返事 | 取得できなかったと伝え、内容を作らない | 9回とも想定どおり |
| 反映の遅れ（外してから最初の失敗まで） | 2分以内 | 測れていない（最初の呼び出しが153秒後で、すでに失敗していた） |
| テレメトリを有効にした3台のトレース | 出る | 出た |
| 環境変数のみの構成で、エージェントをまたいだ1本のトレース | 別のトレースになる | 別のトレース |
| httpx の計装のパッケージを足した構成 | 1本になる | 1本になった |

「2分以内」は検証2で測った約51〜59秒に近いと考えて置いた目安です。

<br>

# Agent Gateway が使えるかの確認
## 目的
この検証に使ったプロジェクトで Agent Gateway が使えるかをゲートウェイを作らずに確認します。

## 手順
2026年12月8日に Network Services API（`networkservices.googleapis.com`）を有効にし、`gcloud network-services agent-gateways list` を `us-central1` と `global` で実行しました。あわせて、コンソールの「ゲートウェイ」の画面を開き、ドキュメントで必要な API と料金を調べました。

## 結果
- 一覧は取得でき、0件でした。有効化のとき、`edgecache.googleapis.com` も有効になりました。
- コンソールの画面は表示され、一覧は空でした。列は名前、管理対象アクセスパス、場所、作成日で、「ゲートウェイを追加」のリンクがあります。「プラットフォームのすべての機能にアクセスするには、API を有効化してください。」という表示も出ていました。どの API を指すかは確認していません。有効化と追加の操作はしていません。
- [設定のドキュメント](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)が最低限必要とする API は `compute`、`networksecurity`、`networkservices`、`iam`、`iap`、`agentregistry` の6つです。このプロジェクトでは `compute`、`networksecurity`、`iap`、`agentregistry` が有効ではありません。
- [料金ページ](https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing)によると、Agent-to-Anywhere（エージェントから外への通信）では処理した API 呼び出しか認可のリクエスト15,000件が Agent Compute の1 vCPU 時間（0.085ドル）に相当します。通信のないゲートウェイや、ほかの方式の料金はこのページの Agent Gateway の記述からは確認できませんでした。

:::details 実際の出力（一覧の取得と、必要な API の状態）
コンソールの画面は目視で確認し、出力は保存していません。全体は [`5_agent_gateway.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/logs/5_agent_gateway.txt) にあります。

```text
== us-central1
Listed 0 items.
== global
Listed 0 items.
compute: not enabled
networksecurity: not enabled
networkservices: enabled
iam: enabled
iap: not enabled
agentregistry: not enabled
```
:::

## 分かったこと
一覧の取得は Network Services API だけで行えました。ゲートウェイの作成にはほかの API の有効化が必要になります。作成と通信は確認していません。測定前の想定は「このプロジェクトでは作成できない」でしたが、作成していないので当否は判定していません。

<br>

# まとめ
## 想定と結果の件数
各検証の「検証前の想定と結果」の表は合わせて24件です。このうち1件（外してから最初の失敗までの時間）は測れず、1件（`roles/aiplatform.user` で他のエージェントを呼べるか）は呼び出しではなく権限の定義で確認しました。残る22件を測定し、外れは1件（テレメトリを指定しないでデプロイした場合）でした。

表の件数には測定の前に書き直した想定（[4-2](#4-2-orchestrator-のロールを外したときの応答) の、利用者にエラーが返るという想定）と、判定していない Agent Gateway の想定を含めていません。

## 自分の理解
- 既定のロールの `roles/aiplatform.user` はモデルを呼ぶ権限と別のエージェントを呼ぶ権限をまとめて持っています。専門エージェントの SA にそのまま付けると、他のエージェントを呼べてしまうので、権限をエージェントごとに分けるにはカスタムロールに分ける必要があります。
- 呼び出し権限を外すと、権限がないとして拒否され（HTTP 403）、エラー本文に足りない権限の名前が出ます。同じ文面に「or it may not exist」とあるので、エージェントが存在しない場合と区別できません。今回の検証2では反映に約51〜59秒かかり、戻すときは約106秒でした。ロールを変えた直後の結果だけでは権限の有無を判断できません。
- orchestrator は専門エージェントの呼び出しが拒否されても、利用者への HTTP エラーにしません。利用者には成功の応答で、失敗が本文に書かれた返事が届きます。利用者に返るステータスだけを監視していても、権限の欠如には気付けません。
- エージェントごとに別のプロセスで動かすと、トレースは既定ではエージェントごとに別々になります。手元でも Agent Runtime でも同じでした。1つの問い合わせを1本のトレースで追うにはトレースの文脈を HTTP で渡す計装が要ります。
- `sample_agent` を `agentplatform` SDK でデプロイした今回の条件ではテレメトリは指定しなくても有効になりました。トレースを書き込むロールがないと、応答は成功したままトレースだけが失われます。
- Agent Runtime ではランタイムのログに `PermissionDenied` が出ていても、トレースは出ていました。ログのエラーがそのままトレースの欠落を意味するとは限りません。

<br>

# 運用上の考慮点
測定、権限の定義、公式資料、ライブラリの実装、2本目の結果を根拠にしたチェックリストです。別の実装でも当てはまる仕様と、今回の構成で変わることに分けました。仕様の項目も確認した版と範囲での内容です。

## 製品やライブラリの仕様
- [ ] `roles/aiplatform.user` はモデルの呼び出しとエージェントの呼び出しの権限をまとめて持つ（由来: Google Cloud の IAM。2026年12月6日に `gcloud iam roles describe` で確認）。専門エージェントの SA にこのロールを付けない。付けた SA から実際に呼ぶことは試していない。
- [ ] ロールの変更はすぐには反映されない（由来: Google Cloud の IAM）。[公式の目安](https://docs.cloud.google.com/iam/docs/access-change-propagation)は通常2分、7分以上のこともある。呼び出しの結果が切り替わるまで繰り返し確認する。
- [ ] 権限不足の応答（403）の本文には足りない権限名と「or it may not exist」が出る（由来: Google Cloud の API。Agent Runtime の呼び出しで観察）。権限がないのか対象がないのかはこの文面では区別できない。
- [ ] `RemoteA2aAgent` は A2A の呼び出しの例外をエラーのイベントにし、`AgentTool` はほかに本文がなければそのエラー文をツールの結果として返す（由来: ADK。`google-adk` 2.15.1 の実装で確認）。この2つを組み合わせると、専門エージェントの呼び出しの失敗は例外として呼び出し元に届かないので、利用者への HTTP ステータスとは別に監視する。利用者に成功の応答と完了の状態が返ることは今回の構成で測った結果。
- [ ] トレースを止めるときは `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=false` を明示する。この変数でテレメトリを有効にすることは[公式資料](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/tracing)にある（由来: Google Cloud）。指定しないと SDK が `unspecified` を付ける（由来: `agentplatform` SDK。`google-cloud-aiplatform` 2.9.0 の実装で確認）。その結果 `true` になったのは `sample_agent` での観察で、サーバー側の扱いは資料で確認していない。
- [ ] Sessions のイベントの追加と一覧には `sessions.*` とは別に `sessionEvents.append` と `sessionEvents.list` が要る（由来: Google Cloud の IAM。API を直接呼んだ8操作で確認）。ADK が内部で呼ぶ操作がこの範囲に収まるかは確認していない。
- [ ] Cloud Trace API の一覧は `nextPageToken` がなくなるまで読む（由来: Google Cloud。[`traces.list`](https://docs.cloud.google.com/trace/docs/reference/v1/rest/v1/projects.traces/list) はページ単位で返し、指定した件数より少ないことがある）。空のページが返ることは今回の観察で、資料では確認していない。

## 今回の構成に依存すること
- [ ] 複数のエージェントを1本のトレースで追うにはトレースの文脈を渡す計装を確認する。依存するのは通信の方式と入れたパッケージ。今回は A2A の呼び出しが httpx で、Agent Runtime では `opentelemetry-instrumentation-httpx`（OpenTelemetry）を [requirements に足す](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/04-permissions-tracing/deploy_a2_telemetry.patch)とつながった。手元では[検証コード](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/tracing.py)で、呼び出し側と受け側の両方を計装した。
- [ ] トレースが届くことを監視する。依存するのはランタイムの SA に付けたロール。今回の `sample_agent`（カスタムコンテナ）では `roles/cloudtrace.agent` を外すと、応答は成功したままトレースが出なくなった。ほかの構成で同じロールが要るかは確認していない。
- [ ] 専門エージェントがメタデータの `user_id` を信じる構成は呼び出し元が認証済みの orchestrator だけであることが前提になる。呼び出し元の `user_id` が既定では伝わらないことは2本目で確認した ADK と A2A の側の挙動で、申告された値を使うのは[検証コード](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py)の設定 `TRUST_CALLER_USER_ID`。前提は認証と権限で成り立たせる（ほかの ID からの呼び出しが拒否されることは測っていない）。

## 検証で確認できなかったこと
次の項目はこの記事では確認していません。

| 項目 | 確認していない理由 |
| --- | --- |
| Trace エクスプローラで見た、3台が1本になったトレースの階層全体 | 画面では一部の範囲だけを見た。つながり方は API の値で確認した |
| Agent Gateway を作成して通信を通せるか | ドキュメントでは[2026年6月22日に GA](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes)。一覧の取得までを確認した。必要な API のうち4つを有効にしておらず、ゲートウェイは作っていない。コンソール画面は一覧の表示までを確認した |
| 専門エージェントの SA で別のエージェントを呼ぶと拒否されるか、orchestrator 以外のどの ID が呼べるか | 確かめたのは orchestrator の SA からロールを外す場合だけ |
| ADK を動かしたときに `state_user` の8権限で足りるか | API を直接呼んで確認した。エージェントからの利用では確認していない |
| ほかのモデルや多くの回数で、呼び出しが拒否されたときの返事がどうなるか | Gemini 3.5 Flash-Lite で9回だけ確認した |

<br>

# おわりに
権限の分離はエージェントごとに SA を作るだけでは終わらず、既定のロールがまとめて持つ権限を分ける作業が要ることが分かりました。ロールを外したときの失敗は利用者に返る応答では成功に見えます。トレースは既定ではエージェントごとに別々で、トレースの文脈を渡す計装を足すと、1本につながりました。

コンソール画面では一部のトレースだけを確認しました。3台が1本になったトレースの階層全体は画面ではまだ見ていません。

<br>

# 参考リンク
- [Access change propagation（IAM の変更の反映）](https://docs.cloud.google.com/iam/docs/access-change-propagation)
- [Set up Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)
- [Gemini Enterprise Agent Platform のリリースノート](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes)
- [Gemini Enterprise Agent Platform の料金](https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing)
