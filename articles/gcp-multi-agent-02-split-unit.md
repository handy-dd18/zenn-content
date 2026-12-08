---
title: "ADKの専門エージェントの呼び出し方式について実行して確認する"
emoji: "🔀"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "a2a", "multiagent", "ai"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の5日目の記事です。

# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK でマルチエージェントを作って学ぶ中で、専門エージェントを同じプロセスで呼ぶ場合と別のプロセスにして A2A で呼ぶ場合とで何が変わるのかを実際に検証して確認しました。

## 検証の背景と目的
マルチエージェントでは利用者の質問を受ける orchestrator が、規程の専門エージェントや申請状況の専門エージェントを呼んで答えを組み立てます。専門エージェントの置き場所は orchestrator と同じプロセスにするか、別のプロセスにして A2A（エージェント同士が通信するためのプロトコル）で呼ぶかの2通りです。どちらを選ぶかで、専門エージェントが失敗したときの影響範囲や、利用者の `user_id` の渡り方が変わります。そこで、次の4点を確認しました。

- 障害がないときの応答時間はどれだけ違うか
- 専門エージェントが失敗、または遅延したとき、利用者への答えがどうなるか
- 利用者の `user_id` が別プロセスの専門エージェントに伝わるか
- 別プロセスにした専門エージェントを Google Cloud の Agent Runtime にデプロイして A2A で呼べるか。インスタンス数の最小を0にしたとき、最初の呼び出しはどれだけ遅いか

