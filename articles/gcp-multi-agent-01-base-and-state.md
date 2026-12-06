---
title: "ADKのエージェントの会話履歴と記憶の挙動について実行して確認する"
emoji: "🧠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "vertexai", "firestore", "ai"]
published: false
---
# はじめに
Agent Development Kit（ADK）は、Google が提供するエージェント開発のフレームワークです。ADK でエージェントを作って学ぶ中で、エージェントが会話の内容をどこに保存し、再起動したあとに何が残るのかを、実際に検証して確認しました。

## 検証の背景と目的
エージェントを Google Cloud で動かすと、利用がない間はインスタンスが停止し、更新のたびに再デプロイされます。停止や再デプロイでプロセスが入れ替わるため、プロセスのメモリにだけ置いた会話は失われます。ADK では会話履歴や記憶の保存先を差し替えられるので、どれを選ぶかによって、停止や再デプロイのあとに会話が残るかどうかが決まります。保存先ごとの挙動を理解するために、次の2点を確認しました。

- 再起動や再デプロイのあとに、会話履歴・タスク・記憶が残るか
- 残った記憶を、日本語の質問で検索して取り出せるか

2点目を確認する理由は、記憶の使われ方にあります。エージェントは、利用者の質問に関係する記憶を検索し、見つかったものを答えに使います。記憶が保存されていても、検索で出てこなければ、エージェントは答えに使えません。

