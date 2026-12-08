---
title: "ADKのエージェントの会話履歴と記憶の挙動について実行して確認する"
emoji: "🧠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "vertexai", "firestore", "ai"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の4日目の記事です。

# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK でエージェントを作って学ぶ中でエージェントが会話の内容をどこに保存し、再起動したあとに何が残るのかを実際に検証して確認しました。

## 検証の背景と目的
エージェントを Google Cloud で動かすと利用がない間はインスタンスが停止し、更新のたびに再デプロイされます。停止や再デプロイでプロセスが入れ替わるため、プロセスのメモリにだけ置いた会話は失われます。ADK では会話履歴や記憶の保存先を差し替えられるので、どれを選ぶかによって停止や再デプロイのあとに会話が残るかどうかが決まります。保存先ごとの挙動を理解するために、次の2点を確認しました。

- 再起動や再デプロイのあとに会話履歴・タスク・記憶が残るか
- 残った記憶を日本語の質問で検索して取り出せるか

2点目を確認する理由は記憶の使われ方にあります。エージェントは利用者の質問に関係する記憶を検索し、見つかったものを答えに使います。記憶が保存されていても検索で出てこなければ、エージェントは答えに使えません。

会話履歴、タスク、記憶といった用語は[前提知識](#前提知識)で説明しています。

## 検証した保存先と選んだ理由
保存先は ADK と a2a-sdk（A2A のサーバーを作るためのライブラリ）が公式に提供している実装から選びました。公式の実装をすべて網羅したわけではなく、手元だけで確認できて費用がかからないものから、Google Cloud 上のマネージドサービスへと順に調べています。次の4つの検証に分けました。

| 検証 | 調べる保存先 | 確認すること |
| --- | --- | --- |
| 検証1 | インメモリ、SQLite | 手元のプロセスを再起動したとき、会話履歴・タスク・記憶が残るか |
| 検証2 | Firestore（エミュレータと実環境） | 外部のデータベースに置くと、再起動後に残るか。日本語の記憶を検索できるか |
| 検証3 | マネージド（Sessions と Memory Bank） | Agent Runtime のインスタンス停止と再デプロイのあとに残るか。日本語の質問で記憶を検索できるか |
| 検証4 | Memory Bank の埋め込みモデル | 検証3で見つかった日本語の検索の問題が埋め込みモデルで変わるか |

```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    sv["検証1・2: A2A サーバー（会話履歴・タスク）と<br>検証スクリプト（記憶）<br>LLM はスタブ"]
    mem[("インメモリ")]
    db[("SQLite")]
    emu[("Firestore エミュレータ")]
    cli["検証3・4: 検証スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    fs[("Firestore")]
    rt["検証3: Agent Runtime<br>単体のエージェント"]
    ss[("Sessions")]
    mb[("Memory Bank")]
    llm["Gemini"]
    mb4[("検証4: Memory Bank<br>モデル違いの2つ")]
  end
  sv --> mem
  sv --> db
  sv --> emu
  sv --> fs
  cli --> rt
  cli --> mb
  rt --> ss
  rt --> mb
  rt --> llm
  cli --> mb4
```

## 事前の想定と検証の進め方
動かす前に結果の想定を書いてコミットしました。想定の1件は1つの操作について、実行前に「こうなるはず」と書いた期待する結果です（たとえば「インメモリで再起動すると、セッションのイベントが消える」）。各検証の表では 1行を1件として想定と結果を並べています。検証したあとで想定と結果を突き合わせます。想定が外れた箇所は理解が足りていなかった点です。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。

## シリーズの構成
本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの1本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| # | 題材 | 確認すること |
| --- | --- | --- |
| 1（本記事） | 状態の置き場所 | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2 | [専門エージェントの分割単位](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-02-split-unit) | 専門エージェントを同じプロセスで呼ぶ場合と、別のプロセスにして呼ぶ場合の違い |
| 3 | [障害注入](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-03-fault-injection) | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4 | [権限の分離とトレース](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-04-permissions-tracing) | 権限をエージェントごとに分ける方法と、1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5 | [RAG と元の文書の更新](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-05-rag) | 検索が外れたり古い版を引いたりしたときの応答と、元の文書を更新したときの反映 |

<br>

# サマリ
検証して確認した結果と理解したことをまとめます。

:::message
セッション、タスク、記憶、埋め込みモデルなどの用語は、[前提知識](#前提知識)で説明しています。
:::

## 再起動のあとに何が残るか
再起動のあとに会話履歴・タスク・記憶が残るかを保存先ごとに並べました。

| 保存先 | 会話履歴（セッション） | タスク | 記憶 |
| --- | --- | --- | --- |
| インメモリ | 消える | 消える | 消える |
| SQLite | 残る | 残る | 検証対象外 |
| Firestore | 残る | 検証対象外 | 残る |
| マネージド（Sessions と Memory Bank） | 残る | 検証対象外 | 残る |

表の補足は次のとおりです。

- 「検証対象外」は ADK または a2a-sdk にその保存先の実装がない、または A2A を使わないため、検証しなかったことを指します。Firestore の検証ではタスクの保存先はインメモリにしました。
- マネージドはインスタンスの停止と起動のあとだけでなく、同じランタイムの再デプロイのあとにも会話履歴と記憶が残りました。
- Firestore の記憶は英語の文で確認した結果です。日本語だけの文は保存されません（検証2）。
- Firestore は手元のエミュレータと実環境の両方で会話履歴の結果が同じでした。
- インメモリは会話履歴が消えてもエラーになりません。再起動前のセッション ID で続きを送ると、履歴のない新しいセッションとして処理されます。

## 日本語の質問で記憶を検索できるか
記憶の検索は保存先ごとに実装が違い、日本語の扱いも違いました。

| 記憶の保存先 | 日本語の質問での検索結果 |
| --- | --- |
| インメモリ | 質問の言葉が保存した文の中にそのままの並びで無いと見つからない |
| Firestore | 何も見つからない（日本語だけの文は保存されない） |
| Memory Bank（既定の埋め込みモデル） | 記憶は返るが、どの記憶も距離が同じで、内容の近い順に並ばない |
| Memory Bank（多言語の埋め込みモデル） | 試した4問は対応する記憶が1位 |

確認した記憶は数件だけです。件数が増えた場合の検索の精度は確かめていません。

## 理解したこと
- 再起動後に会話履歴やタスクが残るかは保存先で決まります。インメモリに置くと再起動のたびに会話を忘れますが、エラーは出ません。
- 記憶は保存できることと検索で見つかることが別です。日本語では保存されない、検索で見つからない、距離で区別されないという形で、保存先ごとに別の問題が出ました。使う言語の文で複数の記憶を入れて確かめる必要があります。
- Memory Bank の記憶は会話の内容から生成されます。Agent Runtime のサービスアカウントに必要な権限が足りないと一部の文でバックグラウンドの生成が失敗し、API は成功を返すのに記憶にならない文が出ました。権限を足すと4文とも記憶になり、再起動後も再デプロイ後も同じ4件が残りました（検証3）。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は LLM を使って問い合わせに答えるエージェントを Python などで書くためのフレームワークです。この記事には次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| セッション | 利用者とエージェントの1つの会話。セッション ID で区別する |
| イベント | セッションに記録される、発話や応答などの1件ずつの記録。会話履歴はこのイベントの並び |
| タスク | A2A でエージェントに依頼した1件の処理と、その状態。依頼を受けた A2A サーバーがタスクストアに保存する |
| 記憶（Memory） | 別の会話で使うために、利用者ごとに保存しておく情報 |
| `user_id` | 利用者を区別する ID |
| `app_name` | エージェント（アプリケーション）を区別する名前 |
| A2A | エージェント同士が通信するためのプロトコル |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動き、リクエストを受けるとそのエージェントが答える。リクエストを別のエージェントへ中継する役ではない |
| 埋め込みモデル | 文章を数値の列に変換するモデル。文章どうしの数値の距離で、内容の近さを測る |
| Agent Runtime | ADK などで作ったエージェントをホスト、デプロイ、スケールするための、Google Cloud のフルマネージドの実行環境。インスタンス数の最小を0にすると、利用がないときはインスタンスが0台になる |

## 会話履歴と記憶の違い
会話履歴はセッション ID を指定して読み出します。同じ会話を続けるだけならこれで足り、検索は要りません。

記憶は別の会話の内容を使うためのものです。たとえば月曜の会話で「領収書は会社名の宛名でもらうようにしている」と伝え、木曜に新しい会話で「レシートの名義はどうしていたか」と質問する場面です。木曜のセッションに月曜の発言は入っていません。そこで、利用者ごとに記憶をためておき、今の質問に関係するものを検索して取り出します。

## 再起動と再デプロイ
再起動はエージェントを動かしているプロセスが止まり、新しいプロセスが起動し直されることです。手元では A2A サーバーのプロセスを止めて同じ設定で起動し直しました。Agent Runtime では最後の問い合わせから約15分でインスタンスが停止し、次の問い合わせで新しいインスタンスが起動します。

再デプロイは同じランタイムのエージェントのコードを更新して、入れ替えることです。

## 保存先の種類
ADK ではセッション、記憶、タスクをそれぞれ別のクラスが保存します。保存先を変えるには使うクラスを差し替えます。次の表は保存先ごとの特徴と使ったクラスです。

| 保存先 | 特徴 | セッション | タスク | 記憶 |
| --- | --- | --- | --- | --- |
| インメモリ | 実行中のプロセスのメモリに置く。プロセスが終了すると消える | `InMemorySessionService` | `InMemoryTaskStore` | `InMemoryMemoryService` |
| SQLite | 手元のファイルにあるデータベース | `DatabaseSessionService` | `DatabaseTaskStore` | 実装なし |
| Firestore | Google Cloud のドキュメントデータベース。手元ではエミュレータを使い、Google Cloud 上のものをこの記事では「実環境」と呼ぶ | `FirestoreSessionService` | 実装なし | `FirestoreMemoryService` |
| マネージド | Google Cloud が管理する、セッションの保存サービス（Sessions）と記憶の保存サービス（Memory Bank） | `VertexAiSessionService` | 検証対象外（A2A を使わない） | `VertexAiMemoryBankService` |

タスクの保存先には Firestore 版の公式実装が見当たらなかったので、SQLite で確かめています。

<br>

# 検証の準備
## 環境
- 検証1・2: `google-adk` 2.15.1、`a2a-sdk` 1.4.0
- 検証3: `google-adk` 2.14.1、Gemini 3.5 Flash-Lite
- 検証4: Terraform（`google-beta` プロバイダー 7.x）

## 題材
題材は架空の経費精算の問い合わせです。検証1と2では経費精算の規程を答える専門エージェント1つを A2A のリクエストで呼べる HTTP サーバー（A2A サーバー）にして、手元のプロセスで動かしました。検証3では時刻を答えるだけの単体のエージェントを Agent Runtime にデプロイしました。

## 検証の範囲と実行場所
| 検証 | 保存先 | 実行場所 | LLM |
| --- | --- | --- | --- |
| 検証1 | インメモリ、SQLite | 手元（ローカル）のプロセス | 呼ばない（スタブ） |
| 検証2 | Firestore | 手元（Firestore エミュレータ）と Google Cloud（Firestore） | 呼ばない（スタブ） |
| 検証3 | マネージド | Google Cloud（Agent Runtime） | 呼ぶ（Gemini 3.5 Flash-Lite） |
| 検証4 | Memory Bank の埋め込みモデル | Google Cloud（Memory Bank） | 呼ばない |

「LLM」の列は検証の中で LLM を呼ぶかどうかを表します。検証1と2は保存先が会話履歴や記憶をどう扱うかだけを見たいので、LLM の代わりに決まった応答を返すスタブを使い、LLM の応答の揺れが結果に混ざらないようにしました。検証4は記憶を直接登録して検索するだけなので、LLM を使いません。検証3は Agent Runtime に置いた実際のエージェントに質問して答えさせるため、Gemini を呼びます。

:::details 作成したクラウドのリソース
- 実環境の Firestore: Terraform で `(default)` データベースを `us-central1` に作り、検証の後に削除しました。
- Agent Runtime: リージョンは `us-central1`、インスタンス数は最小0・最大1にしました。検証の後に削除しています。
- 検証3のランタイム: サービスアカウントを指定してデプロイしました。付けたロールは `roles/aiplatform.user`、`roles/cloudtrace.agent`、`roles/logging.logWriter`、`roles/monitoring.metricWriter`、`roles/serviceusage.serviceUsageConsumer` です。3-3 で、このロールに不足していた6つの権限を足します。検証の後に、ランタイムを削除しました。
- 検証4: コードを持たない Agent Engine（Agent Runtime のリソース）を Terraform で2つ作り、検証の後に削除しました。
:::

## エージェントに記憶させた文と検索の質問
どの検証でも次の文を記憶させました。

> 大阪出張のとき、宿泊先の領収書は会社名の宛名でもらうようにしている

検索の質問は2種類です。

- 文と共通の言葉を使う質問: 「領収書の宛名」
- 共通の言葉がない言い換えの質問: 「レシートの名義はどうしていたか」

検証3と4では領収書の文と無関係な次の3文も記憶させ、複数の記憶があるときに目的の記憶が選ばれるかを見ました。

- 昼食は辛いものが苦手なので、いつもうどんを選んでいる
- 定例会議は毎週火曜の午後に、小さい会議室を予約している
- 通勤には自転車を使っていて、雨の日だけバスに乗る

## 設定と名前の一覧
この記事のコマンドとコードに出る名前です。「定義元」が「検証コード」のものは検証用リポジトリが独自に定義した設定で、ADK の設定ではありません。

| 名前 | 定義元 | 意味 |
| --- | --- | --- |
| `SESSION_BACKEND` | 検証コード | セッションの保存先の切り替え（`memory`、`sqlite`、`firestore`、検証3では `managed`） |
| `TASK_STORE` | 検証コード | タスクの保存先の切り替え（`memory`、`sqlite`） |
| `MEMORY_BACKEND` | 検証コード | 記憶の保存先の切り替え（`memory`、`firestore`、検証3では `memory_bank`） |
| `FIRESTORE_EMULATOR_HOST` | Google Cloud のクライアントライブラリ | 指定すると、実環境の代わりに手元のエミュレータに接続する |
| `GOOGLE_CLOUD_PROJECT` | Google Cloud | 使うプロジェクト |
| `TF_VAR_project_id` | Terraform | Terraform の変数 `project_id` を環境変数で渡す |
| `experiments.*`、`deploy.cli` | 検証コード | 検証の実行と、デプロイ・削除のコマンド |
| `contextId` | A2A | 会話を区別する ID。この検証のサーバーではセッション ID になる |
| `AdkApp` | Google Cloud の SDK | ADK のエージェントを Agent Runtime で動かすためのクラス |
| `PreloadMemoryTool` | ADK | モデルを呼ぶ前に記憶を検索して、モデルに渡すツール |
| `async_add_session_to_memory` | `AdkApp` | セッションの内容から記憶を生成させる呼び出し |
| `top_k` | Memory Bank の API | 検索で返す記憶の最大件数 |
| Terraform | HashiCorp | クラウドのリソースをファイルに書いて作成・削除するツール |

## 結果の記録
各検証の結果は JSON で保存し、本文にはその抜粋を表と折りたたみで載せています。折りたたみの出力の元は[`logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/README.md) にまとめました。出力の中の `<PROJECT>` と `<ID>` は、プロジェクトやリソースの ID を置き換えたものです。実行の手順は検証用リポジトリの `articles/01-base-and-state/README.md` にあります。

<br>

# 検証1 インメモリと SQLite
## 検証の目的
A2A サーバーを再起動したとき、会話履歴とタスクが残るかをインメモリと SQLite で比べます。インメモリでは履歴が消えたときに利用者へ何が返るかも確認します。

## 1-1 再起動後の会話履歴とタスク
### 手順
```mermaid
flowchart LR
  c["検証スクリプト"] -->|A2A リクエスト| sv
  subgraph local["手元（ローカル）"]
    c
    subgraph sv["A2A サーバーのプロセス（再起動する）"]
      ag["専門エージェント<br>LLM はスタブ"]
      mem[("インメモリ<br>セッションとタスク")]
    end
    db[("SQLite のファイル<br>セッションとタスク")]
  end
  ag -->|設定が memory| mem
  ag -->|設定が sqlite| db
```

1. 保存先の設定（セッションとタスクの保存先）を指定して、A2A サーバーを起動します。
2. 「宿泊費の上限を教えて」を送ります。セッションとタスクが作られます。
3. セッションのイベント数と、タスクを取得できるかを記録します。
4. サーバーのプロセスを止めて、同じ設定で起動し直します。
5. もう一度、イベント数とタスクの取得を記録します。
6. 同じ会話（`contextId`）で「交通費の規程も教えて」を送り、エラーの有無とイベント数を記録します。

:::details 実行したコマンド
ファイル: [`restart.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/restart.py)、[`state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/state.py)、[`main.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/server/main.py)

```bash
cd shared/expense
uv run python -m experiments.restart run
uv run python -m experiments.restart report
```
:::

### 結果
事前の想定6件はすべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| R-1 | インメモリで再起動し、セッションのイベントが残るか | 消える | 消える（4件から0件） |
| R-2 | SQLite で再起動し、セッションのイベントが残るか | 残る | 残る（4件のまま） |
| R-3 | インメモリで再起動し、タスクを ID で取得できるか | 取得できない | 取得できない |
| R-4 | SQLite で再起動し、タスクを ID で取得できるか | 取得できる | 取得できる |
| R-5 | インメモリで、再起動前の `contextId` のまま続きを送るとエラーになるか | エラーにならず、履歴のない新しいセッションになる | エラーにならず、イベントは4件（履歴は引き継がれない） |
| R-6 | SQLite で、再起動前の `contextId` のまま続きを送ると、履歴が引き継がれるか | 引き継がれる | 引き継がれた（8件） |

:::details 結果の値（抜粋）
| 保存先 | 時点 | イベント数 | タスクの取得 | エラー |
| --- | --- | --- | --- | --- |
| インメモリ | 再起動前 | 4 | 取得できる | |
| インメモリ | 再起動後 | 0 | 取得できない | |
| インメモリ | 続きを送った後 | 4 | | なし |
| SQLite | 再起動前 | 4 | 取得できる | |
| SQLite | 再起動後 | 4 | 取得できる | |
| SQLite | 続きを送った後 | 8 | | なし |
:::

:::details 実行の出力（抜粋）
元のファイル: [`1-1_restart.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/1-1_restart.json)

`judged` は想定の項目ごとの判定です。`lost` は消える、`kept` は残る、`no_error_history_empty` はエラーにならず履歴のない状態で始まる、`history_continues` は前の履歴に続けて記録される、を表します。
```json
{
 "memory": {
  "observed": {
   "before": {
    "events": 4,
    "task_found": true
   },
   "after_restart": {
    "events": 0,
    "task_found": false
   },
   "follow_up": {
    "error": false,
    "events": 4
   }
  },
  "judged": {
   "R-1": "lost",
   "R-3": "lost",
   "R-5": "no_error_history_empty"
  }
 },
 "sqlite": {
  "observed": {
   "before": {
    "events": 4,
    "task_found": true
   },
   "after_restart": {
    "events": 4,
    "task_found": true
   },
   "follow_up": {
    "error": false,
    "events": 8
   }
  },
  "judged": {
   "R-2": "kept",
   "R-4": "kept",
   "R-6": "history_continues"
  }
 }
}
```
:::

### 分かったこと
インメモリでは再起動前の会話の ID で続きを送ってもエラーになりません。サーバーは履歴のない新しいセッションとして処理し、続きを送った後のイベント数は4件でした。応答のエラーからは履歴が消えたことが分かりません。SQLite では再起動後も4件が残り、続きを送ると8件になりました。

## 1-2 インメモリの記憶の検索
### 手順
```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    q["1つのプロセス<br>M-1 から M-5"] --> m0[("InMemoryMemoryService")]
    w["P-1: 書き込む<br>プロセス"] --> m1[("InMemoryMemoryService")]
    w -.->|終了後に起動| r["P-1: 検索する<br>プロセス"]
    r --> m2[("InMemoryMemoryService<br>起動時は空")]
  end
```

`InMemoryMemoryService` に記憶を1件書き込み、次の6つの条件で検索しました。事前の想定は6件で結果は「結果」の表に示します。

- M-1: 「領収書の宛名」で検索する
- M-2: 言い換えで検索する
- M-3: 別の `user_id` で検索する
- M-4: 別のエージェント（`app_name`）から検索する
- M-5: サービスを作り直して検索する
- P-1: 英語の文を書き込んだプロセスを終了し、別のプロセスから検索する

M-2 から M-5 の「見つからない」は、同じ利用者の M-1 でも見つからなかったため、それだけでは分離や消失を確かめたことになりません。そこで、想定なしの対照として英語の文でも M-1 から M-5 と同じ検索をしました（P-1 は英語の文での確認です）。

:::details 実行したコマンド
ファイル: [`memory_ops.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/memory_ops.py)、[`persistence.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/persistence.py)、[`state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/state.py)

```bash
cd shared/expense
uv run python -m experiments.memory_ops run
uv run python -m experiments.memory_ops report
```
:::

### 結果
事前の想定6件のうち、外れたのは M-1 の1件です。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| M-1 | 「領収書の宛名」で検索 | 見つかる | 見つからない（外れ） |
| M-2 | 言い換えで検索 | 見つからない | 見つからない |
| M-3 | 別の `user_id` で検索 | 見つからない | 見つからない |
| M-4 | 別のエージェント（`app_name`）から検索 | 見つからない | 見つからない |
| M-5 | サービスを作り直して検索 | 見つからない | 見つからない |
| P-1 | 英語の文を書き込んだプロセスを終了し、別のプロセスから検索 | 見つからない | 見つからない |

想定なしの対照として、M-1 から M-5 と同じ操作を英語の文と、日本語の文の1つの塊で行いました。M-1 の検索の言葉だけが条件ごとに違います（英語は「receipt addressed」、日本語の塊は「宿泊先の領収書は会社名の宛名でもらうようにしている」）。

| 記憶の文と検索の言葉 | M-1 | M-2 | M-3 | M-4 | M-5 |
| --- | --- | --- | --- | --- | --- |
| 英語の文 | 見つかる | 見つからない | 見つからない | 見つからない | 見つからない |
| 日本語の文を区切られた1つの塊で検索 | 見つかる | 見つからない | 見つからない | 見つからない | 見つからない |

英語の文では同じ利用者と同じエージェントで見つかり、別の利用者、別のエージェント、サービスの作り直し後では見つかりませんでした。日本語の文も区切られた1つの塊をそのまま検索すると見つかりました。

:::details 実行の出力（抜粋）
元のファイル: [`1-2_memory_ops.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/1-2_memory_ops.json)、[`1-2_persistence_memory.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/1-2_persistence_memory.json)

`found` は見つかる、`not_found` は見つからない、を表します。`en` は英語の文、`ja_exact_run` は日本語の文の1つの塊での検索です。`P-1` の `found` は見つかった記憶の数です。
```json
{
 "observed": {
  "M-1": "not_found",
  "M-2": "not_found",
  "M-3": "not_found",
  "M-4": "not_found",
  "M-5": "not_found"
 },
 "controls": {
  "en": {
   "M-1": "found",
   "M-2": "not_found",
   "M-3": "not_found",
   "M-4": "not_found",
   "M-5": "not_found"
  },
  "ja_exact_run": {
   "M-1": "found",
   "M-2": "not_found",
   "M-3": "not_found",
   "M-4": "not_found",
   "M-5": "not_found"
  }
 },
 "P-1": {
  "en": {
   "write": {
    "written": true
   },
   "search_after_restart": {
    "found": 0
   }
  },
  "ja": {
   "write": {
    "written": true
   },
   "search_after_restart": {
    "found": 0
   }
  }
 }
}
```
:::

### 分かったこと
`InMemoryMemoryService` は、意味ではなく文字の一致で検索します（`google-adk` 2.15.1 の[ソース](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/memory/in_memory_memory_service.py)）。文と質問を正規表現の `\w+` で語に区切るため、日本語は読点や句点で区切られた塊が1つの語になります。日本語の語は保存した文の中にその並びのまま含まれていれば一致します。「領収書の宛名」は保存した文では「領収書は会社名の宛名」となっていてこの並びが無いので、見つかりません。「領収書」や「宛名」だけなら見つかります。英字と日本語が混ざった塊は英字の部分も別の語になります。

:::details 実行の出力（抜粋）
元のファイル: [`1-2_partial_query.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/1-2_partial_query.txt)、コード: [`partial_query.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/partial_query.py)

```text
google-adk 2.15.1
領収書の宛名 not_found
領収書 found
宛名 found
会社名の宛名 found
レシートの名義はどうしていたか not_found
```

`found` は見つかる、`not_found` は見つからない、を表します。
:::

記憶はプロセスのメモリにあるので、書き込んだプロセスが終了すると使えません。

<br>

# 検証2 Firestore
## 検証の目的
Firestore をセッションと記憶の保存先にしたとき、再起動後に残るかを確認します。手元のエミュレータと実環境で結果が同じかも見ます。日本語の記憶が検索で見つからない場合は英語の文と比べて原因を切り分けます。

## 2-1 再起動後の会話履歴
### 手順
```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    c["検証スクリプト"] -->|A2A リクエスト| sv
    subgraph sv["A2A サーバーのプロセス（再起動する）"]
      ag["専門エージェント<br>LLM はスタブ"]
      ts[("タスク: インメモリ")]
    end
    emu[("Firestore エミュレータ<br>セッション")]
  end
  subgraph gcp["Google Cloud"]
    fs[("Firestore（実環境）<br>セッション")]
  end
  ag -->|エミュレータで検証| emu
  ag -->|実環境で検証| fs
```

検証1の再起動の手順でセッションの保存先だけを Firestore にしました。タスクの保存先は Firestore の実装がないため、インメモリのままです。手元のエミュレータと、Google Cloud 上の実環境の Firestore の両方で検証しました。事前の想定は4件です（記憶の検索に関する想定は 2-2 に書きます）。

:::details 実行したコマンド
ファイル: [`firestore_ops.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/firestore_ops.py)、[`persistence.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/persistence.py)、[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/infra-firestore/main.tf)

```bash
# エミュレータを起動する
docker run -d --rm --name fs-emu -p 8686:8686 \
  gcr.io/google.com/cloudsdktool/google-cloud-cli:emulators \
  gcloud emulators firestore start --host-port=0.0.0.0:8686

cd shared/expense
export FIRESTORE_EMULATOR_HOST=localhost:8686
uv run python -m experiments.firestore_ops run
uv run python -m experiments.firestore_ops report

# 実環境（データベースを Terraform で作り、検証した後に削除する）
export TF_VAR_project_id=<PROJECT_ID>
terraform -chdir=../../articles/01-base-and-state/infra-firestore apply
GOOGLE_CLOUD_PROJECT=$TF_VAR_project_id \
  uv run python ../../articles/01-base-and-state/persistence.py firestore-real
terraform -chdir=../../articles/01-base-and-state/infra-firestore destroy
```
:::

### 結果
事前の想定4件はすべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| F-1 | エミュレータで再起動し、セッションのイベントが残るか | 残る | 残る（4件） |
| F-2 | エミュレータで、同じ `contextId` で続きを送る | 履歴が引き継がれる | 引き継がれた（8件） |
| P-3 | 実環境で再起動し、セッションのイベントが残るか | 残る | 残る（4件） |
| P-4 | 実環境で、同じ `contextId` で続きを送る | 履歴が引き継がれる | 引き継がれた（8件） |

タスクはインメモリに置いたので再起動で消えています。

:::details 結果の値（実環境、抜粋）
| 時点 | イベント数 | タスクの取得 | エラー |
| --- | --- | --- | --- |
| 再起動前 | 4 | 取得できる | |
| 再起動後 | 4 | 取得できない | |
| 続きを送った後 | 8 | | なし |
:::

:::details 実行の出力（抜粋）
元のファイル: [`2_firestore_emulator.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/2_firestore_emulator.json)、[`2_persistence_firestore_real.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/2_persistence_firestore_real.json)

`events` はセッションのイベント数、`task_found` はタスクを取得できたか、`follow_up` は続きを送った後です。
```json
{
 "エミュレータ": {
  "before": {
   "events": 4,
   "task_found": true
  },
  "after_restart": {
   "events": 4,
   "task_found": false
  },
  "follow_up": {
   "error": false,
   "events": 8
  }
 },
 "実環境": {
  "before": {
   "events": 4,
   "task_found": true
  },
  "after_restart": {
   "events": 4,
   "task_found": false
  },
  "follow_up": {
   "error": false,
   "events": 8
  }
 }
}
```
:::

### 分かったこと
Firestore にセッションを置くと再起動後もイベントが残り、続きを送ると履歴が引き継がれました。手元のエミュレータと実環境で、結果は同じでした。

## 2-2 Firestore の記憶の検索
### 手順
```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    m["M-1 から M-5 の<br>書き込みと検索"]
    a["書き込むプロセス<br>書いたら終了"]
    b["後で起動する<br>検索プロセス"]
    emu[("Firestore エミュレータ")]
  end
  subgraph gcp["Google Cloud"]
    fs[("Firestore（実環境）")]
  end
  m --> emu
  a --> emu
  b --> emu
  a --> fs
  b --> fs
```

次の2つを確認しました。事前の想定は8件です。

1. エミュレータで検証1-2と同じ5つの条件（M-1 から M-5）で、日本語の記憶を検索します。
2. 英語の文と日本語の文をそれぞれ1つのプロセスで書き込み、そのプロセスを終了します。その後で起動した別のプロセスから検索し、見つかった記憶の数と保存先の文書の数を数えます。英語の文を使うのは日本語で見つからない原因が保存されていないことなのか、検索で一致しないことなのかを切り分けるためです。

### 結果
8件の想定はすべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| M-1 | 「領収書の宛名」で検索 | 見つからない | 見つからない |
| M-2 | 言い換えで検索 | 見つからない | 見つからない |
| M-3 | 別の `user_id` で検索 | 見つからない | 見つからない |
| M-4 | 別のエージェント（`app_name`）から検索 | 見つからない | 見つからない |
| M-5 | サービスを作り直して検索 | 見つからない | 見つからない |
| P-2 | エミュレータで英語の文を書き込み、別のプロセスから検索 | 見つかる | 見つかった（1件） |
| P-5 | 実環境で英語の文を書き込み、別のプロセスから検索 | 見つかる | 見つかった（1件） |
| P-6 | 実環境で日本語の文を書き込み、保存先の文書を数える | 保存されない | 0件 |

日本語では何を検索しても見つかりませんでした。保存先の文書を数えると英語の文は1件、日本語の文は0件でした。エミュレータと実環境で結果は同じです。

:::details 結果の値（実環境、抜粋）
| 記憶の文 | 書き込み | 別プロセスからの検索で見つかった数 | 保存先の文書の数 |
| --- | --- | --- | --- |
| 英語 | 成功 | 1 | 1 |
| 日本語 | 成功 | 0 | 0 |
:::

想定なしの対照として、検証1-2と同じ5つの操作を英語の文と日本語の文の1つの塊で行いました（エミュレータ）。

| 記憶の文と検索の言葉 | M-1 | M-2 | M-3 | M-4 | M-5 |
| --- | --- | --- | --- | --- | --- |
| 英語の文 | 見つかる | 見つからない | 見つからない | 見つからない | 見つかる |
| 日本語の文を区切られた1つの塊で検索 | 見つからない | 見つからない | 見つからない | 見つからない | 見つからない |

英語の文はサービスを作り直した後（M-5）も保存先にデータが残っているので見つかります。別の利用者と別のエージェントからは見つかりません。日本語の文は塊を指定しても見つかりません。検索に複合インデックスは要りませんでした。

:::details 実行の出力（抜粋）
元のファイル: [`2_firestore_emulator.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/2_firestore_emulator.json)、[`2_persistence_firestore_emulator.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/2_persistence_firestore_emulator.json)、[`2_persistence_firestore_real.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/2_persistence_firestore_real.json)

`found` / `not_found` は、見つかる / 見つからない、です。`documents` は保存先の文書の数です。
```json
{
 "エミュレータの M-1 から M-5": {
  "M-1": "not_found",
  "M-2": "not_found",
  "M-3": "not_found",
  "M-4": "not_found",
  "M-5": "not_found"
 },
 "対照": {
  "en": {
   "M-1": "found",
   "M-2": "not_found",
   "M-3": "not_found",
   "M-4": "not_found",
   "M-5": "found"
  },
  "ja_exact_run": {
   "M-1": "not_found",
   "M-2": "not_found",
   "M-3": "not_found",
   "M-4": "not_found",
   "M-5": "not_found"
  }
 },
 "実環境の別プロセスからの検索": {
  "en": {
   "write": {
    "written": true
   },
   "search_after_restart": {
    "found": 1,
    "documents": 1
   }
  },
  "ja": {
   "write": {
    "written": true
   },
   "search_after_restart": {
    "found": 0,
    "documents": 0
   }
  }
 }
}
```
:::

### 分かったこと
日本語が保存されなかった理由は実装にありました。結果を見たあとに `FirestoreMemoryService`（`google-adk` 2.15.1）の[ソース](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/integrations/firestore/firestore_memory_service.py)を読むとキーワードを次のように抜き出しています。

```python
words = re.findall(r"[A-Za-z]+", text.lower())
```

英字だけが対象でキーワードが1つもない文は保存されません。日本語だけの文は記憶に残らないことになります。ソースのコメントにはキーワードから除く語（stop words）の既定が「英語の一般的なリスト」と書かれています。これはこのクラスの実装上の動作です。

:::message
補足: 公式ドキュメントでは英字以外の文がどう扱われるかの記載を確認できませんでした。英語の文で使う前提の作りだと考えていますが、設計意図は確認していません。
:::

<br>

# 検証3 マネージドの Sessions と Memory Bank
## 検証の目的
Agent Runtime にマネージドの Sessions と Memory Bank を使うエージェントをデプロイし、インスタンスの停止と起動、再デプロイのあとに会話履歴と記憶が残るかを確認します。残った記憶を日本語の質問で取り出せるかも確認します。

```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    c["検証スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    subgraph rt["Agent Runtime（停止と起動、再デプロイをする）"]
      ag["単体のエージェント<br>PreloadMemoryTool"]
    end
    ss[("Sessions")]
    mb[("Memory Bank")]
    llm["Gemini 3.5 Flash-Lite"]
  end
  c -->|質問、セッション操作、記憶の生成| ag
  c -->|記憶の一覧と距離の取得| mb
  ag --> ss
  ag --> mb
  ag --> llm
```

## 3-1 デプロイの設定
`SESSION_BACKEND` と `MEMORY_BACKEND` は、この検証用のエージェントに用意した環境変数で、ADK の設定ではありません（[`config.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/sample_agent/config.py)、[`adk.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/server/adk.py)）。`SESSION_BACKEND` は `memory` ならセッションと記憶をインメモリに差し替え、`managed` なら ADK のエージェントを Agent Runtime で動かすための Google Cloud の SDK のクラス `AdkApp` の既定（Sessions と Memory Bank）に任せます。`MEMORY_BACKEND` を `memory_bank` にすると、エージェントに記憶を読むツールが追加されます。再起動や再デプロイのあとに残る構成を調べるため、`managed` と `memory_bank` を指定してデプロイしました。起動ログで、`VertexAiSessionService` と `VertexAiMemoryBankService` が使われていることを確認しています。

:::details 起動ログ（抜粋）
```text
INFO sample_agent.server: session_service: VertexAiSessionService
INFO sample_agent.server: memory_service: VertexAiMemoryBankService
INFO sample_agent.server: ADK app is ready
INFO:     Application startup complete.
```

元のファイル: [`3_runtime_start_stop.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3_runtime_start_stop.txt)
:::

エージェントには ADK の `PreloadMemoryTool` を追加しました。このツールはモデルを呼ぶ前に利用者の発言で記憶を検索します。記憶の生成は次の API を呼んだときだけ行いました。

:::details 記憶の生成と検索の呼び出し
ファイル: [`cloud_state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/cloud_state.py)

```python
# 会話を終えたセッションから記憶を生成する
full = agent.get_session(user_id=user_id, session_id=session_id)
await agent.async_add_session_to_memory(session=full)

# 記憶を検索する
await agent.async_search_memory(user_id=user_id, query="レシートの名義はどうしていたか")

# 距離を確認するために Memory Bank の API でも検索する
client.memory_banks.memories.retrieve(
    name=runtime_name,
    scope={"app_name": runtime_id, "user_id": user_id},
    similarity_search_params={"search_query": query, "top_k": 10},
)
```
:::

## 3-2 再起動と再デプロイのあとの会話履歴
### 手順
1. エージェントをデプロイし、セッションを作って「合言葉は青いクジラ」と伝えます。
2. 何も送らずに待ち、インスタンスが停止して、次の問い合わせで起動するのを待ちます。最後の問い合わせから約15分で停止しました（停止と起動はログで確認しました）。
3. 同じセッションを取得し、合言葉を質問します。別の `user_id` からも取得を試します。
4. 同じランタイムを再デプロイし、同じセッションを取得します。

:::details 実行したコマンド
ファイル: [`cloud_state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/cloud_state.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/cli.py)

```bash
cd agents/sample_agent
export MEMORY_BACKEND=memory_bank       # .env は SESSION_BACKEND=managed
S=../../articles/01-base-and-state/cloud_state.py
uv run python -m deploy.cli deploy
uv run python $S seed                   # セッションを作り、合言葉を伝える
# 15〜20分、何も送らずに待つ
uv run python $S after-restart          # 再起動後の取得と、合言葉の質問
uv run python -m deploy.cli deploy      # 再デプロイ
uv run python $S after-redeploy         # 再デプロイ後の取得
uv run python -m deploy.cli delete
```
:::

### 結果
会話履歴に関する事前の想定4件はすべて結果と一致しました。言い換え検索の想定1件は 3-4 で扱います。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| C-1 | 再起動後にセッションを取得 | 残る | 残る（2件） |
| C-2 | 同じセッションで合言葉を質問 | 答える | 答える |
| C-3 | 別の `user_id` でセッションを取得 | できない | できない（そのセッションはこの利用者のものではない、というエラー。種類は `FAILED_PRECONDITION`） |
| C-4 | 再デプロイ後にセッションを取得 | 残る | 残る（4件） |

件数が2件から4件に増えたのは合言葉の質問と応答が追加されたためです。

:::message
注意: 再デプロイは同じランタイムのコードの更新です。ランタイムを削除して作り直した場合に、セッションが残るかは検証していません。
:::

:::details 結果の値（抜粋）
| 操作 | イベント数 | 備考 |
| --- | --- | --- |
| 再起動後にセッションを取得 | 2 | セッションは返る |
| 合言葉を質問した後 | 4 | 答えは「青いクジラ」 |
| 別の `user_id` でセッションを取得 | | `FAILED_PRECONDITION`（`Session ... does not belong to user`） |
| 再デプロイ後にセッションを取得 | 4 | セッションは返る |
:::

:::details 実行の出力（抜粋）
元のファイル: [`3_cloud_state.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3_cloud_state.json)

```text
{
 "before": {
  "events": 2,
  "session_returned": true
 },
 "after_restart": {
  "at": "2026-12-06T13:39:32+00:00",
  "events": 2,
  "session_returned": true,
  "answer": "青いクジラ",
  "after_answer": {
   "events": 4,
   "session_returned": true
  }
 },
 "after_redeploy": {
  "at": "2026-12-06T13:42:46+00:00",
  "events": 4,
  "session_returned": true
 }
}

// 別の user_id で取得したときのエラー（一部）
Error Details: {"detail":"Session <ID> does not belong to user u-other.
```
:::

### 分かったこと
マネージドの Sessions に置いたセッションは、インスタンスの停止と起動の後も再デプロイの後も残りました。セッションは `user_id` と対で管理され、別の `user_id` からは取得できません。

## 3-3 再起動と再デプロイのあとの記憶
### 手順
1. 領収書の文を含む4つの文を1文ずつ別のセッションとして記憶に生成させます。
2. 記憶の数が変わらなくなるまで30秒おきに一覧を取得します。
3. 何も送らずに約15分待ち、インスタンスが停止したことをログで確認します。
4. 再起動後に記憶を作った利用者の記憶を一覧で取得し、新しいセッションで言い換えの質問をします。
5. 同じランタイムを再デプロイし、4と同じ確認をします。

事前の想定は3件です（P-7 から P-9）。結果は「権限を足したあとの結果」の表に示します。

:::details 実行したコマンド
ファイル: [`cloud_state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/cloud_state.py)

```bash
uv run python $S memory                    # 4文から記憶を生成する
uv run python $S memories-before           # 一覧を取得する（数が変わらなくなるまで繰り返す）
# 15〜20分、何も送らずに待つ
uv run python $S after-restart             # セッションの取得と、合言葉の質問
uv run python $S memories-after-restart    # 再起動の後
uv run python -m deploy.cli deploy         # 再デプロイ
uv run python $S after-redeploy
uv run python $S memories-after-redeploy   # 再デプロイの後
```
:::

### 想定どおりに進まなかった点: 記憶の生成が失敗する
手順1で書き込みの API は成功しているのに記憶にならない文が出ることがありました。あるデプロイでは領収書の文と定例会議の文が記憶にならず、生成されたのは昼食と通勤の2件だけでした。最後の文を書き込んでから約80秒後の一覧でも、2件のままでした。

ランタイムのログには記憶にならなかった文の時刻に次のエラーが出ていました（プロジェクト番号は伏せています）。

```text
ERROR google_adk...vertex_ai_memory_bank_service: Background ingest_events task failed: 403 PERMISSION_DENIED.
  Permission 'aiplatform.memories.generate' denied on resource 'projects/<PROJECT_NUMBER>/locations/us-central1/reasoningEngines/<RUNTIME_ID>'
```

:::details 実行の出力（抜粋）
元のファイル: [`3-3_failed_generation.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_failed_generation.json)、[`3-3_failed_generation_log.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_failed_generation_log.txt)

```text
{
 "書き込んだ文と時刻（UTC）": [
  {
   "text": "大阪出張のとき、宿泊先の領収書は会社名の宛名でもらうようにしている",
   "added_at": "2026-12-06T12:50:05+00:00"
  },
  {
   "text": "大阪出張のとき、宿泊先の領収書は会社名の宛名でもらうようにしている",
   "added_at": "2026-12-06T12:50:47+00:00"
  },
  {
   "text": "昼食は辛いものが苦手なので、いつもうどんを選んでいる",
   "added_at": "2026-12-06T12:50:50+00:00"
  },
  {
   "text": "定例会議は毎週火曜の午後に、小さい会議室を予約している",
   "added_at": "2026-12-06T12:50:54+00:00"
  },
  {
   "text": "通勤には自転車を使っていて、雨の日だけバスに乗る",
   "added_at": "2026-12-06T12:50:57+00:00"
  }
 ],
 "記憶の一覧": [
  "私は辛い食べ物が苦手で、昼食にはいつもうどんを選んでいます。",
  "私は通勤に自転車を使っており、雨の日だけバスを利用している。"
 ],
 "一覧の時刻": "2026-12-06T12:52:19+00:00"
}

# ランタイムのログから該当の行だけを取り出した。時刻は UTC。権限エラーの行は、権限名の部分だけにした。
12:49:19Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessionEvents.append' denied
12:50:05Z Background ingest_events task failed: 403 PERMISSION_DENIED. Permission 'aiplatform.memories.generate' denied
12:50:09Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessions.get' denied
12:50:47Z Background ingest_events task failed: 403 PERMISSION_DENIED. Permission 'aiplatform.memories.generate' denied
12:50:54Z Background ingest_events task failed: 403 PERMISSION_DENIED. Permission 'aiplatform.memories.generate' denied
12:51:11Z 403 PERMISSION_DENIED. Permission 'aiplatform.memories.retrieve' denied
12:53:14Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessionEvents.append' denied
12:54:06Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessions.get' denied
12:54:57Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessions.get' denied
```
:::

記憶の生成は ADK の中でバックグラウンドに実行され、失敗は API の戻りには現れず、ランタイムのログにだけ残ります。

同じランタイムでセッションの作成や質問が `FAILED_PRECONDITION` や `'str' object has no attribute 'get'` で失敗することもありました。後者は SDK がエラーの応答を文字列のまま受け取って落ちるもので、本当のエラーはランタイムのログにありました。ランタイムのログには `aiplatform.sessions.get`、`aiplatform.sessions.create`、`aiplatform.sessionEvents.append`、`aiplatform.memories.retrieve` の権限がないという拒否が出ています。`FAILED_PRECONDITION` は、操作の前提が満たされていないことを表すエラーの種類で、この表示だけでは権限の不足だと分かりません。

### 原因の確認
拒否された権限を調べると、ランタイムが使うサービスアカウントのロール `roles/aiplatform.user` には、これらの権限が含まれていませんでした。Google が管理するサービスエージェント用のロール `roles/aiplatform.reasoningEngineServiceAgent` には、すべて含まれています。

:::details 権限がロールに含まれるかの確認
```bash
gcloud iam roles describe roles/aiplatform.user --format=json \
  | python3 -c "import json,sys; p=json.load(sys.stdin)['includedPermissions']; \
print([x for x in p if 'ession' in x or 'emories' in x])"
# 結果: aiplatform.sessions.run などだけ。sessions.get、sessionEvents.append、memories.generate などは含まれない
```

記録した出力: [`3-3_roles.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_roles.txt)

```text
== roles/aiplatform.user
466 perms; ['aiplatform.analyzedSessions.aggregate', 'aiplatform.analyzedSessions.get', 'aiplatform.analyzedSessions.list', 'aiplatform.memoryBanks.create', 'aiplatform.memoryBanks.delete', 'aiplatform.memoryBanks.get', 'aiplatform.memoryBanks.list', 'aiplatform.memoryBanks.update', 'aiplatform.reasoningEngines.get', 'aiplatform.reasoningEngines.query', 'aiplatform.sessions.run']

== roles/aiplatform.reasoningEngineServiceAgent
56 perms; ['aiplatform.memories.create', 'aiplatform.memories.delete', 'aiplatform.memories.generate', 'aiplatform.memories.get', 'aiplatform.memories.list', 'aiplatform.memories.retrieve', 'aiplatform.memories.update', 'aiplatform.sessionEvents.append', 'aiplatform.sessionEvents.list', 'aiplatform.sessions.create', 'aiplatform.sessions.delete', 'aiplatform.sessions.get', 'aiplatform.sessions.list', 'aiplatform.sessions.update']
```
:::

不足していた権限が原因かを確かめるために、ランタイムのサービスアカウントにカスタムロールを付ける前と後で、同じ操作を8回ずつ実行して比べました。カスタムロールは必要な権限だけを自分で選んで作るロールです。権限の多いロールを丸ごと足すと何が効いたのか分からないため、セッションと記憶の操作に使う次の6つに絞りました。

- `aiplatform.sessions.get`
- `aiplatform.sessions.create`
- `aiplatform.sessionEvents.list`
- `aiplatform.sessionEvents.append`
- `aiplatform.memories.retrieve`
- `aiplatform.memories.generate`

1回の繰り返しでは次の3つの操作を順に実行します。

1. セッションを作る
2. セッションを取得する
3. 「こんにちは」と質問する（`PreloadMemoryTool` が記憶を検索する）

| 条件 | 操作の数（3つの操作の合計） | 失敗した操作 | ログの権限エラー |
| --- | --- | --- | --- |
| 6つの権限なし | 22 | 3 | 3行（`sessions.create` 1、`sessionEvents.append` 2） |
| 6つの権限あり | 24 | 0 | なし |

権限なしの1回目はセッションの作成で失敗したため、残りの2操作を実行していません。

:::details 権限を足した手順と確認の結果
```bash
gcloud iam roles create labA01SessionsMemory --project=<PROJECT_ID> \
  --title="lab a01 sessions memory" \
  --permissions=aiplatform.sessions.get,aiplatform.sessions.create,aiplatform.sessionEvents.list,aiplatform.sessionEvents.append,aiplatform.memories.retrieve,aiplatform.memories.generate
gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member=serviceAccount:<SERVICE_ACCOUNT> \
  --role=projects/<PROJECT_ID>/roles/labA01SessionsMemory --condition=None
```

元のファイル: [`3-3_permission_before.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_permission_before.txt)、[`3-3_permission_after.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_permission_after.txt)、[`3-3_permission_before_log.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-3_permission_before_log.txt)

```text
# 権限なし
13:04:21 {'create': "ClientError:400 FAILED_PRECONDITION. {'error': {'code': 400, 'message': 'Reasoning Engine Ex"}
13:04:42 {'create': 'ok', 'get': 'ok', 'ask': "AttributeError:'str' object has no attribute 'get'"}
13:05:05 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:05:29 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:05:52 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:06:16 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:06:40 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:07:04 {'create': 'ok', 'get': 'ok', 'ask': "AttributeError:'str' object has no attribute 'get'"}
# 権限なしのランタイムのログ
13:04:23Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessions.create' denied
13:04:46Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessionEvents.append' denied
13:07:08Z 403 PERMISSION_DENIED. Permission 'aiplatform.sessionEvents.append' denied
# 権限あり
13:15:07 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:15:30 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:15:55 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:16:20 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:16:43 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:17:07 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:17:30 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
13:17:54 {'create': 'ok', 'get': 'ok', 'ask': 'ok'}
```
:::

権限を足すと失敗が消えました。足りなかった権限が失敗の原因です。

:::message
補足: 権限が足りないのに大半の呼び出しが通る理由は確認していません。失敗が一部の呼び出しだけに出る条件も分かっていません。
:::

公式ドキュメントの [Agent Runtime のセットアップ](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup)には、カスタムのサービスアカウントには `roles/aiplatform.user` が必要になる可能性が高く、エージェントのコードが必要とするほかのロールも付ける、と書かれています。

:::message
補足: Sessions と Memory Bank を使うときに必要な権限は、このページや Sessions、Memory Bank の IAM のページでは確認できませんでした。そのため、6つの権限が必要だと公式に定められているかは分かりません。この記事は権限を足す前と後の結果を比べた事実だけを根拠にしています。
:::

### 権限を足したあとの結果
権限を足した状態で手順1から5を実行しました。表のうち、事前の想定があるのは P-7 から P-9 の3件で、3件とも結果と一致しました。「想定なし」の行は想定を書いていない確認です。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| （想定なし） | 4文を記憶に生成 | なし | 4文とも成功。記憶は4件で、すべて英語の文 |
| P-7 | 再起動後に記憶を一覧で取得 | 停止前と同じ事実が返る | 停止前と同じ4件 |
| P-8 | 再デプロイ後に記憶を一覧で取得 | 停止前と同じ事実が返る | 停止前と同じ4件 |
| P-9 | 再起動後の新しいセッションで言い換えて質問 | 答えに「会社名」を含む | 含む |
| （想定なし） | 再起動後・再デプロイ後のセッション | なし | 再起動後は2件（合言葉の質問の後は4件）、再デプロイ後は4件。別の `user_id` では `FAILED_PRECONDITION` |

ランタイムのログには権限エラーも `Background ingest_events task failed` も出ませんでした。停止のログ（`Shutting down`）の後に、起動し直した別のプロセスが応答しています。

:::details 停止と起動のログ（抜粋）
元のファイル: [`3_runtime_start_stop.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3_runtime_start_stop.txt)

```text
13:37:18Z INFO: Shutting down
13:39:54Z 2026-12-06 13:39:54,253 INFO sample_agent.server: session_service: VertexAiSessionService
13:39:54Z 2026-12-06 13:39:54,253 INFO sample_agent.server: memory_service: VertexAiMemoryBankService
13:39:54Z 2026-12-06 13:39:54,253 INFO sample_agent.server: ADK app is ready
13:42:27Z 2026-12-06 13:42:27,768 INFO sample_agent.server: session_service: VertexAiSessionService
13:42:27Z 2026-12-06 13:42:27,768 INFO sample_agent.server: memory_service: VertexAiMemoryBankService
13:42:27Z 2026-12-06 13:42:27,768 INFO sample_agent.server: ADK app is ready
```

1行目が何も送らなかった後の停止です。その下は再起動後の起動と、再デプロイ後の起動です。
:::

生成された記憶は日本語の文を英語の文にしたものでした。日本語のまま保存されることもあり、3-4 の日本語で保存された例では、通勤の1件だけが英語で、残りの3件は日本語でした。

:::message
注意: 記憶が英語になる条件は確認していません。権限の有無との関係も2つのデプロイだけでは判断できません。
:::

:::details 結果の値（抜粋）
生成された記憶（4件）

| 記憶 |
| --- |
| I commute by bicycle and only use the bus on rainy days. |
| I dislike spicy food, so I always choose to eat udon for lunch. |
| I have a regular meeting every Tuesday afternoon and reserve a small meeting room. |
| When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company. |

言い換えの質問への答え

| 時点 | 記憶の数 | 答え |
| --- | --- | --- |
| 停止前 | 4 | 大阪に出張する際は、会社の宛名で宿泊の領収書（レシート）をもらうようにしていました。 |
| 再起動後 | 4（停止前と同じ） | 過去の会話によると、大阪に出張する際は、宿泊施設のレシートを会社宛て（会社名義）でもらうようにしています。 |
| 再デプロイ後 | 4（停止前と同じ） | 過去の会話によると、大阪に出張する際は、会社宛ての宿泊レシートをもらうようにしていました。 |
:::

再デプロイ後の答えには判定の基準にした「会社名」の文字列は含まれていませんが、会社宛てという同じ内容を答えています。

:::details 実行の出力（抜粋）
元のファイル: [`3_cloud_state.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3_cloud_state.json)

```json
{
 "memories_before": {
  "at": "2026-12-06T13:22:09+00:00",
  "facts": [
   "I commute by bicycle and only use the bus on rainy days.",
   "I dislike spicy food, so I always choose to eat udon for lunch.",
   "I have a regular meeting every Tuesday afternoon and reserve a small meeting room.",
   "When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company."
  ],
  "question": "レシートの名義はどうしていたか",
  "answer": "大阪に出張する際は、会社の宛名で宿泊の領収書（レシート）をもらうようにしていました。"
 },
 "memories_after_restart": {
  "at": "2026-12-06T13:40:03+00:00",
  "facts": [
   "I commute by bicycle and only use the bus on rainy days.",
   "I dislike spicy food, so I always choose to eat udon for lunch.",
   "I have a regular meeting every Tuesday afternoon and reserve a small meeting room.",
   "When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company."
  ],
  "question": "レシートの名義はどうしていたか",
  "answer": "過去の会話によると、大阪に出張する際は、宿泊施設のレシートを会社宛て（会社名義）でもらうようにしています。"
 },
 "memories_after_redeploy": {
  "at": "2026-12-06T13:42:53+00:00",
  "facts": [
   "I commute by bicycle and only use the bus on rainy days.",
   "I dislike spicy food, so I always choose to eat udon for lunch.",
   "I have a regular meeting every Tuesday afternoon and reserve a small meeting room.",
   "When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company."
  ],
  "question": "レシートの名義はどうしていたか",
  "answer": "過去の会話によると、大阪に出張する際は、会社宛ての宿泊レシートをもらうようにしていました。"
 }
}
```
:::

### 分かったこと
権限を足すと4文とも記憶になり、再起動後も再デプロイ後も同じ4件が残りました。記憶の生成にはサービスアカウントに `memories.generate` などの権限が必要で、足りないと API が成功しても記憶になりません。

## 3-4 Memory Bank の言い換え検索
### 手順
領収書の文と無関係な3つの文を記憶させ、言い換えの質問で検索します。検索は記憶を生成した直後に行い、インスタンスを停止させる前です。ADK 経由の検索結果には距離が含まれないため、Memory Bank の API でも検索して距離を取得しました。

検索は記憶が生成された内容の違う2つのデプロイで行いました。どちらも同じコードで、「記憶させた文と検索の質問」の4文を 1文ずつ別のセッションから記憶に生成させています。

| デプロイ | サービスアカウントの権限 | 生成された記憶 |
| --- | --- | --- |
| 日本語で保存されたデプロイ | 3-3 の6つの権限を足していない | 4件。通勤だけが英語で、残りの3件は日本語 |
| 英語で保存されたデプロイ（3-3 のデプロイ） | 6つの権限を足した | 4件。すべて英語 |

:::message
注意: 日本語で保存されたデプロイは6つの権限を足す実験より前に作ったもので、当時の権限を直接確認した記録はありません。表の「足していない」は作った順序からの判断です。このデプロイで記憶が日本語で保存された理由は、確認していません。
:::

検索の質問はどちらのデプロイでも言い換えの「レシートの名義はどうしていたか」と、共通の言葉を使う「領収書の宛名」です。日本語で保存されたデプロイではほかに「通勤の方法」「昼食の好み」「量子力学」「how do I commute to work」でも検索しました。

### 結果
事前の想定1件（C-5）は外れました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| C-5 | 無関係な記憶と一緒に入れ、言い換えで検索して、領収書の記憶が1位に返るか | 1位に返る | 日本語で保存されたデプロイは3位（上位3件が同じ距離）、英語で保存されたデプロイは2位。外れ |

記憶が日本語で保存されたデプロイでは4件が生成され、通勤の記憶だけが英語で保存されました。言い換えで検索した結果は次のとおりです。距離は小さいほど近いことを表します。

| 順位 | 記憶（日本語で保存されたデプロイ） | 距離 |
| --- | --- | --- |
| 1 | 昼食（日本語） | 1.0328 |
| 2 | 定例会議（日本語） | 1.0328 |
| 3 | 領収書（日本語） | 1.0328 |
| 4 | 通勤（英語） | 1.0463 |

日本語の3件は距離が同じです。後から「通勤の方法」「昼食の好み」「量子力学」で検索しても、同じ値でした。一方で、英語の質問「how do I commute to work」では、英語の通勤の記憶が距離0.8433で1位になりました（ここまでの追加の検索は、想定なしです）。

:::details 検索の言葉ごとの距離（日本語で保存されたデプロイ、1位から4位）
| 検索の言葉 | 1位 | 2位 | 3位 | 4位 |
| --- | --- | --- | --- | --- |
| レシートの名義はどうしていたか | 1.0328 | 1.0328 | 1.0328 | 1.0463 |
| 通勤の方法 | 1.0328 | 1.0328 | 1.0328 | 1.0463 |
| how do I commute to work | 0.8433 | 1.1156 | 1.1156 | 1.1156 |
:::

記憶が4件とも英語で保存されたデプロイ（3-3）でも、同じ言い換えの質問で検索しました。距離は一律にはならず、領収書の記憶は2位でした。「領収書の宛名」で検索しても、同じ順位と距離でした。

| 順位 | 記憶（英語で保存されたデプロイ） | 距離 |
| --- | --- | --- |
| 1 | 昼食（英語） | 1.0061 |
| 2 | 領収書（英語） | 1.0078 |
| 3 | 通勤（英語） | 1.0488 |
| 4 | 定例会議（英語） | 1.0593 |

:::details 実行の出力（抜粋）
元のファイル: [`3-4_cloud_state_japanese.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-4_cloud_state_japanese.json)、[`3-4_japanese_extra_queries.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3-4_japanese_extra_queries.json)、[`3_cloud_state.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/3_cloud_state.json)

言い換えの質問「レシートの名義はどうしていたか」の結果です。`fact` は記憶の文、`distance` は距離です。
```json
{
 "日本語で保存されたデプロイ": [
  {
   "fact": "私は辛いものが苦手なので、昼食にはいつもうどんを選んでいます。",
   "distance": 1.03276297815572
  },
  {
   "fact": "私は毎週火曜日の午後に定例会議があり、そのために小さい会議室を予約しています。",
   "distance": 1.03276297815572
  },
  {
   "fact": "大阪出張の際、宿泊先の領収書は会社名の宛名でもらうようにしている。",
   "distance": 1.03276297815572
  },
  {
   "fact": "I commute by bicycle and only take the bus on rainy days.",
   "distance": 1.0462513674564153
  }
 ],
 "英語で保存されたデプロイ": [
  {
   "fact": "I dislike spicy food, so I always choose to eat udon for lunch.",
   "distance": 1.0060799069910396
  },
  {
   "fact": "When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company.",
   "distance": 1.0078054028638186
  },
  {
   "fact": "I commute by bicycle and only use the bus on rainy days.",
   "distance": 1.0488138038041113
  },
  {
   "fact": "I have a regular meeting every Tuesday afternoon and reserve a small meeting room.",
   "distance": 1.0592638548214341
  }
 ]
}
```
:::

### 分かったこと
記憶が日本語で保存されると質問の内容に関係なく同じ距離になり、内容の近い順に並びませんでした。英語で保存されると距離に差は出ましたが、領収書の記憶が1位にはなりませんでした。記憶が複数あると、目的の記憶が選ばれるとは限りません。記憶が1件だけだと、全件が返るので動いているように見えます。

<br>

# 検証4 埋め込みモデルの比較
## 検証の目的
検証3で見つかった「日本語の記憶の距離が区別されない」原因が、埋め込みモデルにあるかを確認します。

## 手順
Memory Bank の埋め込みモデル、指定しないと `text-embedding-005` になります（SDK の説明は "If not set, the Memory Bank will use the default embedding model `text-embedding-005`." で、未指定なら既定のモデルを使うという意味です）。日本語の距離が区別されない原因はこのモデルではないかと推測し、`text-multilingual-embedding-002` と比べました。

```mermaid
flowchart LR
  subgraph local["手元（ローカル）"]
    c["検証スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    a[("Memory Bank<br>text-embedding-005（既定）")]
    b[("Memory Bank<br>text-multilingual-embedding-002")]
  end
  c -->|同じ4文を登録して検索| a
  c -->|同じ4文を登録して検索| b
```

1. Terraform でコードを持たない Agent Engine を2つ作ります。一方は既定のモデル、もう一方は `text-multilingual-embedding-002` を指定します。
2. 同じ日本語の4文を `memories.create` で直接登録します。記憶の生成結果が条件ごとに変わらないようにするためです。
3. 5つの質問で検索し、距離の順位を比べます。

:::details Terraform の定義
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/infra/main.tf)

```hcl
locals {
  # null は既定のモデル
  embedding_models = {
    default      = null
    multilingual = "text-multilingual-embedding-002"
  }
}

resource "google_vertex_ai_reasoning_engine" "memory_bank" {
  provider = google-beta
  for_each = local.embedding_models

  display_name    = "lab-a01-memory-${each.key}"
  region          = var.region
  deletion_policy = "FORCE" # 記憶ごと削除する

  context_spec {
    memory_bank_config {
      dynamic "similarity_search_config" {
        for_each = each.value == null ? [] : [each.value]
        content {
          embedding_model = "projects/${var.project_id}/locations/${var.region}/publishers/google/models/${similarity_search_config.value}"
        }
      }
    }
  }
}
```
:::

:::details 実行したコマンド
ファイル: [`embedding_compare.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/embedding_compare.py)、[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/infra/main.tf)

```bash
export TF_VAR_project_id=<PROJECT_ID>
terraform -chdir=articles/01-base-and-state/infra init
terraform -chdir=articles/01-base-and-state/infra apply
(cd agents/sample_agent && uv run python ../../articles/01-base-and-state/embedding_compare.py)
terraform -chdir=articles/01-base-and-state/infra destroy
```
:::

## 結果
事前の想定4件はすべて結果と一致しました。ただし、この想定は検証3の結果を見たあとに書いています。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| E-1 | 既定のモデルで、日本語4件の距離が、質問を変えても区別されないか | 区別されない | 区別されない（5つの質問すべてで4件とも1.0328） |
| E-2 | 多言語のモデルで、言い換えの質問で領収書の記憶が1位になるか | 1位になる | 1位（0.747） |
| E-3 | 多言語のモデルで、4件の距離がすべて異なる値になるか | すべて異なる | すべて異なる |
| E-4 | 多言語のモデルで、「通勤の方法」「昼食の好み」「会議室の予約」で、対応する記憶が1位になるか | すべて1位 | すべて1位 |

質問ごとの距離は次のとおりです。

| 質問 | `text-embedding-005` | `text-multilingual-embedding-002` |
| --- | --- | --- |
| レシートの名義はどうしていたか | 4件とも1.0328 | 領収書が1位（0.747、2位は0.912） |
| 通勤の方法 | 4件とも1.0328 | 通勤が1位（0.666、2位は0.868） |
| 昼食の好み | 4件とも1.0328 | 昼食が1位（0.661、2位は0.870） |
| 会議室の予約 | 4件とも1.0328 | 会議が1位（0.626、2位は0.850） |

:::details 「レシートの名義はどうしていたか」の距離（モデル別、1位から4位）
| 順位 | `text-embedding-005` | `text-multilingual-embedding-002` |
| --- | --- | --- |
| 1 | 会議 1.0328 | 領収書 0.747 |
| 2 | 通勤 1.0328 | 昼食 0.912 |
| 3 | 領収書 1.0328 | 通勤 0.924 |
| 4 | 昼食 1.0328 | 会議 0.936 |
:::

関係のない質問「量子力学」でも多言語のモデルは4件を返し、距離は0.979以上でした。この呼び出し（`top_k=10`）では無関係な記憶も結果に含まれます。

:::details 実行の出力（抜粋）
元のファイル: [`4_embedding.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/01-base-and-state/logs/4_embedding.json)

JSON をモデル、質問ごとに1行に並べ直しました。距離は小数4桁です。`receipt` は領収書、`lunch` は昼食、`meeting` は定例会議、`commute` は通勤の記憶です。`default` は `text-embedding-005`、`multilingual` は `text-multilingual-embedding-002` です。
```text
default / レシートの名義はどうしていたか: meeting 1.0328, commute 1.0328, receipt 1.0328, lunch 1.0328
default / 通勤の方法: meeting 1.0328, commute 1.0328, receipt 1.0328, lunch 1.0328
default / 昼食の好み: meeting 1.0328, commute 1.0328, receipt 1.0328, lunch 1.0328
default / 会議室の予約: meeting 1.0328, commute 1.0328, receipt 1.0328, lunch 1.0328
default / 量子力学: meeting 1.0328, commute 1.0328, receipt 1.0328, lunch 1.0328
multilingual / レシートの名義はどうしていたか: receipt 0.7471, lunch 0.9118, commute 0.9239, meeting 0.9355
multilingual / 通勤の方法: commute 0.6662, meeting 0.8677, lunch 0.8705, receipt 0.8708
multilingual / 昼食の好み: lunch 0.6610, meeting 0.8700, commute 0.8940, receipt 0.9200
multilingual / 会議室の予約: meeting 0.6261, receipt 0.8503, lunch 0.9313, commute 0.9433
multilingual / 量子力学: meeting 0.9791, lunch 1.0122, commute 1.0302, receipt 1.0651
```
:::

## 分かったこと
差はモデルの指定だけで生じているので、日本語の記憶が区別されない原因は、既定のモデルの側にあると考えています。

:::message
補足: モデルの内部で何が起きているかは調べていません。
:::

<br>

# まとめ
## 確かめたこと
| 確かめたこと | 結果 |
| --- | --- |
| インメモリの会話履歴とタスク | 再起動で消え、続きを送ってもエラーにならない |
| SQLite の会話履歴とタスク | 再起動後も残る |
| マネージドの会話履歴 | インスタンスの再起動後も再デプロイ後も残る |
| Firestore（実環境）の会話履歴と記憶 | 再起動後も残る（記憶は英語の文のみ） |
| Memory Bank の記憶 | 再起動後も再デプロイ後も残る |
| Memory Bank の記憶の生成 | サービスアカウントに6つの権限が足りないと、API が成功しても記憶にならない文が出る。権限を足すと4文とも生成された |
| インメモリの記憶の日本語検索 | 質問の言葉が保存した文の中にそのままの並びで無いと見つからない |
| Firestore の記憶の日本語検索 | 英字のない文は保存されない |
| Memory Bank の日本語検索 | 既定のモデルでは距離が区別されず、多言語のモデルでは区別される |

事前の想定は各検証で書いた件数を合わせて36件でした。34件が当たり、外れた2件は、どちらも日本語の記憶の検索です。

| 節 | 内容 | 想定の件数 | 外れ |
| --- | --- | --- | --- |
| 1-1 | インメモリと SQLite の再起動 | 6 | 0 |
| 1-2 | インメモリの記憶の検索 | 6 | 1（M-1） |
| 2-1 | Firestore の再起動後の会話履歴 | 4 | 0 |
| 2-2 | Firestore の記憶の検索 | 8 | 0 |
| 3-2 | マネージドの再起動と再デプロイ後の会話履歴 | 4 | 0 |
| 3-3 | マネージドの再起動と再デプロイ後の記憶 | 3 | 0 |
| 3-4 | Memory Bank の言い換え検索 | 1 | 1 |
| 検証4 | 埋め込みモデルの比較 | 4 | 0 |
| 合計 | | 36 | 2 |

## 自分の理解
会話履歴と記憶は保存先によって、再起動後の残り方も日本語での扱いも違います。外れた想定はどちらも日本語の記憶の検索でした。「保存できて、検索の API が成功する」ことと、「目的の記憶が見つかる」ことは別だと理解しました。記憶を使うときは使う言語の文で、複数の記憶を入れて確かめる必要があります。

<br>

# 運用上の考慮点
## 製品やライブラリの仕様
確認した版の範囲で、別の実装でも当てはまる内容です。

- インメモリの保存先（ADK の `InMemorySessionService`、`InMemoryMemoryService`、a2a-sdk の `InMemoryTaskStore`）は、プロセスのメモリに置くため、プロセスが終了すると消えます。また、ADK の `A2aAgentExecutor`（2.15.1）は、指定されたセッションが無いと新しく作るので、履歴が消えてもエラーになりません。
- ADK の `VertexAiMemoryBankService`（2.14.1）は、記憶の生成の依頼をバックグラウンドのタスクとして実行し、失敗はログに `Background ingest_events task failed` と出すだけです。このため、権限エラーで失敗しても `async_add_session_to_memory` は成功を返します。生成された記憶を一覧で取得するか、ランタイムのログで確認する必要があります。追加の引数を渡して別の生成方法を使う場合は、確認していません。
- Memory Bank の類似検索の API は、返す件数の上限を `top_k` で指定し、指定しないと最大3件です（Google Cloud の SDK の説明）。件数の上限であり、関係の薄さで除く指定ではないため、検証4では無関係な記憶も返りました。
- Memory Bank の埋め込みモデルは、指定しないと `text-embedding-005` になります（Google Cloud の SDK の説明）。
- `roles/aiplatform.user` には、セッションの取得・作成、イベントの追加・一覧、記憶の検索・生成の権限が含まれていませんでした（Google Cloud の IAM。この検証の時点のロール定義）。

## 今回の構成に依存すること
検証コードの作りや、設定の選び方で変わる内容です。

- 停止のたびに会話を忘れるかは保存先と、インスタンス数の設定に依存します。インメモリを使い、インスタンスが0台になる設定（この検証では最小0）にした場合に起きます。
- ランタイムの権限の不足は自分で用意したサービスアカウントを指定してデプロイしたことに依存します（Google が管理するサービスエージェント用のロールには、これらの権限が含まれています）。この構成では 6つの権限を足すと失敗がなくなりました。サービスアカウントを指定しない場合の動きは、確認していません。
- 権限の不足がクライアントに `FAILED_PRECONDITION` や `AttributeError` として見えたのは、この検証の呼び出し方と SDK の版での結果です。他の版は確認していません。ランタイムのログで、本当のエラーを確認します。
- 日本語の記憶が目的の順に並ぶかは選んだ埋め込みモデルに依存しました。この検証は既定のモデルのエージェントと、Terraform でモデルを指定した Memory Bank の比較で、4件の記憶の範囲です。使う言語の文で、複数の記憶を入れて確かめる必要があります。1件だけではそれが返るので動いているように見えます。
- Memory Bank が日本語の文を英語の文にして記憶することがありました。製品の仕様かどうかは確認していません。日本語で保存されたデプロイと英語で保存されたデプロイでは、検索の距離の出方が違いました。

:::message
注意: 次のことは確かめていません。

- 記憶の件数が多い場合の検索の精度
- 多言語の埋め込みモデルを指定した Memory Bank をエージェントに組み込んだ場合の動き
- ADK 標準の実装以外の保存先（Redis など）
- 検索結果を距離で絞り込む必要があるか（検証4で、無関係な記憶も返ることは確認）
- 埋め込みモデルを Memory Bank の作成後に変更できるか
- 足した6つの権限の1つずつがそれぞれ必要かどうか
:::

<br>

# おわりに
ADK のエージェントの会話履歴と記憶は保存先によって、再起動後の残り方も日本語での扱いも違うことを実際に検証して確認しました。保存先は ADK と a2a-sdk が公式に提供する実装から選んだもので、すべての保存先を網羅してはいません。

次の記事では専門エージェントを同じプロセスで呼ぶ場合と、別のプロセスにして呼ぶ場合の違いを扱います。

<br>

# 参考リンク
- [ADK のセッション・状態・記憶の概要](https://adk.dev/sessions/)
- [ADK の Session と SessionService](https://adk.dev/sessions/session/)
- [ADK の Memory](https://adk.dev/sessions/memory/)
- [Agent Runtime のセットアップ（Google Cloud）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup)
- [Agent Runtime の概要（Google Cloud）](https://docs.cloud.google.com/agent-builder/agent-engine)