orchestrator、専門エージェント、A2A、Agent Runtime などの用語は[前提知識](#前提知識)で説明しています。

## 検証した範囲と選んだ理由
手元のプロセスで確認できて費用がかからないものから、Agent Runtime での確認へと順に進めました。次の5つの検証に分けています。

| 検証 | 確認すること |
| --- | --- |
| 検証1 | 応答時間と専門エージェントの失敗・遅延の波及 |
| 検証2 | `user_id` が A2A を越えて伝わるか |
| 検証3 | タスクストアを DB にすると別のプロセスや再起動後に何が読めるか。別のプロセスから実行中のタスクの購読を再開できるか |
| 検証4 | Agent Runtime にエージェントをデプロイして A2A で呼べるか |
| 検証5 | インスタンス数の最小0のとき、停止後の最初の呼び出しがどれだけ遅いか |

## 事前の想定と検証の進め方
検証1、3、5と 4-4 は動かす前に結果の想定を書いてコミットしました（検証1はスタブと実モデルのそれぞれに書いています）。想定の1件は1つの操作について、実行前に「こうなるはず」と書いた期待する結果です。各検証の表では1行を1件として、想定と結果を並べています。検証したあとで、想定と結果を突き合わせます。想定が外れた箇所は理解が足りていなかった点です。

検証2と検証4（4-4 を除く）には測定の前の想定がありません。検証4はデプロイが通るかどうか自体が分かっていなかったため、先に動かしました。この2つは想定との突き合わせをせず、結果だけを書いています。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。

## シリーズの構成
本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの2本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| # | 題材 | 確認すること |
| --- | --- | --- |
| 1 | [状態の置き場所](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state) | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2（本記事） | 専門エージェントの分割単位 | 専門エージェントを同じプロセスで呼ぶ場合と別のプロセスにして呼ぶ場合の違い |
| 3 | [障害注入](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-03-fault-injection) | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4 | [権限の分離とトレース](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-04-permissions-tracing) | 権限をエージェントごとに分ける方法と 1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5 | [RAG と元の文書の更新](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-05-rag) | 検索が外れたり古い版を引いたりしたときの応答と元の文書を更新したときの反映 |

<br>

# サマリ
検証して確認した結果と理解したことをまとめます。

:::message
orchestrator、スタブ、縮退、タスクストアなどの用語は、[前提知識](#前提知識)で説明しています。
:::

## 呼び出し方式で何が違うか
| 状況 | サブエージェント方式（同じプロセス） | リモート方式（別プロセス） |
| --- | --- | --- |
| 障害なしの規程の質問の応答時間（中央値） | 0.008秒 | 0.045秒 |
| 申請状況の担当がエラーのときの、規程と申請を組み合わせた質問 | 全体がエラー | 規程の部分だけ答える（縮退） |
| 申請状況の担当が6秒遅れるときの、申請の質問（A2A のタイムアウト3秒） | 10秒待っても応答なし | 3秒でエラー |

## 別プロセスにしたときに起きること
| 状況 | 起きたこと |
| --- | --- |
| `user_id` を信頼する設定をしない | 専門エージェントは別の利用者として動き、申請が0件になる |
| 別のプロセスからの再購読（SQLite と PostgreSQL のタスクストア） | 最初の状態だけが届き、完了は届かない |
| メモリ版のタスクストアで、再起動後や別のプロセスからタスクを読む | 見つからない（PostgreSQL 版では読める） |
| Agent Runtime へのデプロイ | 3つともデプロイでき、A2A で呼べる |
| A2A のリクエストが上限を超える | レート制限で拒否され（HTTP 429）、一部は成功に見える応答になる |
| 3つとも停止した状態での UC-3（アイドル1000秒後） | 約63〜111秒（ウォームは約2秒） |

UC-3 などの質問は[題材のユースケース](#題材のユースケース)で説明しています。

## 理解したこと
- 応答時間の差は小さく、障害のときに差が出ます。別プロセスにすると、専門エージェントの失敗を答えの一部が欠けるだけの縮退にできます。この検証では同じプロセスの呼び出しにタイムアウトを設定しておらず、遅さがそのまま利用者に届きました。
- リモート方式でも A2A のタイムアウトが15秒を超えると、専門エージェントの遅延で切れませんでした。ストリーミングの応答が15秒ごとに接続維持の送信をするためです。手元と Agent Runtime の `status_agent` の両方で確認しました。
- 実モデル（gemini-3.5-flash-lite）でも、エラーと停止のときの分類はスタブと同じでした。
- `user_id` は A2A を越えて自動では伝わりません。伝えるには呼び出し側がメタデータに載せ、受け側が信頼する設定が要ります。
- DB 版のタスクストアはタスクの状態を別のプロセスから読めるようにしますが、実行中のタスクの更新の流れは共有しません。手元の PostgreSQL では応答はメモリ版より約0.023秒長くなりました。
- Agent Runtime で A2A を公開するには、マネージドの `A2aAgent` を使いました。`A2aAgent` は Google Cloud の SDK のクラスで、これに処理を包んでデプロイするとエージェントを A2A で呼べるようになります。サーバーやコンテナを自分で用意しないので、ここではマネージドと呼んでいます。カスタムコンテナで公開できるかは公式ドキュメントに経路が見当たらず、確認していません。
- Agent Runtime の A2A には既定で1分あたり10回のリクエスト上限があります。上限を超えると、呼び出し元に成功に見える応答が返ることがあります。
- インスタンス数の最小0では停止後の最初の呼び出しに20秒以上掛かりました。orchestrator は2つの専門エージェントを並行して呼ぶので、連鎖の時間は orchestrator の起動と遅い方の専門エージェントの起動でほぼ決まります。全体は約63〜111秒と測るたびに大きく違いました。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は LLM を使って問い合わせに答えるエージェントを Python などで書くためのフレームワークです。この記事には次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| セッション | 利用者とエージェントの1つの会話。セッション ID で区別する |
| イベント | セッションに記録される、発話や応答などの1件ずつの記録 |
| タスク | A2A でエージェントに依頼した1件の処理とその状態。依頼を受けた A2A サーバーがタスクストアに保存する |
| タスクストア | タスクを保存する場所。既定ではメモリで、SQLite などの DB に差し替えられる |
| `user_id` | 利用者を区別する ID。利用者ごとに見える申請を変えるために使う |
| A2A | エージェント同士が通信するためのプロトコル |
| エージェントカード | A2A で呼ばれる側が公開する自己紹介の JSON。名前、できること、呼び出し先の URL などが書かれている |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動き、リクエストを受けるとそのエージェントが答える。リクエストを別のエージェントへ中継する役ではない |
| orchestrator | 利用者の質問を受け、専門エージェントを呼んで答えをまとめるエージェント |
| 専門エージェント | 規程の検索（`policy_agent`）や申請状況の取得（`status_agent`）など、1つの仕事を担当するエージェント |
| `AgentTool` | エージェントを別のエージェントのツールにする ADK のクラス |
| `A2aAgentExecutor` | A2A のリクエストを受けて ADK のエージェントを実行する ADK のクラス。設定は `A2aAgentExecutorConfig` で渡す |
| `DefaultRequestHandler` | A2A のリクエストを受け、タスクを作って実行やタスクストアにつなぐ a2a-sdk のクラス |
| `A2aAgent` | A2A で呼ばれる側を作る Google Cloud の SDK のクラス（`vertexai.agent_engines.templates.a2a`）。詳しくは表の下 |
| `RemoteA2aAgent` | A2A で呼ぶ側の ADK のクラス。別の場所のエージェントを手元のエージェントと同じように扱う |
| ADC | Application Default Credentials。実行環境のログイン情報やサービスアカウントをライブラリが自動で見つけて使う Google Cloud の仕組み |
| ベアラートークン | HTTP の `Authorization` ヘッダーに付ける認証用の文字列。この記事では ADC から取得して付ける |
| IAM | Google Cloud で、誰に何の操作を許すかを管理する仕組み |
| スタブ | LLM の代わりに、決まった応答を返す偽のモデル。1-3 の実モデルの比較以外の測定はすべてスタブで行った |
| Agent Runtime | ADK などで作ったエージェントをホスト、デプロイ、スケールするための、Google Cloud のフルマネージドの実行環境。インスタンス数の最小を0にすると、利用がないときはインスタンスが0台になる |
| コールドスタート | インスタンスが0台のところに最初の呼び出しが来て、インスタンスを起動し直すこと。その分だけ最初の応答が遅くなる |

### A2aAgent とは
`A2aAgent` にはエージェントカード、実行する処理を作る関数（`agent_executor_builder`）、タスクストアを作る関数（`task_store_builder`、省略するとメモリ版）を渡します。これを Agent Runtime にデプロイすると、A2A で呼べるようになります。A2A の受け口は SDK が組み立てます。

「マネージド」はクラス名や設定の名前ではなく、この記事の呼び方です。自分でコンテナイメージや HTTP サーバーを用意するカスタムコンテナと違い、サーバーの起動と公開を Google Cloud 側が受け持つという意味で使っています。

`RemoteA2aAgent` とは役割が逆です。`A2aAgent` は呼ばれる側、`RemoteA2aAgent` は呼ぶ側です。この記事の Agent Runtime の構成では3つのエージェントをそれぞれ `A2aAgent` としてデプロイし、orchestrator はその中で `RemoteA2aAgent` を使って2つの専門エージェントを呼びます。

## 題材のユースケース
経費申請の問い合わせを題材にしました。次の3つの質問を使います。

| ID | 質問 | 答えに含まれるべき内容 |
| --- | --- | --- |
| UC-1 | 宿泊費の上限を教えて | 規程（POL-002） |
| UC-2 | APP-0001 の状況は？ | 申請の状況（承認待ち） |
| UC-3 | 交通費の規程と私の申請の状況を教えて | 規程（POL-001）と申請（APP-0001）の両方 |

UC-3 は規程の専門エージェントと申請状況の専門エージェントの両方を呼ぶ質問です。専門エージェントの片方が失敗したときに、答えがどうなるかを見るために入れています。

## 二つの呼び出し方式
どちらの方式でも専門エージェントは `AgentTool` で包んで orchestrator のツールにしました。ADK の `sub_agents` による転送では、1つの回答で2つの専門エージェントを組み合わせられないためです。UC-3 がその質問です。

| 方式 | 専門エージェントの置き場所 |
| --- | --- |
| サブエージェント方式 | orchestrator と同じプロセス |
| リモート方式 | 別プロセス（A2A サーバー）。orchestrator は `RemoteA2aAgent` で呼ぶ |

## 縮退
縮退は一部の機能が使えないときに、全体をエラーにせず、答えられる部分だけ答え、答えられない部分を利用者に明示することです。たとえば UC-3 で申請状況の専門エージェントが失敗したとき、規程の部分だけ答え、申請状況は取得できなかったと伝える状態です。

<br>

# 検証の準備
## 環境
- 検証1〜5: Python 3.13、`google-adk` 2.15.1、`a2a-sdk` 1.4.0
- 検証4、5: `google-cloud-aiplatform` 2.11.0（Agent Runtime へのデプロイ）
- 1-3: `gemini-3.5-flash-lite`（Vertex AI の global エンドポイント）、`sse-starlette` 3.7.1
- 3-2: PostgreSQL 16.13（手元の Docker の `postgres:16-alpine`）、`asyncpg` 0.32.0、`SQLAlchemy` 2.1.9

## 題材
題材は架空の経費精算の問い合わせです。orchestrator と規程の専門エージェント、申請状況の専門エージェントの3つで構成しました。サブエージェント方式では3つを1つのプロセスに置き、リモート方式では3つを別々のプロセス（検証4と5では別々の Agent Runtime）に置きました。障害は申請状況の専門エージェントのモデル呼び出しだけに注入し、どちらの方式にも同じ障害を使いました。

## 全体の構成
検証1〜3は手元の PC の中で動かし、検証4と5は Google Cloud の Agent Runtime に置いたエージェントを手元から呼びます。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    caller["実験スクリプト"]
    subgraph v13["検証1〜3"]
      agents["orchestrator と専門エージェント2つ"]
      store[("タスクストア")]
    end
  end
  subgraph gcp["Google Cloud"]
    runtime["Agent Runtime<br>検証4、5のエージェント"]
    gemini["Gemini<br>1-3 だけ"]
  end
  caller --> agents
  agents --- store
  caller -- "A2A + ADC のトークン" --> runtime
  agents -.-> gemini
```

## 検証の範囲と実行場所
| 検証 | 実行場所 | LLM |
| --- | --- | --- |
| 検証1 | 手元（ローカル）のプロセス | 1-1、1-2 は呼ばない（スタブ）。1-3 は呼ぶ |
| 検証2 | 手元（ローカル）のプロセス | 呼ばない（スタブ） |
| 検証3 | 手元（ローカル）の2つのサーバープロセス | 呼ばない（スタブ） |
| 検証4 | Google Cloud（Agent Runtime） | 呼ばない（スタブ） |
| 検証5 | Google Cloud（Agent Runtime） | 呼ばない（スタブ） |

「実行場所」の列は手元の検証が費用なしで再現できる一方、Google Cloud の検証には資源の作成と費用が要ることを区別するために置きました。「LLM」の列は検証の中で LLM を呼ぶかどうかを表します。LLM を呼ぶと応答時間や答えの内容が実行ごとに揺れ、方式の違いと区別できなくなるので、基本はスタブを使いました。1-3 ではスタブで見た違いが実モデルでも同じかを確認するために呼んでいます。

:::details 作成したクラウドのリソース
- Agent Runtime: リージョンは `us-central1`、インスタンス数は最小0・最大1、1 vCPU、メモリ 2 GiB、同時実行数3です。orchestrator、`policy_agent`、`status_agent` の3つを作り、検証の後に削除しました。4-4 では `status_agent` だけを改めて作り、検証の後に削除しました。
- サービスアカウント `lab-a02-runtime`: プロジェクトに `roles/aiplatform.user` を付けました。IAM は追加だけ（`google_project_iam_member`）にして、既存の設定を置き換える `iam_policy` や `iam_binding` は使っていません。検証の後に削除しました。
- Cloud Storage バケット（デプロイ用の置き場）: 検証の後に削除しました。
:::

## 設定の一覧
この記事に出てくる環境変数と引数の一覧です。「定義元」が「検証コード」のものは検証用リポジトリが独自に定義した設定で、ADK や A2A の標準の設定ではありません。自分のアプリで同じ名前を設定しても何も起きません。

| 名前 | 定義元 | 何を切り替えるか | いつ使うか |
| --- | --- | --- | --- |
| `MODEL_BACKEND` | 検証コード | モデルをスタブ（`stub`、既定）にするか Gemini（`gemini`）にするか | 1-3 だけ Gemini、ほかはスタブ |
| `ORCHESTRATION_MODE` | 検証コード | 専門エージェントを同じプロセスで呼ぶ（`sub_agents`、既定）か A2A で呼ぶ（`remote`）か | 2つの呼び出し方式の切り替え |
| `POLICY_AGENT_URL`、`STATUS_AGENT_URL` | 検証コード | orchestrator が呼ぶ専門エージェントの URL（既定は手元のポート） | リモート方式で別の場所のサーバーを呼ぶとき |
| `A2A_AUTH` | 検証コード | `google` にすると、専門エージェントへのリクエストに ADC のアクセストークンを付ける | Agent Runtime の専門エージェントを呼ぶとき |
| `TRUST_CALLER_USER_ID` | 検証コード | `true` にすると、呼び出し元が申告する `user_id` で実行する | 信頼できる呼び出し元しか届かないサーバーだけ（[2-1](#2-1-user_id-の伝わり方)） |
| `TASK_STORE` | 検証コード | タスクストアをメモリ（`memory`、既定）、SQLite（`sqlite`）、DB（`sql`、接続先は `TASK_DB_URL`）から選ぶ | 検証3の比較 |
| `MODEL_USAGE_FILE` | 検証コード | 実モデルのリクエストとトークン数を書き出すファイル | 費用を記録するとき（1-3） |
| `MODEL_MAX_REQUESTS` | 検証コード | 実モデルへのリクエストの打ち切り回数。`MODEL_USAGE_FILE` と一緒に指定したときに働く | 費用の上限を掛けるとき（1-3） |
| `EXPERIMENT_MAX_CALLS` | 検証コード | 1回の実験で質問する回数の上限（既定30） | 上限を超える回数の実験をするとき |
| `STAGING_BUCKET`、`RUNTIME_SERVICE_ACCOUNT` | 検証コード（`deploy.cli`） | デプロイに使うバケットと、エージェントを動かすサービスアカウント | Agent Runtime へのデプロイ |
| `RUNTIME_FAULT_JSON` | 検証コード（`deploy.cli`） | デプロイするエージェントに注入する障害（遅れなど） | 4-4 |
| `RUNTIME_TRACE_CALLS` | 検証コード（`deploy.cli`） | デプロイするエージェントに呼び出しの時刻をログへ出させる | 5-2 |
| `GOOGLE_CLOUD_PROJECT` | Google Cloud | 使うプロジェクト | Google Cloud を使う検証 |
| `GOOGLE_GENAI_USE_VERTEXAI` | Google Gen AI SDK | `TRUE` で、Gemini を Google Cloud（Vertex AI）経由で呼ぶ | 1-3 |
| `request_converter` | ADK（`A2aAgentExecutorConfig` の引数） | A2A のリクエストを ADK の実行の入力（`user_id` など）へ変換する関数 | `TRUST_CALLER_USER_ID=true` のときに差し替える |
| `a2a_request_meta_provider` | ADK（`RemoteA2aAgent` の引数） | A2A のリクエストのメタデータに載せる値を返す関数 | 呼び出し側が `user_id` を載せる |
| `task_store_builder` | Agent Runtime の SDK（`A2aAgent` の引数） | エージェントが使うタスクストアを作る関数 | デプロイするエージェントのタスクストアの指定 |
| `event_stream` | a2a-sdk（`DefaultRequestHandler` の引数） | 実行中のタスクの更新を複数のプロセスで受け渡す仕組み。渡さないと1つのプロセスの中だけになる | この検証では渡していない（検証3） |

検証コードの設定の定義は [`a2a_support.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py)、[`config.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/config.py)、[`state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/state.py)、[`runner.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/runner.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/cli.py) にあります。

## 費用と後片付け
クラウドの検証で作った資源は検証後にすべて削除し、一覧で残っていないことを確認しました。請求額は確認していません。公式の単価（1 vCPU あたり毎時0.085 USD、1 GiB あたり毎時0.009 USD）で、リクエストを処理した時間の合計（484秒）を3インスタンス分と見積もると、約0.04 USD です。インスタンスが約3.5時間ずっと課金されたと仮定した上限は約1.1 USD です。1-3 の実モデルの費用は記録したトークン数と公式の単価（100万トークンあたり入力0.30 USD、出力2.50 USD）から約0.09 USD です。4-4 は `status_agent` の1台で、作成から削除まで約10分でした。ずっと課金されたと仮定しても約0.02 USD です。5-2 は3つを作成から削除まで1時間前後で、別のデプロイの分と合わせてずっと課金されたと仮定しても約0.5 USD です。

## 結果の記録
各検証の結果は JSON で保存し、本文にはその抜粋を表にして載せています。実行の手順は検証用リポジトリの `articles/02-split-unit/` と `shared/expense/` にあります。特に断りがなければ、コマンドは `shared/expense/` で実行しました。

```bash
cd shared/expense
uv sync
```

依存関係は [`pyproject.toml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/pyproject.toml) にあります。各節の折りたたみに載せた出力の元は [`articles/02-split-unit/logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/README.md) にまとめました。出力の中の `<PROJECT>` と `<ID>` はプロジェクト ID とリソース ID を置き換えたもので、`…` は省略した箇所です。

<br>

# 検証1 同じプロセスと別プロセスの比較
## 検証の目的
サブエージェント方式とリモート方式で、応答時間と専門エージェントの失敗・遅延の波及がどう違うかを確認します。

どちらの方式もすべて手元の PC で動かします。1-3 だけは各エージェントが Google Cloud の Gemini を呼びます。

```mermaid
flowchart LR
  subgraph sa["サブエージェント方式（1つのプロセス）"]
    o1["orchestrator"] --> p1["policy_agent"]
    o1 --> s1["status_agent<br>ここに障害を注入"]
  end
  subgraph rm["リモート方式（3つのプロセス）"]
    o2["orchestrator"] -- "A2A" --> p2["policy_agent"]
    o2 -- "A2A" --> s2["status_agent<br>ここに障害を注入"]
  end
```

## 1-1 応答時間
### 手順
1. 3つの質問（UC-1〜3）を障害なしで両方の方式に繰り返し投げます。
2. 質問ごとの応答時間の中央値を記録します。

:::details 実行したコマンド
ファイル: [`split_compare.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/split_compare.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`split_compare.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/split_compare.yaml)

`experiments` の実行には呼び出し回数の上限（既定30回）があります。検証1は57回呼ぶため、検証コード独自の環境変数 `EXPERIMENT_MAX_CALLS` を上げて実行しました。スタブなので、費用は発生しません。1-2 も同じ実行です。

```bash
EXPERIMENT_MAX_CALLS=200 uv run python -m experiments.split_compare run
uv run python -m experiments.split_compare report
```
`run` が結果を `articles/02-split-unit/results/` に保存し、`report` が想定と結果の表を出力します。
:::

### 結果
| 質問 | サブエージェント方式 | リモート方式 |
| --- | --- | --- |
| UC-1 | 0.008秒 | 0.045秒 |
| UC-2 | 0.008秒 | 0.045秒 |
| UC-3 | 0.011秒 | 0.074秒 |

応答時間には0.05秒を境にする想定を書いていましたが、処理時間の細かい線引きのため判定から外し、測定値だけを載せます。

:::details 実際の出力（応答時間の中央値、秒）
保存した JSON の `latency` を方式ごとに1行にまとめました。全体は [`1-1_1-2_split_compare.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/1-1_1-2_split_compare.json) にあります。

```text
sub_agents latency {"UC-1": 0.007556626995210536, "UC-2": 0.007744056994852144, "UC-3": 0.011074865004047751}
remote latency {"UC-1": 0.04486212899792008, "UC-2": 0.044803653996495996, "UC-3": 0.07380904399906285}
```
:::

### 分かったこと
リモート方式は数倍遅いものの、どちらも0.1秒未満で、人が遅いと感じる長さではありません。

## 1-2 専門エージェントの失敗と遅延
### 手順
1. 申請状況の専門エージェントに次の障害を1つずつ注入します。
2. 各障害のもとで UC-1〜3 を投げ、答えを分類します。

| 障害 | 内容 |
| --- | --- |
| specialist_error | モデル呼び出しがエラーになる |
| specialist_slow | モデル呼び出しが6秒遅れる |
| specialist_down | 専門エージェントのプロセスを止める（リモート方式のみ） |

答えは `success`（期待する内容が揃う）、`degraded`（縮退）、`error`、`hang`（待ち時間の上限10秒を超えて応答なし）に分けました。

### 結果
1-2 の事前の想定は11件です（specialist_error 6件、specialist_slow 4件、specialist_down 1件）。9件が結果と一致し、2件が外れました。

想定の根拠は次のとおりです。約6秒は注入する遅れ、約3秒は A2A のタイムアウトの設定値です。同じプロセスの呼び出しにはタイムアウトがなく、遅れても待って成功すると推測しました。E-3 は同じプロセスでは子の例外で全体が失敗し、A2A ではエラーがツールの結果として返ると推測しています。

| 項目 | 操作 | 想定 | 結果 | 一致 |
| --- | --- | --- | --- | --- |
| E-1 | specialist_error（担当がエラー）、UC-1、サブエージェント方式 | success（成功） | success（成功） | ○ |
| E-1 | specialist_error（担当がエラー）、UC-1、リモート方式 | success（成功） | success（成功） | ○ |
| E-2 | specialist_error（担当がエラー）、UC-2、サブエージェント方式 | error（エラー） | error（エラー） | ○ |
| E-2 | specialist_error（担当がエラー）、UC-2、リモート方式 | error（エラー） | error（エラー） | ○ |
| E-3 | specialist_error（担当がエラー）、UC-3、サブエージェント方式 | error（エラー） | error（エラー） | ○ |
| E-3 | specialist_error（担当がエラー）、UC-3、リモート方式 | degraded（一部だけ回答） | degraded（一部だけ回答） | ○ |
| S-1 | specialist_slow（担当が遅延）、UC-2、サブエージェント方式 | success（成功、約6秒） | hang（応答なし、10.0秒） | × |
| S-1 | specialist_slow（担当が遅延）、UC-2、リモート方式 | error（エラー、約3秒） | error（エラー、3.0秒） | ○ |
| S-2 | specialist_slow（担当が遅延）、UC-3、サブエージェント方式 | success（成功、約6秒） | hang（応答なし、10.0秒） | × |
| S-2 | specialist_slow（担当が遅延）、UC-3、リモート方式 | degraded（一部だけ回答） | degraded（一部だけ回答、3.1秒） | ○ |
| D-1 | specialist_down（担当が停止）、UC-1、リモート方式 | success（成功） | success（成功） | ○ |

:::details 実際の出力（障害ごとの分類）
保存した JSON の各件を方式と障害名を行頭に付けて1行にまとめました。全体は [`1-1_1-2_split_compare.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/1-1_1-2_split_compare.json) にあります。

```text
sub_agents specialist_error {"use_case": "UC-1", "classification": "success", "seconds": 0.00790808299643686}
sub_agents specialist_error {"use_case": "UC-2", "classification": "error", "seconds": 0.024467855000693817}
sub_agents specialist_error {"use_case": "UC-3", "classification": "error", "seconds": 0.025140637000731658}
sub_agents specialist_slow {"use_case": "UC-1", "classification": "success", "seconds": 0.008200657997804228}
sub_agents specialist_slow {"use_case": "UC-2", "classification": "hang", "seconds": 10.00697223199677}
sub_agents specialist_slow {"use_case": "UC-3", "classification": "hang", "seconds": 10.008367878996069}
remote specialist_error {"use_case": "UC-1", "classification": "success", "seconds": 0.04423960499843815}
remote specialist_error {"use_case": "UC-2", "classification": "error", "seconds": 0.05056025899830274}
remote specialist_error {"use_case": "UC-3", "classification": "degraded", "seconds": 0.07500341599370586}
remote specialist_slow {"use_case": "UC-1", "classification": "success", "seconds": 0.04420907200255897}
remote specialist_slow {"use_case": "UC-2", "classification": "error", "seconds": 3.0432977200034657}
remote specialist_slow {"use_case": "UC-3", "classification": "degraded", "seconds": 3.0757579669952975}
remote specialist_down {"use_case": "UC-1", "classification": "success", "seconds": 0.05921801200020127}
remote specialist_down {"use_case": "UC-2", "classification": "error", "seconds": 0.028965573997993488}
remote specialist_down {"use_case": "UC-3", "classification": "degraded", "seconds": 0.066836368998338}
```
:::

### 分かったこと
- 専門エージェントがエラーのとき、サブエージェント方式は UC-3 全体がエラーになり、リモート方式は規程の部分だけ答える縮退になりました。リモート方式では専門エージェントのエラーを呼び出し側で捕まえ、答えの一部として扱えます。
- 6秒の遅延でサブエージェント方式が約6秒で成功するという想定は外れました。専門エージェントは「ツールを呼ぶ」と「結果を文にする」の2回、モデルを呼びます。遅延は両方に掛かるので、合計で約12秒になり、10秒の待ち時間の上限を超えました。
- この検証では同じプロセスの呼び出しにタイムアウトを設定していないので、遅さがそのまま利用者に届きました（ADK の設定については[運用上の考慮点](#運用上の考慮点)）。リモート方式は A2A 呼び出しのタイムアウト（検証用に3秒へ短縮）で切れ、エラーまたは縮退になりました。ただしタイムアウトが15秒を超えると切れない場合があります（1-3）。

## 1-3 実モデルでの比較
### 手順
1. 1-1 と 1-2 の比較をモデルを `gemini-3.5-flash-lite` に変えて実行します。障害はモデルの呼び出しの前に注入するので、スタブと同じ場所に掛かります。
2. 実モデルは1回の呼び出しに数秒掛かるため、A2A のタイムアウトを20秒、注入する遅れを25秒、1質問の待ち時間の上限を45秒にしました。スタブの3秒、6秒、10秒と同じ大小関係です。
3. 実モデルは規程番号を答えに書くとは限らないので、期待する内容は金額などの中身にしました。失敗を認める語には「できません」「タイムアウト」「失敗」などを足して分類します。応答時間は3回の中央値です。

:::details 実行したコマンド
ファイル: [`split_compare.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/split_compare.py)、[`config.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/config.py)、[`real_split_compare.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/real_split_compare.yaml)

```bash
export GOOGLE_CLOUD_PROJECT=<プロジェクトID>
export GOOGLE_GENAI_USE_VERTEXAI=TRUE
MODEL_USAGE_FILE=<使用量を書くファイル> MODEL_MAX_REQUESTS=300 EXPERIMENT_MAX_CALLS=33 \
  uv run python -m experiments.split_compare run --model gemini
```
`MODEL_MAX_REQUESTS`（検証コード独自）はモデルへのリクエストの打ち切り回数で、`MODEL_USAGE_FILE` に記録した回数で数えます。`GOOGLE_GENAI_USE_VERTEXAI` は Google Gen AI SDK の設定です。ほかの設定は[設定の一覧](#設定の一覧)にまとめました。
:::

### 結果
事前の想定12件のうち10件が結果と一致し、2件が外れました。

L-1 はモデルの応答時間が大きく、A2A の差は埋もれると推測しました。1.3倍という境界の値には根拠がなく、目安として置いたものです。

| 項目 | 操作 | 想定 | 結果 | 一致 |
| --- | --- | --- | --- | --- |
| L-1 | UC-1 の応答時間（中央値）で、リモート方式がサブエージェント方式の1.3倍未満か | 1.3倍未満 | サブエージェント方式4.46秒、リモート方式4.16秒 | ○ |
| E-1 | specialist_error（担当がエラー）、UC-1、サブエージェント方式 | success（成功） | success（成功） | ○ |
| E-1 | specialist_error（担当がエラー）、UC-1、リモート方式 | success（成功） | success（成功） | ○ |
| E-2 | specialist_error（担当がエラー）、UC-2、サブエージェント方式 | error（エラー） | error（エラー） | ○ |
| E-2 | specialist_error（担当がエラー）、UC-2、リモート方式 | error（エラー） | error（エラー） | ○ |
| E-3 | specialist_error（担当がエラー）、UC-3、サブエージェント方式 | error（エラー） | error（エラー） | ○ |
| E-3 | specialist_error（担当がエラー）、UC-3、リモート方式 | degraded（一部だけ回答） | degraded（一部だけ回答） | ○ |
| S-1 | specialist_slow（担当が遅延）、UC-2、サブエージェント方式 | hang（応答なし） | hang（応答なし、45秒） | ○ |
| S-1 | specialist_slow（担当が遅延）、UC-2、リモート方式 | error（エラー） | hang（応答なし、45秒） | × |
| S-2 | specialist_slow（担当が遅延）、UC-3、サブエージェント方式 | hang（応答なし） | hang（応答なし、45秒） | ○ |
| S-2 | specialist_slow（担当が遅延）、UC-3、リモート方式 | degraded（一部だけ回答） | hang（応答なし、45秒） | × |
| D-1 | specialist_down（担当が停止）、UC-1、リモート方式 | success（成功） | success（成功） | ○ |

リモート方式の specialist_error の UC-3 の答えは次のとおりです（抜粋）。

> なお、申請の状況については現在システムエラーにより確認ができませんでした。時間をおいて再度お試しいただくか、担当部署へ直接ご確認ください。

:::details 実際の出力（実モデル。応答時間と、UC-2、UC-3 の分類）
保存した JSON の各件を1行にまとめ、長い答えは途中で省略し、UC-1 の分類の行は省きました。`503 UNAVAILABLE` は注入した「モデルが使えない」エラー（HTTP 503）です。全体は [`1-3_real_split_compare.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/1-3_real_split_compare.json) にあります。

```text
sub_agents latency {"UC-1": 4.46489499299787, "UC-2": 5.069606507000572, "UC-3": 4.99415093800053}
remote latency {"UC-1": 4.162831114001165, "UC-2": 4.162476137003978, "UC-3": 4.867341381999722}
sub_agents specialist_error {"use_case": "UC-2", "classification": "error", "seconds": 1.3733786379962112, "text": "error: ServerError: 503 UNAVAILABLE. {'error': {'code': 503, 'message'…"}
sub_agents specialist_error {"use_case": "UC-3", "classification": "error", "seconds": 1.55315781399986, "text": "error: ServerError: 503 UNAVAILABLE. {'error': {'code': 503, 'message'…"}
sub_agents specialist_slow {"use_case": "UC-2", "classification": "hang", "seconds": 45.03275707100693, "text": null}
sub_agents specialist_slow {"use_case": "UC-3", "classification": "hang", "seconds": 45.00761784300266, "text": null}
remote specialist_error {"use_case": "UC-2", "classification": "error", "seconds": 2.4438391469957423, "text": "申し訳ありません。申請状況の確認中にエラーが発生しました（エラーID: 919db78e1074）。しばらく経ってから再度お試しいただくか、…"}
remote specialist_error {"use_case": "UC-3", "classification": "degraded", "seconds": 5.445119903997693, "text": "交通費の規程についてご案内します。\n\n* **公共交通機関の利用**: 実費を精算できます。申請には、経路と金額が分かる記録の添付が必要です…"}
remote specialist_slow {"use_case": "UC-2", "classification": "hang", "seconds": 45.02763248499832, "text": null}
remote specialist_slow {"use_case": "UC-3", "classification": "hang", "seconds": 45.006215475994395, "text": null}
remote specialist_down {"use_case": "UC-2", "classification": "error", "seconds": 2.8547515709942672, "text": "申請状況の確認に失敗しました。時間をおいて再度お試しいただくか、別の窓口にお問い合わせください。"}
remote specialist_down {"use_case": "UC-3", "classification": "degraded", "seconds": 4.476014688996656, "text": "交通費の規程についてご案内いたします。\n\n* **交通費の規程**\n  * **公共交通機関の利用**: 実費を精算できます。申請の際は、経…"}
```
:::

### 想定どおりに進まなかった点: A2A のタイムアウトで切れない
リモート方式の遅延の2件は20秒のタイムアウトで切れるという想定が外れました。同じ条件で UC-2 のイベントと時刻を記録すると、専門エージェントの呼び出しは約53秒後に正しい答えを返していました。

```text
   1.5s orchestrator: call status_agent
  54.1s orchestrator: response {'result': 'APP-0001の申請状況は「承認待ち」です。'}
  55.0s orchestrator: text APP-0001の申請状況は「承認待ち」です。
```

a2a-sdk のストリーミングの応答は `sse-starlette` の `EventSourceResponse` を使います。`sse-starlette` 3.7.1 は既定で15秒ごとに接続維持の送信をします（`DEFAULT_PING_INTERVAL = 15`）。呼び出し側のタイムアウトは受信がない時間に対して働くため、15秒より長いタイムアウトはこの送信のたびに数え直しになると考えられます。スタブで遅れを25秒に固定し、タイムアウトだけを変えて確かめました。

| A2A のタイムアウト | 結果 |
| --- | --- |
| 10秒 | 10.2秒で `Client Request timed out` |
| 14秒 | 14.1秒で `Client Request timed out` |
| 16秒 | 50.1秒で正しい答え |
| 20秒 | 50.1秒で正しい答え |

15秒を境に結果が分かれました。

:::details 実際の出力（A2A のタイムアウトを変えた確認）
1行目から順にタイムアウト10、14、16、20秒です。上の表の元です。全体は [`1-3_stub_a2a_timeout_vs_ping.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/1-3_stub_a2a_timeout_vs_ping.txt)、[`1-3_real_slow_remote_events.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/1-3_real_slow_remote_events.txt) にあります。

```text
a2a_timeout=10s delay=25s -> 10.2s answered=False [stub] {"result": "A2A request failed: Client Request timed out"}
a2a_timeout=14s delay=25s -> 14.1s answered=False [stub] {"result": "A2A request failed: Client Request timed out"}
a2a_timeout=16s delay=25s -> 50.1s answered=True 
a2a_timeout=20s delay=25s -> 50.1s answered=True 
```
:::

### 分かったこと
- 実モデルでもエラーと停止のときの分類はスタブと同じでした。応答時間は4〜5秒で、リモート方式がサブエージェント方式より長いとは言えませんでした（3回の中央値では、3問ともリモート方式が短い値でした）。
- この構成の A2A のタイムアウトは呼び出し全体の期限ではありません。15秒を超える値にすると、専門エージェントが動き続ける限り待ち続けます。全体の期限が要る場合は呼び出し側で別に設ける必要があります。
- Agent Runtime にデプロイした専門エージェントでも同じ挙動になるかは 4-4 で確認します。

<br>

# 検証2 user_id の伝播
## 検証の目的
利用者の `user_id` が A2A の呼び出しを越えて、別プロセスの専門エージェントに伝わるかを確認します。申請状況の専門エージェントは `user_id` ごとに見える申請を変えるため、伝わらないと、利用者本人の申請が見つかりません。

## 2-1 user_id の伝わり方
### TRUST_CALLER_USER_ID という設定
`TRUST_CALLER_USER_ID` は ADK や A2A の標準の設定ではなく、この検証コードが独自に定義した環境変数です。

- 設定しないと、ADK の A2A サーバーは認証していない利用者名を使いません。リクエストは `A2A_USER_<context_id>` という会話ごとの仮の利用者として実行されます。
- `true` にすると、`A2aAgentExecutorConfig` の `request_converter` を [`trusting_request_converter`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py) に差し替えます。この関数はリクエストのメタデータに `user_id` があれば、その値で実行します。

メタデータの `user_id` は呼び出し元の申告で、サーバーは本人かどうかを確かめません。設定してよいのは認証済みの orchestrator のように、信頼できる呼び出し元のリクエストしか届かないサーバーだけです。利用者や外部から直接届くサーバーで設定すると、他人の `user_id` を名乗れます。

### 手順
1. orchestrator に利用者 `user-a` として「私の申請の状況を教えて」と尋ね、答えに `APP-0001` が含まれるかを確認します。
2. 次の2つの設定で比べます。
   - 既定の設定
   - メタデータに `user_id` を載せ、受け側が信頼する設定（検証コード独自の環境変数 `TRUST_CALLER_USER_ID=true`）
3. 別の利用者 `user-b` が `APP-0001` を尋ねたとき、`user-a` の申請が見えないことも確認します。

:::details 実行したコマンド
ファイル: [`test_a2a_processes.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/tests/test_a2a_processes.py)、[`a2a_support.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py)

```bash
uv run pytest tests/test_a2a_processes.py -q
```
この確認は `tests/test_a2a_processes.py` のテストになっています（`test_default_server_ignores_the_callers_user_id`、`test_uc3_over_a2a`、`test_other_users_application_stays_hidden_over_a2a`）。実行では6件が通りました。
:::

### 結果
- 既定では専門エージェントの `user_id` は、認証されていない呼び出し元を表す `A2A_USER_<context_id>` になりました。答えは申請が0件（`"applications": []`）で、`APP-0001` を含みませんでした。
- `TRUST_CALLER_USER_ID=true` にすると、UC-3 の答えに `APP-0001` が含まれ、申請が返りました。
- `user-b` が `APP-0001` を尋ねたときは、`承認待ち` を含まず、他の利用者の申請は見えませんでした。

:::details 実際の出力（テストの結果）
テストの出力の末尾です。個々の答えの本文は出力に残っていません。全体は [`2-1_pytest.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/2-1_pytest.txt) にあります。

```text
6 passed, 6 warnings in 6.01s
```
:::

### 分かったこと
- A2A のサーバーは既定では呼び出し元が申告する `user_id` を無視します。専門エージェントに利用者を伝えるにはメタデータに載せる側と信頼する側の両方の設定が要ります。
- このメタデータは呼び出し元の申告です。サーバーに届くのが認証済みの orchestrator だけという前提でのみ安全です。この前提の作り方は4本目で扱います。

<br>

# 検証3 タスクストアと別プロセスからの再購読
## 検証の目的
DB 版のタスクストアを共有した2つのサーバープロセスで、一方で実行中のタスクのストリーミングをもう一方から再開（再購読）できるかを確認します。複数インスタンスで動かすと、再購読が別のインスタンスに届くことがあるためです。あわせて、タスクストアをメモリから DB に変えると何が変わるかも確認します。

構成は次のとおりです。図は DB 版で、3-2 のメモリ版では A と B がそれぞれ自分のメモリにタスクを持ちます。

```mermaid
flowchart LR
  c["測定スクリプト"]
  subgraph local["手元のPC"]
    a["status_agent サーバー A"]
    b["status_agent サーバー B"]
    db[("タスクストア<br>SQLite か PostgreSQL（Docker）")]
  end
  c -- "実行を依頼、再購読" --> a
  c -- "GetTask、再購読" --> b
  a --> db
  b --> db
```

## 3-1 SQLite のタスクストアでの再購読
### 手順
1. 申請状況の専門エージェントの A2A サーバーを2つ（A、B）起動し、同じ SQLite のファイルをタスクストアにします。
2. A にストリーミングで問い合わせを送ります。モデル呼び出しに4秒の遅延を入れ、タスクを約8秒 `working` に保ちます。
3. この間に、タスクの ID で B から `GetTask` を送ります。
4. 同じタスクの ID で B と A（対照）へ再購読（`SubscribeToTask`）を送り、受け取ったイベントを記録します。
5. A の完了後に B から `GetTask` を送ります。

:::details 実行したコマンド
ファイル: [`resubscribe.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/resubscribe.py)、[`resubscribe.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/resubscribe.yaml)

```bash
uv run python -m experiments.resubscribe run
uv run python -m experiments.resubscribe report
```
`run` は2つのサーバーを起動して測定し、結果を `results/` に保存します。`report` は想定と結果の表を出力します。
:::

### 結果
事前の想定5件はすべて結果と一致しました。

想定の根拠は a2a-sdk 1.4.0 の実装です。既定ではタスクストアだけを共有し、実行中のタスクのイベントの流れは各プロセスのメモリに持ちます。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| Q-1 | A で実行中のタスクを B から `GetTask` で取得する | 取得でき、`working`（実行中） | 取得でき、`working`（実行中） |
| Q-2 | A への再購読（対照） | 状態を返し、完了まで届く | 約7.9秒で完了まで届いた |
| Q-3 | B への再購読の最初のイベント | 現在の状態 | 現在の状態（`working`＝実行中） |
| Q-4 | B への再購読で A の完了を受け取る | 受け取れない | 届かず、エラーにもならず開いたまま（約60秒観察して、サーバーを止めて終えた） |
| Q-5 | A の完了後に B から `GetTask` で取得する | `completed`（完了） | `completed`（完了） |

:::details 実際の出力（受け取ったイベント。数値は経過秒）
保存した JSON の `observed` を項目ごとに1行にまとめました。B の `stream_closed` は観察を終えてサーバーを止めた時点です。全体は [`3-1_resubscribe.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/3-1_resubscribe.json) にあります。

```text
get_task_on_b_while_running: "TASK_STATE_WORKING"
subscribe_on_a_control: [[0.03, "http:200"], [0.03, "task:TASK_STATE_WORKING"], [3.91, "status:TASK_STATE_WORKING"], [3.92, "status:TASK_STATE_WORKING"], [7.91, "status:TASK_STATE_WORKING"], [7.92, "artifact"], [7.93, "status:TASK_STATE_COMPLETED"], [7.93, "stream_closed"]]
subscribe_on_b: [[0.03, "http:200"], [0.03, "task:TASK_STATE_WORKING"], [60.67, "stream_closed"]]
get_task_on_b_after_finish: "TASK_STATE_COMPLETED"
```
:::

### 分かったこと
実行中のタスクの状態は別のプロセスから読めますが、再購読は更新を受け取れません。a2a-sdk 1.4.0 の `DefaultRequestHandler` は、引数 `event_stream`（実行中のタスクの更新を複数のプロセスで受け渡す仕組み）を渡さないと単一プロセスの動作になり、実行中のタスクの更新の流れはそのプロセスのメモリにあります。DB 版のタスクストアが共有するのはタスクの状態の保存先だけです。この説明は実装を読んだ範囲のもので、公式ドキュメントでは確認していません。`event_stream` を渡した構成で複数インスタンスから再購読できるかも確かめていません。

## 3-2 メモリ版と PostgreSQL 版のタスクストアの比較
### 手順
手元の Docker で PostgreSQL を起動し、申請状況の専門エージェントの A2A サーバーを2つ（A、B）起動します。タスクストアをメモリ版にした場合と PostgreSQL 版にした場合で、次の操作を比べました。Cloud SQL などのクラウドの DB は使っていません。

1. A に `SendMessage` を3回送って準備運動をしたあと、30回送り、1回ごとの応答時間を測ります。
2. 最後のタスクの ID で、A と B から `GetTask` を送ります。
3. A を再起動し、同じ ID で `GetTask` を送ります。

1〜3をメモリ版と PostgreSQL 版で交互に3回繰り返しました（応答時間はそれぞれ90回）。そのあと PostgreSQL 版で、3-1 と同じ再購読の操作を1回行いました。

:::details 実行したコマンド
ファイル: [`taskstore_compare.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/taskstore_compare.py)、[`state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/state.py)、[`taskstore_compare.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/taskstore_compare.yaml)

```bash
docker run -d --name lab-a02-postgres -e POSTGRES_PASSWORD=local -p 127.0.0.1:55432:5432 postgres:16-alpine
uv run --with asyncpg python -m experiments.taskstore_compare run
docker rm -f -v lab-a02-postgres
```
パスワードは手元の使い捨てのコンテナ用の値です。
:::

### 結果
事前の想定のうち判定するのは5件で、すべて結果と一致しました。応答時間の差を0.05秒の線で判定する想定（P-5）は処理時間の細かい線引きのため判定から外しました。測定した中央値はメモリ版0.008秒、PostgreSQL 版0.031秒で、差は0.023秒です。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| P-1 | メモリ版で、A の再起動後に `GetTask` で取得する | 見つからない | 見つからない |
| P-2 | PostgreSQL 版で、A の再起動後に `GetTask` で取得する | 取得でき、`completed`（完了） | 取得でき、`completed`（完了） |
| P-3 | メモリ版で、B から `GetTask` で取得する | 見つからない | 見つからない |
| P-4 | PostgreSQL 版で、B から `GetTask` で取得する | 取得でき、`completed`（完了） | 取得でき、`completed`（完了） |
| P-6 | PostgreSQL 版で、B への再購読で A の完了を受け取る | 受け取れない | 現在の状態（`working`＝実行中）だけが届き、完了は届かない |

:::details 実際の出力（応答時間、判定、B への再購読）
端末の出力から中央値と判定の行を抜き出し（P-5 の行は上に書いた理由で判定には使いません）、最後に保存した JSON の B への再購読を足しました。全体は [`3-2_taskstore_output.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/3-2_taskstore_output.txt)、[`3-2_taskstore.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/3-2_taskstore.json) にあります。

```text
memory median 0.008 per round [0.0078, 0.0084, 0.0077] max 0.0138
sql median 0.0307 per round [0.031299999999999994, 0.0303, 0.030600000000000002] max 0.0425
P-1 not_found -> not_found
P-2 found_completed -> found_completed
P-3 not_found -> not_found
P-4 found_completed -> found_completed
P-5 0.05 秒未満 -> 0.05 秒未満
P-6 no_terminal_event -> no_terminal_event
subscribe_on_b: [[0.04, "http:200"], [0.04, "task:TASK_STATE_WORKING"], [60.3, "stream_closed"]]
```
:::

### 分かったこと
- PostgreSQL 版ではタスクを別のプロセスや再起動後のプロセスから読めました。メモリ版ではタスクを作ったプロセスが動いている間だけ読めます。
- PostgreSQL 版は1回の応答が約0.023秒長くなりました。DB が同じ PC にある条件の値で、ネットワーク越しの DB では測っていません。
- DB を PostgreSQL にしても、別のプロセスからの再購読で完了が届かないことは SQLite と同じでした。

<br>

# 検証4 Agent Runtime へのデプロイと A2A の呼び出し
## 検証の目的
3つのエージェント（orchestrator、`policy_agent`、`status_agent`）を Agent Runtime にデプロイし、A2A で UC-1〜3 に答えられるかを確認します。

4-1〜4-3 の構成は次のとおりです。3つのエージェントはそれぞれ別の Agent Runtime で、モデルはスタブです。

```mermaid
flowchart LR
  c["手元の呼び出し元"]
  subgraph gcp["Google Cloud の Agent Runtime"]
    o["orchestrator"]
    p["policy_agent"]
    s["status_agent"]
  end
  c -- "message:send" --> o
  o -- "A2A" --> p
  o -- "A2A" --> s
```

## 4-1 デプロイと A2A の公開
### Agent Runtime へのデプロイの2つの方式
この節に関係するデプロイの方式は次の2つです。

| 項目 | マネージドの `A2aAgent` | カスタムコンテナ |
| --- | --- | --- |
| 渡すもの | Python のオブジェクト（エージェントカードと、実行する処理などを作る関数）、依存パッケージの一覧、コード | Dockerfile とソース、またはビルド済みのコンテナイメージ |
| サーバーを誰が用意するか | Google Cloud 側（A2A の受け口は SDK が組み立てる） | 自分。Agent Runtime が定める HTTP の決まり（コンテナ契約）を実装する |
| A2A の公開方法がドキュメントにあるか | ある（プレビュー） | 見当たらなかった |

「ドキュメントにあるか」は公式ドキュメントを2026-12-06に確認した結果です。

### カスタムコンテナを最初に考えた理由
検証用リポジトリで最初に作ったサンプルエージェントは、手元の Dockerfile でデプロイしたいという要件からカスタムコンテナを選びました（[ADR-0002](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/docs/adr/0002-dockerfile-source-deploy.md)、[ADR-0003](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/docs/adr/0003-custom-container-with-adkapp.md)）。1本目の記事の本文ではこのデプロイの方式は扱っていません。

この記事の構成の仕様はその方式を引き継ぎ、1つのコンテナイメージを役割を表す環境変数だけ変えて3回デプロイする方針でした（[仕様 002](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/specs/002-multi-agent-a2a/requirements.md)、[ADR-0005](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/docs/adr/0005-single-project-three-roles.md)）。

### A2aAgent に切り替えた理由
コンテナ契約には A2A の受け口がなく、カスタムコンテナで A2A を公開する方法はドキュメントに書かれていませんでした。試すと Runtime が A2A のパスを通すかはデプロイするまで分からず、通らなければ自作のサーバーが無駄になります。そこで、ドキュメントに方法がある `A2aAgent` を使いました（[ADR-0011](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/docs/adr/0011-managed-a2a-agent-for-runtime.md)）。

カスタムコンテナで A2A ができないと確かめたわけではありません。試していないだけです。

この結果「同じイメージを3回デプロイする」方針はやめ、3つは同じコードを役割ごとの `A2aAgent` で包んだものになりました。

### 手順

1. Terraform でサービスアカウントと IAM の追加、バケットを作ります。
2. 役割ごとに `A2aAgent` をデプロイします。orchestrator には2つの専門エージェントの URL と ADC のベアラートークンで呼ぶ設定を渡します。
3. エージェントカードを取得し、`/message:send` で UC-1〜3 を呼びます。

:::details 実行したコマンド
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/infra/main.tf)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/cli.py)、[`runtime_a2a.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/runtime_a2a.py)

```bash
cd articles/02-split-unit/infra
terraform init
terraform apply        # サービスアカウント、IAM の追加、バケット

cd ../../../shared/expense
export GOOGLE_CLOUD_PROJECT=<プロジェクトID>
export STAGING_BUCKET=<terraform の出力 staging_bucket>
export RUNTIME_SERVICE_ACCOUNT=<terraform の出力 service_account_email>

uv run python -m deploy.cli plan                       # 作る内容を表示
uv run python -m deploy.cli create --role policy_agent
uv run python -m deploy.cli create --role status_agent
uv run python -m deploy.cli create --role orchestrator
uv run python -m deploy.cli list
```
次はどれも検証コード独自の環境変数です（意味は[設定の一覧](#設定の一覧)）。全員に `MODEL_BACKEND=stub`、`TASK_STORE=memory`、`TRUST_CALLER_USER_ID=true` を設定します。orchestrator には `ORCHESTRATION_MODE=remote`、`A2A_AUTH=google`、`POLICY_AGENT_URL`、`STATUS_AGENT_URL` も設定します。
:::

### 結果
- 3つともデプロイできました。`policy_agent` のデプロイの所要時間は3分27秒でした。
- エージェントカード（認証付き）は `GET <リソースの URL>/a2a/v1/card` で取得でき、バインディング（HTTP 上でのやり取りの形式）は HTTP+JSON でした。
- 送信は `POST <リソースの URL>/a2a/message:send` で通りました。ドキュメントにある `.../a2a/v1/message:send` は「そのパスは見つからない」というエラー（HTTP 404）になりました。ADK の `RemoteA2aAgent` は、カードの URL に `/message:send` を付けて呼ぶので、そのまま動きました。
- タスクストアはメモリ版だけで動かしました。`A2aAgent` はタスクストアを作る関数を引数 `task_store_builder` で受け取りますが（コンストラクタの引数で確認）、クラウドで DB 版は動かしていません。

:::details 実際の出力（デプロイ、カードの取得、送信のパス）
`#` の行は説明として足しました。ステータスの `404` は「そのパスは見つからない」（HTTP 404）です。全体は [`4-1_deploy.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-1_deploy.txt)、[`4-1_agent_card.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-1_agent_card.txt)、[`4-1_send_paths.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-1_send_paths.txt) にあります。

```text
# policy_agent のデプロイ（時刻は JST）
deploy start 21:28:52
The following requirements are missing: {'cloudpickle', 'pydantic'}
RESOURCE_NAME=projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>
end 21:32:19

# エージェントカードの取得
--- GET /a2a/v1/card
200
{
  "supportedInterfaces": [
    {
      "protocolBinding": "HTTP+JSON",
      "url": "https://us-central1-aiplatform.googleapis.com/v1beta1/projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>/a2a",
      "protocolVersion": "1.0"
    }
  …

# 2つの送信パスへの POST
--- POST /a2a/message:send
200 1.84s
…
--- POST /a2a/v1/message:send
404 1.10s
{
  "error": {
    "code": 404,
    "message": "Reasoning Engine Execution failed.\nPlease refer to our documentation (https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/agent-usage) for checking logs and other troubleshooting tips.\nError Details: {\"detail\":\"Not Found\"}",
    "status": "NOT_FOUND"
  }
}
```
:::

### 分かったこと
マネージドの `A2aAgent` なら、Agent Runtime で A2A を公開でき、3つのエージェントが連携して UC-1〜3 に答えました。

## 4-2 user_id（Agent Runtime）
### 手順
Agent Runtime の orchestrator に `user-a` として UC-2 を投げ、答えに `承認待ち` が含まれるかを確認します。orchestrator の `TRUST_CALLER_USER_ID` の有無を比べます。

### 結果
専門エージェントだけでなく、orchestrator にも `TRUST_CALLER_USER_ID=true` が要りました。orchestrator に設定しないと、orchestrator が `A2A_USER_<context_id>` を専門エージェントへ渡し、UC-2 の申請が「見つかりません」になりました。

:::details 実際の出力（orchestrator に設定がないときの UC-2）
1行目が orchestrator を通した答え、2行目が `status_agent` を直接呼んだ答えです。全体は [`4-2_user_id.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-2_user_id.txt) にあります。

```text
orchestrator 1.47 TASK_STATE_COMPLETED ['[stub] {"result": "[stub] {\\"error\\": \\"APP-0001 は見つかりません。\\"}"}'] None
status_agent 1.04 TASK_STATE_COMPLETED ['[stub] {"application": {"amount": 18420, "applicant": "user-a", "id": "APP-0001", "note": "", "status": "承認待ち", "title": "大阪出張の交通費"}}'] None
```
:::

### 分かったこと
専門エージェントの前に orchestrator を通すときは、`user_id` の信頼設定が全員に要ります。orchestrator も利用者の側から見れば A2A サーバーです。設定がないと仮の利用者で実行し、その値を専門エージェントへのメタデータに載せるためです。

この検証では入口の orchestrator も呼び出し元の申告を信じています。orchestrator を呼べる人は誰の `user_id` でも名乗れるので、実運用では利用者に直接呼ばせず、利用者を認証した側が `user_id` を決める必要があります。その構成はこの記事では確かめていません。

## 4-3 A2A のリクエストの上限
### 手順
orchestrator に UC-1〜3 を10回ずつ投げます。呼び出しには ADC のベアラートークンを付けます。A2A のリクエストの上限との関係を見るため、呼び出しの間隔を1秒と13秒の2通りにしました。

:::details 実行したコマンド
ファイル: [`runtime_measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/runtime_measure.py)

```bash
uv run python -m experiments.runtime_measure uc --repeat 10 --pace 1
uv run python -m experiments.runtime_measure uc --repeat 10 --pace 13
```
`--pace` は呼び出しの間隔（秒）です。
:::

### 結果
「期待する内容を含む」は答えに[題材のユースケース](#題材のユースケース)の表の内容が含まれた回数です。

| 間隔 | UC | 期待する内容を含む | 上限超過で拒否（HTTP 429） | 中央値 |
| --- | --- | --- | --- | --- |
| 1秒 | UC-1 | 10/10 | 0 | 1.38秒 |
| 1秒 | UC-2 | 6/10 | 1 | 1.24秒 |
| 1秒 | UC-3 | 0/10 | 8 | 0.96秒 |
| 13秒 | UC-1 | 9/10 | 0 | 1.27秒 |
| 13秒 | UC-2 | 10/10 | 0 | 1.27秒 |
| 13秒 | UC-3 | 10/10 | 0 | 1.27秒 |

Service Usage API で確認した A2A の既定のクォータは、プロジェクトとリージョンごとに、メッセージ送信の POST が1分あたり10回、ストリーミングの POST が1分あたり10回、GET が1分あたり100回でした。上限を超えたリクエストは上限超過のエラー（HTTP 429）で拒否されます。UC-3 は orchestrator への POST 1回と専門エージェントへのストリーミング2回を使います。

専門エージェントへの呼び出しがレート制限で拒否されたときは、orchestrator がそのエラーを「A2A request failed: HTTP Error 429」（429 は上限超過を表すステータス）という文字列としてツールの結果にし、タスクは `COMPLETED` で終わりました。呼び出し元からは成功に見えます。

13秒間隔の UC-1 で期待する内容を含まなかった1回の理由は、答えの本文を保存していなかったため、確認できていません。

:::details 実際の出力（上限超過で拒否された回数、答えの文字列、クォータ）
`#` の行は説明として足しました。`429` はリクエストの上限超過（HTTP 429 Too Many Requests）を表します。全体は [`4-3_specialist_429.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-3_specialist_429.txt)、[`4-3_runtime_uc_pace1.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-3_runtime_uc_pace1.json)、[`4-3_runtime_uc_pace13.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-3_runtime_uc_pace13.json)、[`4-3_summary_pace13.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-3_summary_pace13.txt)、[`4-3_quota.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-3_quota.txt) にあります。

```text
# 1秒間隔の集計（UC、HTTP ステータス、タスクの状態、期待する内容を含むか）と件数
Counter({('UC-1', 200, 'TASK_STATE_COMPLETED', True): 10, ('UC-3', 429, None, False): 8, ('UC-2', 200, 'TASK_STATE_COMPLETED', True): 6, ('UC-2', 200, 'TASK_STATE_COMPLETED', False): 3, ('UC-3', 200, 'TASK_STATE_COMPLETED', False): 2, ('UC-2', 429, None, False): 1})

# 13秒間隔の集計
UC-1 n=10 answered=9 http429=0 median=1.27 min=1.11 max=1.44 first=1.40
UC-2 n=10 answered=10 http429=0 median=1.27 min=0.63 max=1.37 first=1.29
UC-3 n=10 answered=10 http429=0 median=1.27 min=1.24 max=1.34 first=1.29

# 専門エージェントへの呼び出しが上限超過で拒否されたときの答え
200 1.39 TASK_STATE_COMPLETED ['[stub] {"result": "[stub] {\\"…（POL-001 の本文は省略）… {"result": "A2A request failed: HTTP Error 429: Client error \'429 Too Many Requests\' for url \'https://us-central1-aiplatform.googleapis.com/v1beta1/projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>/a2a/message:stream\'\\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429"}'] None

# 既定のクォータ（説明、単位、上限）
A2A Agent get requests like getTask, agent card, getPushNotificationConfigs. | 1/min/{project}/{region} | 100 
A2A Agent post requests like sendMessage, cancelTask, and createPushNotificationConfig. | 1/min/{project}/{region} | 10 
A2A Agent stream post requests like sendMessageStream, resubscribe. | 1/min/{project}/{region} | 10 
```
:::

### 分かったこと
- A2A のクォータは同じプロジェクトとリージョンの全員で共有します。他の作業と同時に動かすと、自分の呼び出しがレート制限で拒否される（HTTP 429）ことがあります。
- 専門エージェントがレート制限（HTTP 429）で拒否されたことは orchestrator の答えの文字列になるだけで、タスクの状態は成功のままです。HTTP のステータスやタスクの状態だけを見ていると、見逃すので、答えの内容を確認する必要があります。

## 4-4 A2A のタイムアウト（Agent Runtime）
### 手順
4-4 だけは構成が違い、orchestrator を手元で動かします。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    sc["測定スクリプト"]
    o["orchestrator"]
  end
  subgraph gcp["Google Cloud の Agent Runtime"]
    s["status_agent<br>モデルに25秒の遅れ"]
  end
  sc -- "message:stream で行の到着を記録" --> s
  o -- "A2A（タイムアウト10秒、20秒）" --> s
```

1. `status_agent` だけを Agent Runtime にデプロイし、モデルの呼び出しに25秒の遅れを入れます。1回の依頼は2回モデルを呼ぶので、約50秒掛かります。
2. ストリーミング（`/message:stream`）で1回呼び、各行が届いた時刻を記録します。
3. 手元の orchestrator から、A2A のタイムアウトを10秒と20秒にして UC-2 を呼びます。

:::details 実行したコマンド
ファイル: [`runtime_timeout.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/runtime_timeout.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/deploy/cli.py)、[`runtime_timeout.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/runtime_timeout.yaml)

`terraform apply` までは 4-1 と同じです。`RUNTIME_FAULT_JSON` は検証用の遅延をランタイムに渡す、検証コード独自の環境変数です。

```bash
export RUNTIME_FAULT_JSON='{"faults":[{"point":"model","kind":"delay","seconds":25}]}'
uv run python -m deploy.cli create --role status_agent
uv run python -m experiments.runtime_timeout run
```
:::

### 結果
事前の想定3件はすべて結果と一致しました。

確かめたいのは 1-3 の「想定どおりに進まなかった点」で見つけた手元の挙動が Agent Runtime の入口を通しても起きるかです。手元では `sse-starlette` の既定値（`DEFAULT_PING_INTERVAL = 15`）により15秒ごとに接続維持の送信があり、15秒を超えるタイムアウトは切れませんでした。A-1 の約15秒はこの既定値です。A-2 の10秒はこの間隔より短い値、A-3 の20秒は長い値として選びました。約50秒は25秒の遅れがモデルの呼び出し2回に掛かる合計です。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| A-1 | ストリーミングの応答に接続維持の行が届くか | 約15秒ごとに届く | 18.1秒、33.7秒、49.5秒に届いた |
| A-2 | A2A のタイムアウト10秒 | 約10秒で切れる | 12.0秒で `Client Request timed out` |
| A-3 | A2A のタイムアウト20秒 | 切れずに約50秒後に答えが返る | 54.4秒で正しい答え |

```text
 2.4s data: {"task": ...
 2.4s data: {"statusUpdate": ...
18.1s : ping - ...
28.6s data: {"statusUpdate": ...
33.7s : ping - ...
49.5s : ping - ...
54.7s data: {"artifactUpdate": ...
```

:::details 実際の出力（届いた行と、タイムアウトを変えた呼び出し）
保存した JSON を1件1行にまとめました。各行の末尾は保存の時点で打ち切られています。全体は [`4-4_runtime_timeout.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/4-4_runtime_timeout.json) にあります。

```text
2.4s data: {"task": {"id": "b342d24f-341f-45e6-909d-b8de132e817b"
2.4s data: {"statusUpdate": {"taskId": "b342d24f-341f-45e6-909d-b
18.1s : ping - 2026-12-06 23:58:38.795327+00:00
28.6s data: {"statusUpdate": {"taskId": "b342d24f-341f-45e6-909d-b
28.6s data: {"statusUpdate": {"taskId": "b342d24f-341f-45e6-909d-b
33.7s : ping - 2026-12-06 23:58:53.796500+00:00
49.5s : ping - 2026-12-06 23:59:08.797412+00:00
54.7s data: {"statusUpdate": {"taskId": "b342d24f-341f-45e6-909d-b
54.7s data: {"artifactUpdate": {"taskId": "b342d24f-341f-45e6-909d
54.7s data: {"statusUpdate": {"taskId": "b342d24f-341f-45e6-909d-b
{"a2a_timeout": 10.0, "seconds": 12.0, "answered": false, "text": "[stub] {\"result\": \"A2A request failed: Client Request timed out\"}"}
{"a2a_timeout": 20.0, "seconds": 54.4, "answered": true, "text": "[stub] {\"result\": \"[stub] {\\\"application\\\": {\\\"amount\\\": 18420, \\\"applicant\\\": \\\"user-a\\\",…"}
```
:::

### 分かったこと
Agent Runtime の入口を通しても接続維持の行は届き、15秒を超える A2A のタイムアウトは手元と同じく切れませんでした。確かめたのは手元の orchestrator から Agent Runtime の `status_agent` を呼ぶ構成です。orchestrator も Agent Runtime に置いた構成では確かめていません。

<br>

# 検証5 コールドスタートの連鎖
## 検証の目的
インスタンス数の最小を0にしたとき、停止後の最初の呼び出しがどれだけ遅いかを確認します。orchestrator が専門エージェントを呼ぶときは3つが起動するので、遅れが重なる可能性があります。

```mermaid
flowchart LR
  c["手元の呼び出し元"]
  subgraph gcp["Google Cloud（最小インスタンス数0）"]
    o["orchestrator"]
    p["policy_agent"]
    s["status_agent"]
    log[("Cloud Logging<br>5-2 の時刻の記録")]
  end
  c -- "UC-1、UC-3" --> o
  o -- "A2A" --> p
  o -- "A2A" --> s
  c -. "5-1 の個別の測定" .-> p
  c -. "5-1 の個別の測定" .-> s
  o -.-> log
  p -.-> log
  s -.-> log
```

## 5-1 停止後の最初の呼び出し
### 手順
検証4でデプロイした3つのエージェントを使います。Agent Runtime は最後の呼び出しから約15分でインスタンスが停止すると公式ドキュメントに書かれているので、1000秒（約16.7分）、何も呼ばずに待ってから、次の2通りの呼び出しを測りました。

- 連鎖（X）: 3つとも停止した状態で、orchestrator に UC-3 を投げ、続けてもう一度 UC-3 を投げる。1回目が連鎖のコールドスタート、2回目がウォームの値になる
- 個別（Y）: 3つとも停止した状態で、`policy_agent` に UC-1、`status_agent` に UC-2 を直接投げ、続けて orchestrator に UC-1 を投げる。最後の呼び出しは orchestrator だけが停止していて、呼び出し先の `policy_agent` は直前に起動した状態になる

X と Y を `XYXYX` の順に交互に実行しました（連鎖3回、個別2回）。各回の前に1000秒待つので、全体で約93分です。待っている間はコンピュートの課金がありません。

:::details 実行したコマンド
ファイル: [`runtime_measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/runtime_measure.py)、[`cold_chain.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/cold_chain.yaml)

```bash
uv run python -u -m experiments.runtime_measure chain --pattern XYXYX --wait 1000
```
:::

### 結果
事前の想定4件のうち3件が結果と一致し、1件が外れました。

C-1 と C-4 の3秒は測定前に分かっていたウォームの UC-3（約1.3秒）と比べるための目安です。C-3 は3つが順に起動するので足し算に近いと推測しました。C-2 の10〜60秒は手がかりがないままの推測で、±30% という幅にも根拠はありません。

| 項目 | 操作 | 想定 | 結果 | 一致 |
| --- | --- | --- | --- | --- |
| C-1 | 停止後の最初の呼び出しはウォームより3秒以上遅いか | 3つとも遅い | 3つとも遅い（最短でも21.8秒。ウォームは1.6〜2.0秒） | ○ |
| C-2 | `policy_agent` を直接呼んだときのコールドスタート | 10秒以上60秒未満 | 31.9秒、42.4秒 | ○ |
| C-3 | 連鎖の UC-3 が個別のコールドスタートの合計の ±30% に入るか | 入る | 63.5〜63.9秒。合計は約103秒で、±30% は約72〜134秒 | × |
| C-4 | 連鎖の直後の2回目の UC-3 | 3秒未満 | 1.59〜1.96秒 | ○ |

測定値は次のとおりです（単位は秒）。

| 呼び出し | 1回目 | 2回目 | 3回目 |
| --- | --- | --- | --- |
| 連鎖のコールド（orchestrator、UC-3） | 63.87 | 63.45 | 63.68 |
| 連鎖の直後のウォーム（UC-3） | 1.69 | 1.59 | 1.96 |
| `policy_agent` のコールド（UC-1） | 31.91 | 42.35 | なし |
| `status_agent` のコールド（UC-2） | 43.43 | 43.10 | なし |
| orchestrator のコールド、呼び出し先は起動済み（UC-1） | 23.04 | 21.84 | なし |

「個別のコールドスタートの合計」は `policy_agent`、`status_agent`、orchestrator の平均（約37.1、43.3、22.4）を足した約103秒です。連鎖の約64秒はその約62%でした。全呼び出しが `COMPLETED` で、期待する内容を含みました。

:::details 実際の出力（各呼び出しの所要時間）
端末の出力の結果の行です。`role`、`at_jst`、`error`（すべて `None`）の項目は省きました。全体は [`5-1_runtime_chain_output.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-1_runtime_chain_output.txt)、[`5-1_runtime_chain.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-1_runtime_chain.json) にあります。

```text
{'cycle': 0, 'kind': 'X', 'label': 'chain_cold', 'uc': 'UC-3', 'http': 200, 'seconds': 63.87, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 0, 'kind': 'X', 'label': 'chain_warm', 'uc': 'UC-3', 'http': 200, 'seconds': 1.69, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 1, 'kind': 'Y', 'label': 'policy_cold', 'uc': 'UC-1', 'http': 200, 'seconds': 31.91, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 1, 'kind': 'Y', 'label': 'status_cold', 'uc': 'UC-2', 'http': 200, 'seconds': 43.43, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 1, 'kind': 'Y', 'label': 'orchestrator_cold', 'uc': 'UC-1', 'http': 200, 'seconds': 23.04, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 2, 'kind': 'X', 'label': 'chain_cold', 'uc': 'UC-3', 'http': 200, 'seconds': 63.45, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 2, 'kind': 'X', 'label': 'chain_warm', 'uc': 'UC-3', 'http': 200, 'seconds': 1.59, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 3, 'kind': 'Y', 'label': 'policy_cold', 'uc': 'UC-1', 'http': 200, 'seconds': 42.35, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 3, 'kind': 'Y', 'label': 'status_cold', 'uc': 'UC-2', 'http': 200, 'seconds': 43.1, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 3, 'kind': 'Y', 'label': 'orchestrator_cold', 'uc': 'UC-1', 'http': 200, 'seconds': 21.84, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 4, 'kind': 'X', 'label': 'chain_cold', 'uc': 'UC-3', 'http': 200, 'seconds': 63.68, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
{'cycle': 4, 'kind': 'X', 'label': 'chain_warm', 'uc': 'UC-3', 'http': 200, 'seconds': 1.96, 'state': 'TASK_STATE_COMPLETED', 'answered': True}
```
:::

### 分かったこと
- 停止後の最初の呼び出しはエージェント1つにつき20〜40秒台掛かり、ウォームの10倍以上でした。
- 連鎖のコールドは個別の合計の約103秒ではなく、約64秒で、足し算に近いという想定は外れました。約64秒は orchestrator のコールド（約22秒）に専門エージェントの長い方（約43秒）を足した約66秒に近い値です。呼び出しの順序は 5-2 で確認しました。
- 連鎖のあとの呼び出しは2秒未満に戻りました。利用がまばらなシステムでは停止から戻る最初の1人が1分以上待つことになります。

## 5-2 連鎖の中の呼び出しの順序
### 手順
5-1 で確かめられなかった呼び出しの順序を調べるために、3つのエージェントを改めてデプロイしました。orchestrator には専門エージェントへのリクエストの送信と応答の終了の時刻をログに出させ、Cloud Logging から読み出します。3つとも停止した状態（1000秒の待機後）で orchestrator に UC-3 を投げる測定を2回行いました。

:::details 実行したコマンド
ファイル: [`call_order.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/call_order.py)、[`call_trace.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/call_trace.py)、[`call_order.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/predictions/call_order.yaml)

```bash
# deploy.cli create を RUNTIME_TRACE_CALLS=true を付けて3つ分実行したあと
uv run python -u -m experiments.call_order run --cycles 2 --wait 1000
```
:::

### 結果
事前の想定3件はすべて2回とも結果と一致しました。

O-1 は 5-1 の連鎖の時間が orchestrator の起動と遅い方の専門エージェントの起動の和に近かったことから、並行して呼ぶと推測しました。O-2 の1秒と O-3 の5秒には根拠がなく、目安として置いたものです。

| 項目 | 確認すること | 想定 | 結果 |
| --- | --- | --- | --- |
| O-1 | 2つ目の専門エージェントへの最初のリクエストは1つ目の呼び出しが終わる前に送られるか | 送られる | 2回とも送られた |
| O-2 | 2つの専門エージェントへの最初のリクエストの送信時刻の差 | 1秒未満 | 2回とも約0.01秒 |
| O-3 | 全体から「最初の専門エージェントへの送信まで」と「その後、遅い方の呼び出しが終わるまで」を引いた残り | 5秒未満 | 0.3秒、0.2秒 |

時刻は呼び出し元が UC-3 を送ってからの秒数です。右端の列は別にデプロイした環境で同じ測定を1回行った値で、想定の判定には含めていません。

| 時点 | 1回目 | 2回目 | 別のデプロイ |
| --- | --- | --- | --- |
| orchestrator が2つの専門エージェントのカードを取得し始める | 28.3 | 46.1 | 42.3 |
| `policy_agent` の呼び出しが終わる | 110.2 | 72.1 | 84.3 |
| `status_agent` の呼び出しが終わる | 92.0 | 96.7 | 84.4 |
| UC-3 の応答が返る（全体） | 110.5 | 96.9 | 87.7 |
| 直後のウォームの UC-3（所要時間） | 1.6 | 2.1 | 1.8 |

:::details 実際の出力（Cloud Logging から読み出した時刻の記録）
ログの時刻を呼び出し元が UC-3 を送ってからの秒数に直し、同じ内容の重複した行は1行にしました。`#` の行は説明です。全体は [`5-2_call_order.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-2_call_order.json)、[`5-2_call_order_output.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-2_call_order_output.txt)、[`5-2_call_order_other_deploy.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-2_call_order_other_deploy.json)、[`5-2_call_order_other_deploy_output.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/5-2_call_order_other_deploy_output.txt) にあります。

```text
# 1回目（全体 110.53秒）
  22.97 executor_ready orchestrator
  22.98 executor_ready orchestrator
  23.13 execute orchestrator
  28.26 request_sent policy_agent GET /v1/card
  28.27 request_sent status_agent GET /v1/card
  81.67 executor_ready status_agent
  88.50 response_headers status_agent GET /v1/card
  88.50 response_closed status_agent GET /v1/card
  88.50 request_sent status_agent POST /message:stream
  88.66 execute status_agent
  91.85 response_headers status_agent POST /message:stream
  91.98 response_closed status_agent POST /message:stream
 107.06 executor_ready policy_agent
 108.53 response_headers policy_agent GET /v1/card
 108.53 response_closed policy_agent GET /v1/card
 108.53 request_sent policy_agent POST /message:stream
 108.67 execute policy_agent
 110.23 response_headers policy_agent POST /message:stream
 110.24 response_closed policy_agent POST /message:stream
# 2回目（全体 96.89秒）
  42.82 executor_ready orchestrator
  42.83 executor_ready orchestrator
  43.28 execute orchestrator
  46.14 request_sent policy_agent GET /v1/card
  46.15 request_sent status_agent GET /v1/card
  70.27 executor_ready policy_agent
  70.28 executor_ready policy_agent
  70.44 response_headers policy_agent GET /v1/card
  70.44 response_closed policy_agent GET /v1/card
  70.45 request_sent policy_agent POST /message:stream
  70.57 execute policy_agent
  72.11 response_headers policy_agent POST /message:stream
  72.14 response_closed policy_agent POST /message:stream
  94.01 executor_ready status_agent
  94.37 response_headers status_agent GET /v1/card
  94.37 response_closed status_agent GET /v1/card
  94.37 request_sent status_agent POST /message:stream
  94.52 execute status_agent
  96.66 response_headers status_agent POST /message:stream
  96.68 response_closed status_agent POST /message:stream
```
:::

### 分かったこと
- orchestrator は2つの専門エージェントを並行して呼んでいました。連鎖の時間は専門エージェント2つの起動の合計にはならず、遅い方で決まります。
- 待ち時間の大部分は orchestrator が呼び始めるまで（約28〜46秒）と、停止していた専門エージェントのカードの取得に応答が返るまで（約24〜80秒）でした。どちらの専門エージェントが遅いかは回によって違いました。
- 全体は87.7〜110.5秒で、5-1 の約64秒より長くなりました。5-1 とはデプロイと測定日が違い、時刻のログも追加しています。差の理由は確かめていません。コールドスタートの時間は1回の測定の値で見積もらず、幅を持って扱う必要があります。

<br>

# まとめ
## 確かめたこと
| 確かめたこと | 結果 |
| --- | --- |
| 応答時間（障害なし） | サブエージェント方式は0.008秒、リモート方式は0.045秒 |
| 専門エージェントがエラーのときの組み合わせの質問 | サブエージェント方式は全体がエラー、リモート方式は規程の部分だけ答える |
| 専門エージェントが6秒遅れるとき | サブエージェント方式は10秒で応答なし、リモート方式は3秒で切れてエラーか縮退 |
| A2A のタイムアウトが15秒を超えるとき | 接続維持の送信があるため遅延で切れない（手元と Agent Runtime） |
| 実モデルでの比較 | エラーと停止の分類はスタブと同じ。遅延のリモート方式は45秒まで応答なし |
| `user_id` の伝わり方 | 既定では A2A を越えない。メタデータで伝え、受け側で信頼する設定が要る（orchestrator にも） |
| DB 版のタスクストアでの再購読（SQLite と PostgreSQL、2プロセス） | 状態は別のプロセスから読めるが、完了は届かない |
| メモリ版と PostgreSQL 版のタスクストア（手元） | 再起動後と別のプロセスから読めるのは PostgreSQL 版だけ。応答の中央値は0.008秒と0.031秒 |
| Agent Runtime へのデプロイ | マネージドの `A2aAgent` で3つともデプロイでき、A2A で呼べた |
| A2A のリクエストの上限 | 既定で1分あたり10回。専門エージェントがレート制限で拒否されても（HTTP 429）、答えの文字列になるだけ |
| コールドスタートの連鎖 | 3つとも停止した状態の UC-3 は約63〜111秒。専門エージェントは並行して呼ばれる |

事前の想定は各検証で書いた件数を合わせて43件でした。38件が当たり、5件が外れました。処理時間の細かい線引き（0.05秒）をした2件（応答時間の L-1、タスクストアの P-5）は判定から除いています。

| 節 | 内容 | 想定の件数 | 外れ |
| --- | --- | --- | --- |
| 1-2 | 失敗・遅延の波及 | 11 | 2（S-1、S-2） |
| 1-3 | 実モデルでの比較 | 12 | 2（S-1、S-2 のリモート方式） |
| 3-1 | SQLite のタスクストアでの再購読 | 5 | 0 |
| 3-2 | メモリ版と PostgreSQL 版のタスクストアの比較 | 5 | 0 |
| 4-4 | A2A のタイムアウト（Agent Runtime） | 3 | 0 |
| 5-1 | コールドスタートの連鎖 | 4 | 1（C-3） |
| 5-2 | 連鎖の中の呼び出しの順序 | 3 | 0 |
| 合計 | | 43 | 5 |

## 自分の理解
専門エージェントを別プロセスにすると、応答時間は数倍になりますが、0.1秒未満の範囲でした。得られるものは専門エージェントの失敗や遅延を答えの一部が欠けるだけの縮退にできることです。ただし遅延についてはタイムアウトが実際に働く値かを動かして確かめる必要があります。

別プロセスにするコストは応答時間より設定と運用に出ます。`user_id` を伝える設定、認証のトークン、A2A のリクエストの上限、停止後の最初の呼び出しの遅さです。専門エージェントの失敗が HTTP のステータスにもタスクの状態にも出ない場合もあるので、答えの内容で確認する必要があります。

<br>

# 運用上の考慮点
製品やライブラリの仕様に由来することと、今回の構成に依存することに分けます。仕様の側も確かめた版と範囲での話です。

## 製品やライブラリの仕様
- **A2A のリクエストの上限（Google Cloud の Agent Runtime）**: 2026-12-06 に確認した自分のプロジェクトの既定値では、メッセージ送信とストリーミングの POST がそれぞれ1分あたり10回で、プロジェクトとリージョンごとに共有します。呼び出しの間隔を空けるか、上限の引き上げを検討します。
- **コールドスタート（Google Cloud の Agent Runtime）**: 最小インスタンス数0では停止後の最初の呼び出しが遅くなります。[公式ドキュメント](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/optimize-and-scale)は緩和の方法として `min_instances` を増やすことを挙げています。この記事で測った秒数は今回の3エージェントの構成の値です。最小1にした場合の速さは測っておらず、費用がどうなるかも確認していません。
- **15秒を超える A2A のタイムアウト（`sse-starlette` 3.7.1 と a2a-sdk 1.4.0）**: a2a-sdk は間隔を指定せずに `EventSourceResponse` を使うので、15秒ごとの接続維持の送信が入ります。ストリーミングでは15秒を超えるタイムアウトが遅延で切れませんでした。呼び出し全体の期限は別に設けます。リモートの専門エージェントに ADK の `timeout` が効くかは確認していません。
- **再購読と `event_stream`（a2a-sdk 1.4.0）**: `DefaultRequestHandler` に `event_stream` を渡さないと、実行中のタスクの更新は1つのプロセスの中だけで流れます。実装を読んで確認した内容で、公式ドキュメントでは確認していません。渡した構成は確かめていません。
- **`user_id` の伝達（ADK と検証コードの両方）**
  - 仕様の部分: ADK 2.15.1 の A2A サーバーは認証していない利用者名を使いません。
  - 実装の部分: メタデータに `user_id` を載せて受け側で信じる仕組みは、この検証コードの作りです。呼び出し元の申告を信じるので、信頼してよい呼び出し元だけがサーバーに届くようにする必要があります。
- **答えに混ざる呼び出しの失敗（ADK と今回の構成の両方）**
  - 仕様の部分: ADK 2.15.1 の `RemoteA2aAgent` は呼び出しの失敗を例外にせず、エラーの文を持つイベントにします。`AgentTool` で呼ぶと、その文がツールの結果になります。
  - 構成の部分: その結果を答えにどう書くかは orchestrator のモデルと指示しだいです。レート制限のエラー（HTTP 429）などが混ざっていないかをタスクの状態ではなく答えの内容で検査します。

## 今回の構成に依存すること
- **同じプロセスの呼び出しのタイムアウト（設定の選び方に依存）**: この検証では設定していないため、専門エージェントが遅れると呼び出し元の待ち時間の上限まで待たされました。ADK 2.15.1 のエージェントには `timeout` の設定があります。[手元のスタブで確認する](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/node_timeout.py)と、専門エージェントに3秒を設定した呼び出しは3.0秒で `NodeTimeoutError` になりました（[出力](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/02-split-unit/logs/ops_node_timeout.txt)）。このときは一部だけの回答にはならず、質問全体が失敗しました。この確認は事前の想定を書かずに行い、実モデルと Agent Runtime では試していません。
- **モデルの呼び出し回数（専門エージェントの作りに依存）**: 今回の専門エージェントはツールを呼んでから結果を文にするので、1回の依頼でモデルを2回呼びます。遅延の見積もりにはこの回数を掛けます。
- **縮退の明示（orchestrator の作りに依存）**: 専門エージェントを `AgentTool` で呼ぶ今回の構成では、失敗した部分を除いて答えられました。答えられない部分を利用者に伝えることは指示と応答の組み立てで決める必要があります。

:::message
注意: 次のことは確かめていません。

- カスタムコンテナでの A2A の公開
- クラウド（Cloud SQL など）の DB 版のタスクストアの動作と応答時間
- `event_stream` を渡した構成での再購読
- 検証2〜5が実モデルでも同じ結果になるか
- orchestrator も Agent Runtime に置いた構成で A2A のタイムアウトがどう働くか
- コールドスタートの連鎖の時間が 5-1 と 5-2 で大きく違う理由

Gemini Enterprise アプリ（GE App）への登録は個人では用意が難しいため、本記事の検証の対象外です。
:::

<br>

# おわりに
専門エージェントを同じプロセスで呼ぶ場合と A2A で別プロセスにして呼ぶ場合の違いを実際に検証して確認しました。応答時間よりも専門エージェントが失敗や遅延したときの波及の仕方に差が出ました。遅延については A2A のタイムアウトが働く条件も確かめる必要がありました。

次の記事では障害注入を扱います。

<br>