会話履歴、タスク、記憶といった用語は、[前提知識](#前提知識)で説明しています。

## 検証した保存先と選んだ理由
保存先は、ADK と a2a-sdk（A2A のサーバーを作るためのライブラリ）が公式に提供している実装から選びました。公式の実装をすべて網羅したわけではなく、手元だけで確認できて費用がかからないものから、Google Cloud 上のマネージドサービスへと順に調べています。次の4つの検証に分けました。

| 検証 | 調べる保存先 | 確認すること |
| --- | --- | --- |
| 検証1 | インメモリ、SQLite | 手元のプロセスを再起動したとき、会話履歴・タスク・記憶が残るか |
| 検証2 | Firestore（エミュレータと実環境） | 外部のデータベースに置くと、再起動後に残るか。日本語の記憶を検索できるか |
| 検証3 | マネージド（Sessions と Memory Bank） | Agent Runtime のインスタンス停止と再デプロイのあとに残るか。日本語の質問で記憶を検索できるか |
| 検証4 | Memory Bank の埋め込みモデル | 検証3で見つかった日本語の検索の問題が、埋め込みモデルで変わるか |

## 事前の想定と検証の進め方
動かす前に、結果の想定を書いてコミットしました。想定の1件は、1つの操作について、実行前に「こうなるはず」と書いた期待する結果です（たとえば「インメモリで再起動すると、セッションのイベントが消える」）。各検証の表では、1行を1件として、想定と結果を並べています。検証したあとで、想定と結果を突き合わせます。想定が外れた箇所は、理解が足りていなかった点です。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。

## シリーズの構成
本記事は、ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの1本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| 本 | 題材 | 確認すること |
| --- | --- | --- |
| 1（本記事） | 状態の置き場所 | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2 | 専門エージェントの分割単位 | 専門エージェントを同じプロセスで呼ぶ場合と、別のプロセスにして呼ぶ場合の違い |
| 3 | 障害注入 | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4 | 権限の分離とトレース | 権限をエージェントごとに分ける方法と、1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5 | RAG と元の文書の更新 | 検索が外れたり古い版を引いたりしたときの応答と、元の文書を更新したときの反映 |

<br>

# サマリ
検証して確認した結果と、理解したことをまとめます。

:::message
セッション、タスク、記憶、埋め込みモデルなどの用語は、[前提知識](#前提知識)で説明しています。
:::

## 再起動のあとに何が残るか
再起動のあとに、会話履歴・タスク・記憶が残るかを保存先ごとに並べました。

| 保存先 | 会話履歴（セッション） | タスク | 記憶 |
| --- | --- | --- | --- |
| インメモリ | 消える | 消える | 消える |
| SQLite | 残る | 残る | 検証対象外 |
| Firestore | 残る | 検証対象外 | 残る |
| マネージド（Sessions と Memory Bank） | 残る | 検証対象外 | 残る |

表の補足は次のとおりです。

- 「検証対象外」は、ADK または a2a-sdk にその保存先の実装がなく、検証しなかったことを指します。Firestore の検証では、タスクの保存先はインメモリにしました。
- マネージドは、インスタンスの停止と起動のあとだけでなく、同じランタイムの再デプロイのあとにも会話履歴と記憶が残りました。
- Firestore の記憶は、英語の文で確認した結果です。日本語だけの文は保存されません（検証2）。
- Firestore は、手元のエミュレータと実環境の両方で、会話履歴の結果が同じでした。
- インメモリは、会話履歴が消えてもエラーになりません。再起動前のセッション ID で続きを送ると、履歴のない新しいセッションとして処理されます。

## 日本語の質問で記憶を検索できるか
記憶の検索は保存先ごとに実装が違い、日本語の扱いも違いました。

| 記憶の保存先 | 日本語の質問での検索結果 |
| --- | --- |
| インメモリ | 保存した文の一部の語では見つからない |
| Firestore | 何も見つからない（日本語だけの文は保存されない） |
| Memory Bank（既定の埋め込みモデル） | 記憶は返るが、どの記憶も距離が同じで、内容の近い順に並ばない |
| Memory Bank（多言語の埋め込みモデル） | 試した4問は、対応する記憶が1位 |

確認した記憶は数件だけです。件数が増えた場合の検索の精度は確かめていません。

## 理解したこと
- 再起動後に会話履歴やタスクが残るかは、保存先で決まります。インメモリに置くと、再起動のたびに会話を忘れますが、エラーは出ません。
- 記憶は、保存できることと、検索で見つかることが別です。日本語では、保存されない、検索で見つからない、距離で区別されないという形で、保存先ごとに別の問題が出ました。使う言語の文で、複数の記憶を入れて確かめる必要があります。
- Memory Bank の記憶は、会話の内容から生成されます。Agent Runtime のサービスアカウントに必要な権限が足りないと、一部の文でバックグラウンドの生成が失敗し、API は成功を返すのに記憶にならない文が出ました。権限を足すと、4文とも記憶になり、再起動後も再デプロイ後も同じ4件が残りました（検証3）。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は、LLM を使って問い合わせに答えるエージェントを、Python などで書くためのフレームワークです。この記事には、次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| セッション | 利用者とエージェントの1つの会話。セッション ID で区別する |
| イベント | セッションに記録される、発話や応答などの1件ずつの記録。会話履歴は、このイベントの並び |
| タスク | A2A でエージェントに依頼した1件の処理と、その状態。依頼を受けた A2A サーバーが、タスクストアに保存する |
| 記憶（Memory） | 別の会話で使うために、利用者ごとに保存しておく情報 |
| `user_id` | 利用者を区別する ID |
| `app_name` | エージェント（アプリケーション）を区別する名前 |
| A2A | エージェント同士が通信するためのプロトコル |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動き、リクエストを受けるとそのエージェントが答える。リクエストを別のエージェントへ中継する役ではない |
| 埋め込みモデル | 文章を数値の列に変換するモデル。文章どうしの数値の距離で、内容の近さを測る |
| Agent Runtime | ADK などで作ったエージェントをホスト、デプロイ、スケールするための、Google Cloud のフルマネージドの実行環境。インスタンス数の最小を0にすると、利用がないときはインスタンスが0台になる |

## 会話履歴と記憶の違い
会話履歴は、セッション ID を指定して読み出します。同じ会話を続けるだけならこれで足り、検索は要りません。

記憶は、別の会話の内容を使うためのものです。たとえば月曜の会話で「領収書は会社名の宛名でもらうようにしている」と伝え、木曜に新しい会話で「レシートの名義はどうしていたか」と質問する場面です。木曜のセッションに月曜の発言は入っていません。そこで、利用者ごとに記憶をためておき、今の質問に関係するものを検索して取り出します。

## 再起動と再デプロイ
再起動は、エージェントを動かしているプロセスが止まり、新しいプロセスが起動し直されることです。手元では、A2A サーバーのプロセスを止めて同じ設定で起動し直しました。Agent Runtime では、最後の問い合わせから約15分でインスタンスが停止し、次の問い合わせで新しいインスタンスが起動します。

再デプロイは、同じランタイムのエージェントのコードを更新して、入れ替えることです。

## 保存先の種類
ADK では、セッション、記憶、タスクをそれぞれ別のクラスが保存します。保存先を変えるには、使うクラスを差し替えます。次の表は、保存先ごとの特徴と、使ったクラスです。

| 保存先 | 特徴 | セッション | タスク | 記憶 |
| --- | --- | --- | --- | --- |
| インメモリ | 実行中のプロセスのメモリに置く。プロセスが終了すると消える | `InMemorySessionService` | `InMemoryTaskStore` | `InMemoryMemoryService` |
| SQLite | 手元のファイルにあるデータベース | `DatabaseSessionService` | `DatabaseTaskStore` | 実装なし |
| Firestore | Google Cloud のドキュメントデータベース。手元ではエミュレータを使い、Google Cloud 上のものをこの記事では「実環境」と呼ぶ | `FirestoreSessionService` | 実装なし | `FirestoreMemoryService` |
| マネージド | Google Cloud が管理する、セッションの保存サービス（Sessions）と記憶の保存サービス（Memory Bank） | `VertexAiSessionService` | 検証対象外（A2A を使わない） | `VertexAiMemoryBankService` |

タスクの保存先には、Firestore 版の公式実装が見当たらなかったので、SQLite で確かめています。

<br>

# 検証の準備
## 環境
- 検証1・2: `google-adk` 2.15.1、`a2a-sdk` 1.4.0
- 検証3: `google-adk` 2.14.1、Gemini 3.5 Flash-Lite
- 検証4: Terraform（`google-beta` プロバイダー 7.x）

## 題材
題材は架空の経費精算の問い合わせです。検証1と2では、経費精算の規程を答える専門エージェント1つを、A2A のリクエストで呼べる HTTP サーバー（A2A サーバー）にして、手元のプロセスで動かしました。検証3では、時刻を答えるだけの単体のエージェントを Agent Runtime にデプロイしました。

## 検証の範囲と実行場所
| 検証 | 保存先 | 実行場所 | LLM |
| --- | --- | --- | --- |
| 検証1 | インメモリ、SQLite | 手元（ローカル）のプロセス | 呼ばない（スタブ） |
| 検証2 | Firestore | 手元（Firestore エミュレータ）と Google Cloud（Firestore） | 呼ばない（スタブ） |
| 検証3 | マネージド | Google Cloud（Agent Runtime） | 呼ぶ（Gemini 3.5 Flash-Lite） |
| 検証4 | Memory Bank の埋め込みモデル | Google Cloud（Memory Bank） | 呼ばない |

「LLM」の列は、検証の中で LLM を呼ぶかどうかを表します。検証1と2は、保存先が会話履歴や記憶をどう扱うかだけを見たいので、LLM の代わりに決まった応答を返すスタブを使い、LLM の応答の揺れが結果に混ざらないようにしました。検証4は、記憶を直接登録して検索するだけなので、LLM を使いません。検証3は、Agent Runtime に置いた実際のエージェントに質問して答えさせるため、Gemini を呼びます。

:::details 作成したクラウドのリソース
- 実環境の Firestore: Terraform で `(default)` データベースを `us-central1` に作り、測定の後に削除しました。
- Agent Runtime: リージョンは `us-central1`、インスタンス数は最小0・最大1にしました。測定の後に削除しています。
- 検証3のランタイム: サービスアカウントを指定してデプロイしました。付けたロールは `roles/aiplatform.user`、`roles/cloudtrace.agent`、`roles/logging.logWriter`、`roles/monitoring.metricWriter`、`roles/serviceusage.serviceUsageConsumer` です。3-3 で、このロールに不足していた6つの権限を足します。測定の後に、ランタイムを削除しました。
- 検証4: コードを持たない Agent Engine（Agent Runtime のリソース）を Terraform で2つ作り、測定の後に削除しました。
:::

## エージェントに記憶させた文と検索の質問
どの検証でも、次の文を記憶させました。

> 大阪出張のとき、宿泊先の領収書は会社名の宛名でもらうようにしている

検索の質問は2種類です。

- 文と共通の言葉を使う質問: 「領収書の宛名」
- 共通の言葉がない言い換えの質問: 「レシートの名義はどうしていたか」

検証3と4では、領収書の文と無関係な次の3文も記憶させ、複数の記憶があるときに目的の記憶が選ばれるかを見ました。

- 昼食は辛いものが苦手なので、いつもうどんを選んでいる
- 定例会議は毎週火曜の午後に、小さい会議室を予約している
- 通勤には自転車を使っていて、雨の日だけバスに乗る

## 結果の記録
各検証の結果は JSON で保存し、本文にはその抜粋を載せています。実行の手順は、検証用リポジトリの `articles/01-base-and-state/README.md` にあります。

<br>

# 検証1 インメモリと SQLite
## 検証の目的
A2A サーバーを再起動したとき、会話履歴とタスクが残るかを、インメモリと SQLite で比べます。インメモリでは、履歴が消えたときに利用者へ何が返るかも確認します。

## 1-1 再起動後の会話履歴とタスク
### 手順
1. 保存先の設定（セッションとタスクの保存先）を指定して、A2A サーバーを起動します。
2. 「宿泊費の上限を教えて」を送ります。セッションとタスクが作られます。
3. セッションのイベント数と、タスクを取得できるかを記録します。
4. サーバーのプロセスを止めて、同じ設定で起動し直します。
5. もう一度、イベント数とタスクの取得を記録します。
6. 同じ会話（`contextId`）で「交通費の規程も教えて」を送り、エラーの有無とイベント数を記録します。

:::details 実行したコマンド
```bash
cd shared/expense
uv run python -m experiments.restart run
uv run python -m experiments.restart report
```
:::

### 結果
事前の想定6件は、すべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| R-1 | インメモリで再起動し、セッションのイベントが残るか | 消える | 消える（4件から0件） |
| R-2 | SQLite で再起動し、セッションのイベントが残るか | 残る | 残る（4件のまま） |
| R-3 | インメモリで再起動し、タスクを ID で取得できるか | 取得できない | 取得できない |
| R-4 | SQLite で再起動し、タスクを ID で取得できるか | 取得できる | 取得できる |
| R-5 | インメモリで、再起動前の `contextId` のまま続きを送るとエラーになるか | エラーにならず、履歴のない新しいセッションになる | エラーにならず、イベントは4件（履歴は引き継がれない） |
| R-6 | SQLite で、再起動前の `contextId` のまま続きを送ると、履歴が引き継がれるか | 引き継がれる | 引き継がれた（8件） |

:::details 結果の JSON（抜粋）
```json
{
  "memory": {
    "before": {"events": 4, "task_found": true},
    "after_restart": {"events": 0, "task_found": false},
    "follow_up": {"error": false, "events": 4}
  },
  "sqlite": {
    "before": {"events": 4, "task_found": true},
    "after_restart": {"events": 4, "task_found": true},
    "follow_up": {"error": false, "events": 8}
  }
}
```
:::

### 分かったこと
インメモリでは、再起動前の会話の ID で続きを送ってもエラーになりません。サーバーは履歴のない新しいセッションとして処理し、続きを送った後のイベント数は4件でした。応答のエラーからは、履歴が消えたことが分かりません。SQLite では、再起動後も4件が残り、続きを送ると8件になりました。

## 1-2 インメモリの記憶の検索
### 手順
`InMemoryMemoryService` に記憶を1件書き込み、次の6つの条件で検索しました。結果は、「結果」の表に示します。

- M-1: 「領収書の宛名」で検索する
- M-2: 言い換えで検索する
- M-3: 別の `user_id` で検索する
- M-4: 別のエージェント（`app_name`）から検索する
- M-5: サービスを作り直して検索する
- P-1: 英語の文を書き込んだプロセスを終了し、別のプロセスから検索する

M-2 から M-5 の「見つからない」は、日本語では何を検索しても見つからないため、それだけでは分離や消失を確かめたことになりません。そこで、想定なしの対照として、英語の文でも M-1 から M-5 と同じ検索をしました（P-1 は英語の文での確認です）。事前の想定は6件です。

:::details 実行したコマンドと結果の JSON（抜粋）
```bash
cd shared/expense
uv run python -m experiments.memory_ops run
uv run python -m experiments.memory_ops report
```

```json
{
  "observed": {"M-1": "not_found", "M-2": "not_found", "M-3": "not_found", "M-4": "not_found", "M-5": "not_found"},
  "controls": {
    "en": {"M-1": "found", "M-2": "not_found", "M-3": "not_found", "M-4": "not_found", "M-5": "not_found"},
    "ja_exact_run": {"M-1": "found", "M-2": "not_found", "M-3": "not_found", "M-4": "not_found", "M-5": "not_found"}
  }
}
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

想定なしの対照として、M-1 から M-5 と同じ操作を、英語の文と、日本語の文の1つの塊で行いました。M-1 の検索の言葉だけが条件ごとに違います（英語は「receipt addressed」、日本語の塊は「宿泊先の領収書は会社名の宛名でもらうようにしている」）。

| 記憶の文と検索の言葉 | M-1 | M-2 | M-3 | M-4 | M-5 |
| --- | --- | --- | --- | --- | --- |
| 英語の文 | 見つかる | 見つからない | 見つからない | 見つからない | 見つからない |
| 日本語の文を、区切られた1つの塊で検索 | 見つかる | 見つからない | 見つからない | 見つからない | 見つからない |

英語の文では、同じ利用者と同じエージェントで見つかり、別の利用者、別のエージェント、サービスの作り直し後では見つかりませんでした。日本語の文も、区切られた1つの塊をそのまま検索すると見つかりました。

### 分かったこと
`InMemoryMemoryService` は、文を正規表現の `\w+` で語に区切り、語が完全に一致する記憶を返します。日本語は、読点や句点で区切られた塊が1つの語になるため、「領収書の宛名」のような塊の一部では一致しません。記憶はプロセスのメモリにあるので、書き込んだプロセスが終了すると使えません。

<br>

# 検証2 Firestore
## 検証の目的
Firestore をセッションと記憶の保存先にしたとき、再起動後に残るかを確認します。手元のエミュレータと実環境で結果が同じかも見ます。Firestore の記憶は日本語の検索で何も見つからないと想定されたため、英語の文と比べて原因を切り分けます。

## 2-1 再起動後の会話履歴
### 手順
検証1の再起動の手順で、セッションの保存先だけを Firestore にしました。タスクの保存先は、Firestore の実装がないため、インメモリのままです。手元のエミュレータと、Google Cloud 上の実環境の Firestore の両方で測りました。事前の想定は4件です（記憶の検索に関する想定は 2-2 に書きます）。

:::details 実行したコマンド
```bash
# エミュレータを起動する
docker run -d --rm --name fs-emu -p 8686:8686 \
  gcr.io/google.com/cloudsdktool/google-cloud-cli:emulators \
  gcloud emulators firestore start --host-port=0.0.0.0:8686

cd shared/expense
export FIRESTORE_EMULATOR_HOST=localhost:8686
uv run python -m experiments.firestore_ops run
uv run python -m experiments.firestore_ops report

# 実環境（データベースを Terraform で作り、測った後に削除する）
export TF_VAR_project_id=<PROJECT_ID>
terraform -chdir=../../articles/01-base-and-state/infra-firestore apply
GOOGLE_CLOUD_PROJECT=$TF_VAR_project_id \
  uv run python ../../articles/01-base-and-state/persistence.py firestore-real
terraform -chdir=../../articles/01-base-and-state/infra-firestore destroy
```
:::

### 結果
事前の想定4件は、すべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| F-1 | エミュレータで再起動し、セッションのイベントが残るか | 残る | 残る（4件） |
| F-2 | エミュレータで、同じ `contextId` で続きを送る | 履歴が引き継がれる | 引き継がれた（8件） |
| P-3 | 実環境で再起動し、セッションのイベントが残るか | 残る | 残る（4件） |
| P-4 | 実環境で、同じ `contextId` で続きを送る | 履歴が引き継がれる | 引き継がれた（8件） |

タスクはインメモリに置いたので、再起動で消えています。

:::details 結果の JSON（実環境、抜粋）
```json
{
  "target": "firestore-real",
  "sessions": {
    "before": {"events": 4, "task_found": true},
    "after_restart": {"events": 4, "task_found": false},
    "follow_up": {"error": false, "events": 8}
  }
}
```
:::

### 分かったこと
Firestore にセッションを置くと、再起動後もイベントが残り、続きを送ると履歴が引き継がれました。手元のエミュレータと実環境で、結果は同じでした。

## 2-2 Firestore の記憶の検索
### 手順
次の2つを確認しました。事前の想定は8件です。

1. エミュレータで、検証1-2と同じ5つの条件（M-1 から M-5）で、日本語の記憶を検索します。
2. 英語の文と日本語の文を、それぞれ1つのプロセスで書き込み、そのプロセスを終了します。その後で起動した別のプロセスから検索し、見つかった記憶の数と、保存先の文書の数を数えます。英語の文を使うのは、日本語で見つからない原因が、保存されていないことなのか、検索で一致しないことなのかを切り分けるためです。

### 結果
8件の想定は、すべて結果と一致しました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| M-1 | 「領収書の宛名」で検索 | 見つからない | 見つからない |
| M-2 | 言い換えで検索 | 見つからない | 見つからない |
| M-3 | 別の `user_id` で検索 | 見つからない | 見つからない |
| M-4 | 別のエージェントから検索 | 見つからない | 見つからない |
| M-5 | サービスを作り直して検索 | 見つからない | 見つからない |
| P-2 | エミュレータで英語の文を書き込み、別のプロセスから検索 | 見つかる | 見つかった（1件） |
| P-5 | 実環境で英語の文を書き込み、別のプロセスから検索 | 見つかる | 見つかった（1件） |
| P-6 | 実環境で日本語の文を書き込み、保存先の文書を数える | 保存されない | 0件 |

日本語では、何を検索しても見つかりませんでした。保存先の文書を数えると、英語の文は1件、日本語の文は0件でした。エミュレータと実環境で結果は同じです。

:::details 結果の JSON（実環境、抜粋）
```json
{
  "memory": {
    "en": {"write": {"written": true}, "search_after_restart": {"found": 1, "documents": 1}},
    "ja": {"write": {"written": true}, "search_after_restart": {"found": 0, "documents": 0}}
  }
}
```
:::

想定なしの対照として、検証1-2と同じ5つの操作を、英語の文と、日本語の文の1つの塊で行いました（エミュレータ）。

| 記憶の文と検索の言葉 | M-1 | M-2 | M-3 | M-4 | M-5 |
| --- | --- | --- | --- | --- | --- |
| 英語の文 | 見つかる | 見つからない | 見つからない | 見つからない | 見つかる |
| 日本語の文を、区切られた1つの塊で検索 | 見つからない | 見つからない | 見つからない | 見つからない | 見つからない |

英語の文は、サービスを作り直した後（M-5）も、保存先にデータが残っているので見つかります。別の利用者と別のエージェントからは見つかりません。日本語の文は、塊を指定しても見つかりません。検索に複合インデックスは要りませんでした。

### 分かったこと
日本語が保存されなかった理由は、実装にありました。結果を見たあとに `FirestoreMemoryService`（`google-adk` 2.15.1）のソースを読むと、キーワードを次のように抜き出しています。

```python
words = re.findall(r"[A-Za-z]+", text.lower())
```

英字だけが対象で、キーワードが1つもない文は保存されません。日本語だけの文は、記憶に残らないことになります。ソースのコメントには、キーワードから除く語（stop words）の既定が「英語の一般的なリスト」と書かれています。公式ドキュメントでは、英字以外の文がどう扱われるかの記載を確認できませんでした。これは、このクラスの実装上の動作で、英語の文で使う前提の作りだと考えられます。

<br>

# 検証3 マネージドの Sessions と Memory Bank
## 検証の目的
Agent Runtime に、マネージドの Sessions と Memory Bank を使うエージェントをデプロイし、インスタンスの停止と起動、再デプロイのあとに、会話履歴と記憶が残るかを確認します。残った記憶を、日本語の質問で取り出せるかも確認します。

## 3-1 デプロイの設定
`SESSION_BACKEND` と `MEMORY_BACKEND` は、この検証用のエージェントに用意した環境変数です。`managed` と `memory_bank` を指定してデプロイしました。起動ログで、`VertexAiSessionService` と `VertexAiMemoryBankService` が使われていることを確認しています。

:::details 起動ログ（抜粋）
```text
INFO sample_agent.server: session_service: VertexAiSessionService
INFO sample_agent.server: memory_service: VertexAiMemoryBankService
INFO sample_agent.server: ADK app is ready
INFO:     Application startup complete.
```
:::

エージェントには ADK の `PreloadMemoryTool` を追加しました。このツールは、モデルを呼ぶ前に利用者の発言で記憶を検索します。記憶の生成は、次の API を呼んだときだけ行いました。

:::details 記憶の生成と検索の呼び出し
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
会話履歴に関する事前の想定4件は、すべて結果と一致しました。言い換え検索の想定1件は、3-4 で扱います。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| C-1 | 再起動後にセッションを取得 | 残る | 残る（2件） |
| C-2 | 同じセッションで合言葉を質問 | 答える | 答える |
| C-3 | 別の `user_id` でセッションを取得 | できない | できない（`FAILED_PRECONDITION`、メッセージは `does not belong to user`） |
| C-4 | 再デプロイ後にセッションを取得 | 残る | 残る（4件） |

件数が2件から4件に増えたのは、合言葉の質問と応答が追加されたためです。再デプロイは同じランタイムの更新で、ランタイムを削除した場合は確かめていません。

:::details 結果の JSON（抜粋）
```json
{
  "after_restart": {"events": 2, "session_returned": true, "answer": "青いクジラ",
                    "after_answer": {"events": 4, "session_returned": true}},
  "other_user": {"error": "... Session ... does not belong to user u-other. ... FAILED_PRECONDITION"},
  "after_redeploy": {"events": 4, "session_returned": true}
}
```
:::

### 分かったこと
マネージドの Sessions に置いたセッションは、インスタンスの停止と起動の後も、再デプロイの後も残りました。セッションは `user_id` と対で管理され、別の `user_id` からは取得できません。

## 3-3 再起動と再デプロイのあとの記憶
### 手順
1. 領収書の文を含む4つの文を、1文ずつ別のセッションとして記憶に生成させます（`memory`）。
2. 記憶の数が変わらなくなるまで、30秒おきに一覧を取得します。
3. 何も送らずに約15分待ち、インスタンスが停止したことをログで確認します。
4. 再起動後に、記憶を作った利用者の記憶を一覧で取得し、新しいセッションで言い換えの質問をします。
5. 同じランタイムを再デプロイし、4と同じ確認をします。

事前の想定は3件です（P-7 から P-9）。結果は、「権限を足したあとの結果」の表に示します。

:::details 実行したコマンド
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
手順1で、書き込みの API は成功しているのに、記憶にならない文が出ることがありました。あるデプロイでは、領収書の文と定例会議の文が記憶にならず、生成されたのは昼食と通勤の2件だけで、2分以上待っても増えませんでした。

ランタイムのログには、記憶にならなかった文の時刻に、次のエラーが出ていました（プロジェクト番号は伏せています）。

```text
ERROR google_adk...vertex_ai_memory_bank_service: Background ingest_events task failed: 403 PERMISSION_DENIED.
  Permission 'aiplatform.memories.generate' denied on resource 'projects/<N>/locations/us-central1/reasoningEngines/<ID>'
```

記憶の生成は ADK の中でバックグラウンドに実行され、失敗は API の戻りには現れず、ランタイムのログにだけ残ります。

同じランタイムで、セッションの作成や質問が `FAILED_PRECONDITION` や `'str' object has no attribute 'get'` で失敗することもありました。後者は、SDK がエラーの応答を文字列のまま受け取って落ちるもので、本当のエラーはランタイムのログにありました。ログには `aiplatform.sessions.get`、`aiplatform.sessions.create`、`aiplatform.sessionEvents.append`、`aiplatform.sessionEvents.list`、`aiplatform.memories.retrieve` の権限拒否が出ています。

### 原因の確認
拒否された権限を調べると、ランタイムが使うサービスアカウントのロール `roles/aiplatform.user` には、これらの権限が含まれていませんでした。Google が管理するサービスエージェント用のロール `roles/aiplatform.reasoningEngineServiceAgent` には、すべて含まれています。

:::details 権限がロールに含まれるかの確認
```bash
gcloud iam roles describe roles/aiplatform.user --format=json \
  | python3 -c "import json,sys; p=json.load(sys.stdin)['includedPermissions']; \
print([x for x in p if 'ession' in x or 'emories' in x])"
# 結果: aiplatform.sessions.run などだけ。sessions.get、sessionEvents.append、memories.generate などは含まれない
```
:::

不足していた権限が原因かを確かめるために、ランタイムのサービスアカウントに次の6つの権限だけを持つカスタムロールを付ける前と後で、同じ操作を8回ずつ実行して比べました。1回の操作は、次の3つです。

1. セッションを作る
2. セッションを取得する
3. 「こんにちは」と質問する（`PreloadMemoryTool` が記憶を検索する）

- `aiplatform.sessions.get`
- `aiplatform.sessions.create`
- `aiplatform.sessionEvents.list`
- `aiplatform.sessionEvents.append`
- `aiplatform.memories.retrieve`
- `aiplatform.memories.generate`

| 条件 | 操作の数 | 失敗した操作 | ログの権限エラー |
| --- | --- | --- | --- |
| 6つの権限なし | 22 | 3 | 3行（`sessions.create` 1、`sessionEvents.append` 2） |
| 6つの権限あり | 24 | 0 | なし |

権限なしの1回目は、セッションの作成で失敗したため、残りの2操作を実行していません。

:::details 権限を足した手順と確認の結果
```bash
gcloud iam roles create labA01SessionsMemory --project=<PROJECT_ID> \
  --title="lab a01 sessions memory" \
  --permissions=aiplatform.sessions.get,aiplatform.sessions.create,aiplatform.sessionEvents.list,aiplatform.sessionEvents.append,aiplatform.memories.retrieve,aiplatform.memories.generate
gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member=serviceAccount:<サービスアカウント> \
  --role=projects/<PROJECT_ID>/roles/labA01SessionsMemory --condition=None
```

```text
# 権限なし（失敗した操作のみ）
create: FAILED_PRECONDITION / ask: AttributeError: 'str' object has no attribute 'get'（2回）
# 権限あり
{'create': 'ok', 'get': 'ok', 'ask': 'ok'}  × 8
```
:::

権限を足すと、失敗が消えました。足りなかった権限が、失敗の原因です。ただし、権限が足りないのに大半の呼び出しが通る理由は、確認していません。

公式ドキュメントの [Agent Runtime のセットアップ](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup)には、カスタムのサービスアカウントには `roles/aiplatform.user` が必要になる可能性が高く、エージェントのコードが必要とするほかのロールも付ける、と書かれています。Sessions と Memory Bank を使うときに必要な権限は、このページや Sessions、Memory Bank の IAM のページでは確認できませんでした。

### 権限を足したあとの結果
権限を足した状態で、手順1から5を実行しました。表のうち、事前の想定があるのは P-7 から P-9 の3件で、3件とも結果と一致しました。「想定なし」の行は、想定を書いていない確認です。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| （想定なし） | 4文を記憶に生成 | なし | 4文とも成功。記憶は4件で、すべて英語の文 |
| P-7 | 再起動後に記憶を一覧で取得 | 停止前と同じ事実が返る | 停止前と同じ4件 |
| P-8 | 再デプロイ後に記憶を一覧で取得 | 停止前と同じ事実が返る | 停止前と同じ4件 |
| P-9 | 再起動後の新しいセッションで言い換えて質問 | 答えに「会社名」を含む | 含む |
| （想定なし） | 再起動後・再デプロイ後のセッション | なし | 再起動後は2件（合言葉の質問の後は4件）、再デプロイ後は4件。別の `user_id` では `FAILED_PRECONDITION` |

ランタイムのログには、権限エラーも `Background ingest_events task failed` も出ませんでした。停止のログ（`Shutting down`）の後に、起動し直した別のプロセスが応答しています。

:::details 停止と起動のログ（抜粋）
```text
INFO:     Shutting down                        # 約15分何も送らなかった後の停止
...
INFO sample_agent.server: session_service: VertexAiSessionService   # 再起動後の起動
INFO sample_agent.server: memory_service: VertexAiMemoryBankService
INFO sample_agent.server: ADK app is ready
...
INFO sample_agent.server: ADK app is ready                          # 再デプロイ後の起動
```
:::

生成された記憶は、日本語の文を英語の文にしたものでした。日本語のまま保存されることもあり、3-4 の日本語で保存された例では、通勤の1件だけが英語で、残りの3件は日本語でした。

:::details 結果の JSON（抜粋）
```json
{
  "memories_before": {
    "facts": [
      "I commute by bicycle and only use the bus on rainy days.",
      "I dislike spicy food, so I always choose to eat udon for lunch.",
      "I have a regular meeting every Tuesday afternoon and reserve a small meeting room.",
      "When on a business trip to Osaka, I make sure to get the accommodation receipt addressed to my company."
    ],
    "answer": "大阪に出張する際は、会社の宛名で宿泊の領収書（レシート）をもらうようにしていました。"
  },
  "memories_after_restart":  {"facts": "停止前と同じ4件", "answer": "過去の会話によると、大阪に出張する際は、宿泊施設のレシートを会社宛て（会社名義）でもらうようにしています。"},
  "memories_after_redeploy": {"facts": "停止前と同じ4件", "answer": "過去の会話によると、大阪に出張する際は、会社宛ての宿泊レシートをもらうようにしていました。"}
}
```
:::

再デプロイ後の答えには、判定の基準にした「会社名」の文字列は含まれていませんが、会社宛てという同じ内容を答えています。

### 分かったこと
権限を足すと、4文とも記憶になり、再起動後も再デプロイ後も同じ4件が残りました。記憶の生成には、サービスアカウントに `memories.generate` などの権限が必要で、足りないと API が成功しても記憶になりません。

## 3-4 Memory Bank の言い換え検索
### 手順
領収書の文と無関係な3つの文を記憶させ、言い換えの質問で検索します。ADK 経由の検索結果には距離が含まれないため、Memory Bank の API でも検索して距離を取得しました。この検索は、インスタンスを停止させる前に行っています。

### 結果
事前の想定1件（C-5）は、外れました。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| C-5 | 無関係な記憶と一緒に入れ、言い換えで検索して、領収書の記憶が1位に返るか | 1位に返る | 3位（上位3件が同じ距離）。外れ |

記憶が日本語で保存されたデプロイでは、4件が生成され、通勤の記憶だけが英語で保存されました。言い換えで検索した結果は次のとおりです。距離は小さいほど近いことを表します。

| 順位 | 記憶 | 距離 |
| --- | --- | --- |
| 1 | 昼食（日本語） | 1.0328 |
| 2 | 定例会議（日本語） | 1.0328 |
| 3 | 領収書（日本語） | 1.0328 |
| 4 | 通勤（英語） | 1.0463 |

日本語の3件は、距離が同じです。後から「通勤の方法」「昼食の好み」「量子力学」で検索しても、同じ値でした。一方で、英語の質問「how do I commute to work」では、英語の通勤の記憶が距離0.8433で1位になりました（ここまでの追加の検索は、想定なしです）。

:::details 結果の JSON（抜粋）
```json
{
  "レシートの名義はどうしていたか": [1.032763, 1.032763, 1.032763, 1.046251],
  "通勤の方法": [1.032763, 1.032763, 1.032763, 1.046251],
  "how do I commute to work": [0.843276, 1.115647, 1.115647, 1.115647]
}
```
:::

記憶が4件とも英語で保存されたデプロイ（3-3）でも、同じ言い換えの質問で検索しました。距離は一律にはならず、領収書の記憶は2位でした。「領収書の宛名」で検索しても、同じ順位と距離でした。

| 順位 | 記憶 | 距離 |
| --- | --- | --- |
| 1 | 昼食（英語） | 1.0061 |
| 2 | 領収書（英語） | 1.0078 |
| 3 | 通勤（英語） | 1.0488 |
| 4 | 定例会議（英語） | 1.0593 |

### 分かったこと
記憶が日本語で保存されると、質問の内容に関係なく同じ距離になり、内容の近い順に並びませんでした。英語で保存されると距離に差は出ましたが、領収書の記憶が1位にはなりませんでした。記憶が複数あると、目的の記憶が選ばれるとは限りません。記憶が1件だけだと、全件が返るので動いているように見えます。

<br>

# 検証4 埋め込みモデルの比較
## 検証の目的
検証3で見つかった「日本語の記憶の距離が区別されない」原因が、埋め込みモデルにあるかを確認します。

## 手順
Memory Bank の埋め込みモデルは、指定しないと `text-embedding-005` になります（SDK の説明は "If not set, the Memory Bank will use the default embedding model `text-embedding-005`." で、未指定なら既定のモデルを使うという意味です）。日本語の距離が区別されない原因は、このモデルではないかと推測し、`text-multilingual-embedding-002` と比べました。

1. Terraform で、コードを持たない Agent Engine を2つ作ります。一方は既定のモデル、もう一方は `text-multilingual-embedding-002` を指定します。
2. 同じ日本語の4文を、`memories.create` で直接登録します。記憶の生成結果が条件ごとに変わらないようにするためです。
3. 5つの質問で検索し、距離の順位を比べます。

:::details Terraform の定義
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
```bash
export TF_VAR_project_id=<PROJECT_ID>
terraform -chdir=articles/01-base-and-state/infra init
terraform -chdir=articles/01-base-and-state/infra apply
(cd agents/sample_agent && uv run python ../../articles/01-base-and-state/embedding_compare.py)
terraform -chdir=articles/01-base-and-state/infra destroy
```
:::

## 結果
事前の想定4件は、すべて結果と一致しました。ただし、この想定は検証3の結果を見たあとに書いています。

| 項目 | 操作 | 想定 | 結果 |
| --- | --- | --- | --- |
| E-1 | 既定のモデルで、日本語4件の距離が、質問を変えても区別されないか | 区別されない | 区別されない（5つの質問すべてで4件とも1.0328） |
| E-2 | 多言語のモデルで、言い換えの質問で領収書の記憶が1位になるか | 1位になる | 1位（0.747） |
| E-3 | 多言語のモデルで、4件の距離がすべて異なる値になるか | すべて異なる | すべて異なる |
| E-4 | 多言語のモデルで、「通勤の方法」「昼食の好み」「会議室の予約」で、対応する記憶が1位になるか | すべて1位 | すべて1位 |

質問ごとの距離は、次のとおりです。

| 質問 | `text-embedding-005` | `text-multilingual-embedding-002` |
| --- | --- | --- |
| レシートの名義はどうしていたか | 4件とも1.0328 | 領収書が1位（0.747、2位は0.912） |
| 通勤の方法 | 4件とも1.0328 | 通勤が1位（0.666、2位は0.868） |
| 昼食の好み | 4件とも1.0328 | 昼食が1位（0.661、2位は0.870） |
| 会議室の予約 | 4件とも1.0328 | 会議が1位（0.626、2位は0.850） |

環境を作り直して実行しても、同じ値でした。

:::details 結果の JSON（抜粋）
```json
{
  "default": {
    "レシートの名義はどうしていたか": [["meeting", 1.0328], ["commute", 1.0328], ["receipt", 1.0328], ["lunch", 1.0328]]
  },
  "multilingual": {
    "レシートの名義はどうしていたか": [["receipt", 0.747], ["lunch", 0.912], ["commute", 0.924], ["meeting", 0.936]]
  }
}
```
:::

関係のない質問「量子力学」でも、多言語のモデルは4件を返し、距離は0.979以上でした。この呼び出し（`top_k=10`）では、無関係な記憶も結果に含まれます。

## 分かったこと
差はモデルの指定だけで生じているので、日本語の記憶が区別されない原因は、既定のモデルの側にあると考えています。モデルの内部で何が起きているかは調べていません。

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
| インメモリの記憶の日本語検索 | 区切り記号の間の塊が一致しないと見つからない |
| Firestore の記憶の日本語検索 | 英字のない文は保存されない |
| Memory Bank の日本語検索 | 既定のモデルでは距離が区別されず、多言語のモデルでは区別される |

事前の想定は、各検証で書いた件数を合わせて36件でした。34件が当たり、外れた2件は、どちらも日本語の記憶の検索です。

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
会話履歴と記憶は、保存先によって、再起動後の残り方も日本語での扱いも違います。外れた想定は、どちらも日本語の記憶の検索でした。「保存できて、検索の API が成功する」ことと、「目的の記憶が見つかる」ことは別だと理解しました。記憶を使うときは、使う言語の文で、複数の記憶を入れて確かめる必要があります。

<br>

# 運用上の考慮点
- インメモリの保存先は、履歴が消えてもエラーが出ません。インスタンスが0台になる構成では、停止のたびに会話を忘れます。
- 日本語で記憶を使う場合は、保存できることとは別に、検索で目的の記憶が上位になるかを確かめる必要があります。複数の記憶を入れて確かめないと、1件が返るだけで動いているように見えます。
- 検索は、無関係な記憶も返すことがあります。距離による絞り込みが必要かどうかは、確かめていません。
- 埋め込みモデルは、Memory Bank を作るときに指定しました。作成後に変更できるかは確かめていません。
- Agent Runtime で Sessions と Memory Bank を使うときは、ランタイムのサービスアカウントに、`roles/aiplatform.user` のほかに、検証3の6つの権限が必要でした。足りないと、一部の呼び出しだけが403で失敗します。クライアントには `FAILED_PRECONDITION` や `AttributeError` として見えるため、ランタイムのログで本当のエラーを確認します。
- 記憶の生成は、権限エラーなどで失敗しても、`async_add_session_to_memory` は成功を返します。生成された記憶を一覧で取得するか、ランタイムのログで `Background ingest_events task failed` を確認する必要があります。
- Memory Bank は、日本語の文を英語の文にして記憶することがありました。日本語の質問で検索したときの距離にも影響します。

確かめていないことは次のとおりです。

- 記憶の件数が多い場合の検索の精度
- 多言語の埋め込みモデルを指定した Memory Bank を、エージェントに組み込んだ場合の動き
- ADK 標準の実装以外の保存先（Redis など）

<br>

# おわりに
ADK のエージェントの会話履歴と記憶は、保存先によって、再起動後の残り方も日本語での扱いも違うことを、実際に検証して確認しました。保存先は、ADK と a2a-sdk が公式に提供する実装から選んだもので、すべての保存先を網羅してはいません。

次の記事では、専門エージェントを同じプロセスで呼ぶ場合と、別のプロセスにして呼ぶ場合の違いを扱います。

<br>

# 参考リンク
- [ADK のセッション・状態・記憶の概要](https://adk.dev/sessions/)
- [ADK の Session と SessionService](https://adk.dev/sessions/session/)
- [ADK の Memory](https://adk.dev/sessions/memory/)
- [Agent Runtime のセットアップ（Google Cloud）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup)
- [Agent Runtime の概要（Google Cloud）](https://docs.cloud.google.com/agent-builder/agent-engine)
