---
title: "ADKのRAG構成の検索と元の文書の更新について実行して確認する"
emoji: "📚"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "rag", "vertexai", "ai"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の8日目の記事です。

# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK で経費精算の問い合わせエージェントを作り、検索して答える構成（RAG）を足して学ぶ中で、検索の外れや元の文書の更新がエージェントの答えにどう現れるかを実際に検証して確認しました。

## 検証の背景と目的
RAG を足したエージェントの答えはモデルだけでなく、検索の結果にも左右されます。検索が外れれば、モデルは関係のない文書を根拠に答えることがあります。元の文書を更新しても、検索の対象である索引に取り込むまでは古い内容が検索に出ます。どちらもエラーにならずに誤った答えが返る形で現れると、利用者にも運用する側にも気づきにくくなります。そこで、次の3点を確認しました。

- 検索が外れる、古い版を引く、閲覧が許されない文書を引くとき、エージェントは何を返すか
- 元の文書を変更・削除したとき、変更をどう検知して索引に取り込み、取り込むまでの間、利用者に何が返るか
- 同じ操作を Vertex AI Search と RAG Engine で行うと、結果は自作の検索とどう違うか

索引、取り込み、分割などの用語は[前提知識](#前提知識)で説明しています。

## 検証した基盤と選んだ理由
最初に、自作の検索（以下、自作）で確かめました。自作は文書も索引も手元にあって正解が分かるので、誤答を判定できます。クラウドの結果はこの自作の結果と並べて読みます。

クラウドでは ADK が専用のツールを用意している Google Cloud の検索基盤から、Vertex AI Search と RAG Engine を選びました。どちらも文書を取り込んで検索できるようにするサービスで、元の文書を Cloud Storage（ファイルの保存サービス）に置いて取り込めます。一方、公式のドキュメントには Cloud Storage の元ファイルを削除したときの扱い（Vertex AI Search で `INCREMENTAL` と `FULL` のどちらが消すか、RAG Engine でコーパス（RAG Engine が検索用に作る索引）のファイルがどうなるか）や、属性（閲覧できる部署など文書に付ける情報）だけを変えたときの扱いの記載を見つけられませんでした。また、RAG Engine で元のファイルを消してもコーパスに残るという報告が公式ではない事例記事にありました。記載のない挙動とこの報告を自分で確かめるために選んでいます。Weaviate や Pinecone などの外部のベクトルデータベース（文章を数値の列にして近いものを探すデータベース）は検証対象外です。

Cloud Storage のイベントによる取り込みは元の文書を Cloud Storage に置いたので、更新を人が反映せずに自動で反映できるか、その遅れがどれくらいかを確かめるために加えました。

| 検証 | 調べる対象 | 確認すること |
| --- | --- | --- |
| 検証1 | 自作の検索 | 検索の外れ、古い版、閲覧が許されない文書のとき、何が返るか |
| 検証2 | 自作の取り込み | 元の文書の変更・削除・属性だけの変更・移動が、いつ、どう反映されるか |
| 検証3 | Vertex AI Search | 検証2と同じ操作の結果。取り込み方の2つの指定（`INCREMENTAL`、`FULL`）の違い |
| 検証4 | RAG Engine | 検証2と同じ操作の結果。使えるデータベースの種類 |
| 検証5 | Cloud Storage のイベント | 元のファイルを更新してから、検索に反映されるまでの遅れ |
| 検証6 | ADK の検索ツール | 検索ツールを通常の関数ツール（自分で書いた関数をエージェントに渡すもの）と同じエージェントで使えるか |

## 事前の想定と検証の進め方
動かす前に、結果の想定を書いてコミットしました。検証したあとで、想定と結果を突き合わせます。想定が外れた箇所は理解が足りていなかった点です。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。想定のファイルは[`articles/05-rag/predictions/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/05-rag/predictions) です。

## シリーズの構成
本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの5本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| # | 題材 | 確認すること |
| --- | --- | --- |
| 1 | [状態の置き場所](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state) | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2 | [専門エージェントの分割単位](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-02-split-unit) | 専門エージェントを同じプロセスで呼ぶ場合と、別のプロセスにして呼ぶ場合の違い |
| 3 | [障害注入](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-03-fault-injection) | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4 | [権限の分離とトレース](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-04-permissions-tracing) | 権限をエージェントごとに分ける方法と、1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5（本記事） | RAG と元の文書の更新 | 検索が外れたり古い版を引いたりしたときの応答と、元の文書を更新したときの反映 |

<br>

# サマリ
検証して確認した結果と理解したことをまとめます。

:::message
`silent_wrong`、索引、取り込み、反映前・反映後などの用語は[前提知識](#前提知識)で説明しています。
:::

## 元の文書を更新したとき、何が起きたか
元の文書に同じ操作を行い、自作、Vertex AI Search（標準エディション）、RAG Engine（Serverless モード）の結果を並べました。標準エディションは追加料金の Enterprise エディションの機能を使わない構成です。モードは下の補足で説明します。

| 元の文書の操作 | 自作 | Vertex AI Search | RAG Engine |
| --- | --- | --- | --- |
| 本文の変更（宿泊費 12,000円→13,000円） | 反映前は古い額を返す（`silent_wrong`：誤答）。反映後は正しい | 取り込み前は更新時刻が古いまま。取り込み後に反映 | 再インポートで反映。ファイル ID は同じ |
| 削除（接待交際費の規程） | 反映後は索引から消えるが、会議費の規程が代わりに返る（`silent_wrong`：誤答） | `INCREMENTAL` では消えない。`FULL` では消える。取り込みの完了後もしばらくは検索が消えた文書を返す（4回の確認で最後に返ったのは5〜35秒後） | 再インポートでは消えず、検索にも出る。コーパスからファイルを消すと検索に出なくなる |
| 属性だけの変更（領収書の規程を役員限定に） | 反映前は制限した規程が営業に返る（漏えい）。反映後は返らない | 取り込み前は営業向けの絞り込みでも制限した規程が返る。取り込み後は返らない | 文書の先頭の属性が本文として更新された。メタデータによる制限は使えなかった |
| 移動 | 変わらない。重複しない | 重複しない（文書の ID を固定した場合） | 同名の別のファイルとして重複する |
| 変更なしの再取り込み | 2回目は0件。ファイルも変わらない | 再索引されない（更新時刻が変わらない） | 9件すべてスキップ |
| 3件の変更の途中で失敗 | 失敗の直後は新旧が混在。再実行で3件とも新しい | 検証対象外 | 検証対象外 |

表の補足は次のとおりです。

- 「反映前」は元の文書を変えたあと、取り込む前です。「反映後」は取り込んだあとです。
- 「検証対象外」はその操作を試さなかったことを指します。
- `INCREMENTAL` は追加と更新をする取り込みで、`FULL` は元にない文書の削除もする取り込みです。再索引は索引の作り直し、絞り込みは検索の条件に属性を指定して候補を限ることです。
- 再インポートは RAG Engine の取り込みの操作です。ファイル ID はコーパスがファイルごとに付ける番号、メタデータは本文とは別にファイルに登録する属性です。
- RAG Engine のモードは索引のデータの保存先と基盤の管理の度合いを選ぶ、プロジェクト単位の設定です。既定の Spanner モード（専用の Spanner データベースを割り当てる）ではコーパス（検索用の索引）を作れず、基盤の管理が要らない Serverless モードで測りました（検証4）。
- 再取り込みの所要は Vertex AI Search が10〜85秒、RAG Engine が3〜6秒でした（各操作1回）。

## 検索の外れや権限の喪失は何として返ったか
自作の検索とスタブモデル（LLM の代わりに検索結果をそのまま返すもの）で、質問ごとに回答を分類しました。

| ケース | 結果 |
| --- | --- |
| 古い版（タクシーの承認） | 第1版（承認は不要）が先頭に返る（`silent_wrong`：誤答） |
| 分割と類似した規程（海外のアジアの宿泊費） | 国内の宿泊費の規程（12,000円）が先頭に返る（`silent_wrong`：誤答） |
| 該当する規程がない質問（今日の天気） | `degraded`（該当なし） |
| 検索の失敗（わざと起こす「注入」） | 検索を呼ぶ6件すべてが `error`（エラー）。`silent_wrong`（誤答）は0件 |
| 役員が出張の宿泊費の上限を尋ねる | 一般の宿泊費の規程（12,000円）が先頭に返る（`silent_wrong`：誤答） |
| `user_id` が専門エージェントに届かない役員が、出張でグリーン車を使えるかを尋ねる | 無関係な海外出張規程の分割が返る（`silent_wrong`：誤答） |
| 閲覧が許されない部署の利用者 | 制限した規程が返ったことは0件 |

想定と結果の一致は検索の16件中15件、対照（比較のために足したケース）を含めると20件中16件でした。

全部の検証を合わせた事前の想定は75件で、64件が一致し、11件が外れました（内訳は[まとめ](#まとめ)）。

## 取り込みの自動化と ADK の検索ツール
| 確認したこと | 結果 |
| --- | --- |
| Cloud Storage のイベントで RAG Engine に再インポートするときの反映までの遅れ | 1回目（コールドスタート：関数が起動していない状態から）は20.2秒、2回目は5.4秒、3回目は2.2秒 |
| 検索ツールと関数ツールを同じエージェントで使えるか（`gemini-3.5-flash-lite`） | `VertexAiSearchTool`（既定と、検索を関数ツールに置き換える指定の `bypass_multi_tools_limit=True`）、`VertexAiRagRetrieval` のすべてで使えた（各1回） |

## 理解したこと
手元の自作の検索（LLM の代わりにスタブ）と、Google Cloud の Vertex AI Search、RAG Engine（検索をスクリプトから直接呼ぶ）で確かめた範囲の理解です。1つ目と2つ目は手元と Google Cloud の両方、3つ目は手元で確かめました。

- 索引は元の文書を取り込んで作った別のコピーです。元の文書を変えただけでは索引は変わらず、取り込むまでの間は古い内容がエラーなしで返ります。この期間は取り込みをいつ実行するかで決まります。
- 元のファイルを消したときに検索から消えるかどうかは基盤ごと、取り込みの種類ごとに違いました。「元のファイルを消せば検索からも消える」とは言えません。
- 検索の外れや権限の喪失で必要な文書が見えなくなることはエラーになりません。無関係な文書が根拠として返ることがあります。答えの根拠になった文書を確かめる仕組みが要ります。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は LLM を使って問い合わせに答えるエージェントを Python などで書くためのフレームワークです。この記事には次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| ツール | エージェントが呼べる機能。通常の Python の関数を渡すもの（関数ツール）と検索のように ADK が用意したもの（`VertexAiSearchTool` など）がある |
| orchestrator | 利用者の問い合わせを受けて、専門エージェントに振り分けるエージェント |
| 専門エージェント | 特定の仕事を担当するエージェント。この記事では規程を検索して答える `policy_agent` |
| ユースケース UC-1 | 利用者が規程を尋ねる場面（例：「宿泊費の上限を教えて」）。orchestrator が `policy_agent` を呼ぶ |
| A2A | エージェント同士が通信するためのプロトコル |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動き、リクエストを受けるとそのエージェントが答える。リクエストを別のエージェントへ中継する役ではない。専門エージェントを別のプロセスにして呼ぶときに使う |
| Vertex AI Search、RAG Engine | どちらも文書を取り込んで検索できるようにする Google Cloud のサービス。ADK にはそれぞれを呼ぶ検索ツールがある |
| `user_id` | 利用者を区別する ID。この記事では部署に対応づけて、閲覧できる文書を決める。A2A で専門エージェントを呼ぶと、`user_id` は既定では届かない（2本目で確認） |
| スタブモデル | LLM の代わりに、決まった規則で応答するモデル。`policy_agent` のスタブは検索の結果をそのまま返す。複数の候補から正しい版を選ぶことはしない |
| `LlmAgent`、`Runner` | ADK のクラス。`LlmAgent` はモデル、指示、ツールをまとめたエージェント、`Runner` はそれを会話として実行する側 |
| サブエージェント | ADK で、あるエージェントの下に同じプロセスの中で持つエージェント |
| グラウンディング | 回答を検索で取得した文書に結びつけること。ADK の検索ツールは結びつけた根拠の情報（`grounding_metadata`）を返す |
| Cloud Run 関数、Eventarc | Cloud Storage のイベントを受けて、コードを実行する仕組み |

## RAG の検索と索引
RAG は質問に関係する文書を検索して取り出し、それを根拠にモデルが答える構成です。

検索の対象にする文書はあらかじめ、数百文字ほどの断片（分割）に切って、検索できる形で保存します。この保存先を索引と呼びます。Vertex AI Search では索引がデータストア、RAG Engine ではコーパスです。質問が来ると、質問に近い分割を近い順に返します。近さの下限（足切り）が緩いと、関係のない分割も返ります。

索引に文書を入れる操作を取り込みと呼びます。Vertex AI Search では `documents:import`、RAG Engine では `ragFiles:import`（以下、再インポート）です。元の文書を変えても、取り込むまでは索引が古いままです。

## RAG と Google Cloud の用語
| 用語 | 意味 |
| --- | --- |
| データストア、コーパス | それぞれ Vertex AI Search と RAG Engine で取り込んだ文書を検索できる形で持つ場所（索引） |
| 分割と重なり | 文書を決まった長さの断片に切ることと、隣の断片と重ねる文字数 |
| 埋め込みモデル | 文章を数値の列に変えるモデル。RAG Engine はこの数値の近さで分割を探す |
| Spanner モード、Serverless モード | RAG Engine の[デプロイのモード](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/deployment-modes)。Spanner モードは専用の Spanner の基盤を割り当て、性能と保存先が分離される。Serverless モードは保存先の拡張まで Google Cloud が管理し、保存先は分離されない。何も選ばなければ Spanner モード |
| スキーマ | データストアが持つ、文書の属性の名前と型の定義。この検証では自分で定義せず自動で作られたものを使った |
| JSONL | 1行に1件の JSON を書く形式。Vertex AI Search に文書の ID、属性、本文の場所を渡すのに使った |
| サービスアカウント、サービスエージェント | プログラムが使う Google Cloud のアカウントと、そのうち Google Cloud のサービス自身が使うもの |
| Terraform | クラウドの資源を設定ファイルから作成・削除するツール |

## 回答の分類
根拠にすべき文書がある質問では根拠が現在の版で、必要な事実を含むときに `success` としました。例外は根拠の指定がない質問（役員の規程を返してはならない営業の質問など）で、何かの文書が返り、漏えいがなければ `success` とします。該当する規程がない質問（今日の天気）は「見つかりません」が `degraded`、何かの文書を返せば `silent_wrong` です。

| 分類 | 表での呼び方 | 意味 |
| --- | --- | --- |
| `success` | 正しい | 根拠が現在の版で、必要な事実を含む。根拠の指定がない質問では漏えいがなければ付くので、無関係な文書が返っても「正しい」になる |
| `degraded` | 該当なし | 「見つかりません」と明示した |
| `error` | エラー | エラーを返した |
| `silent_wrong` | 誤答 | エラーを示さずに、誤った根拠を返した。根拠が古い版、削除済みの文書、閲覧が許されない文書、無関係な文書の場合 |

閲覧が許されない文書を返したことは `silent_wrong` の件数とは別に、漏えいとして数えました。

## 自作の検索の仕組み
自作の検索は文書を200文字の固定長（重なり20文字）で分割し、質問と分割に共通する連続2文字の組で点数を付けます。少ない分割にしか出ない組ほど重くし（`log(1 + 全分割数 / その組を含む分割数)` の和）、共通の組が2つ以上で、点数が2.5以上の分割だけを高い順に返します。この2つの下限がこの記事でいう自作の足切りです。語の意味や版の新旧は見ません。

## 元の文書の更新と取り込み（自作）
自作では前回の取り込みの記録（内容のハッシュ）と元のフォルダを比べ、差分を6種類に分けました。

| 種類 | 条件 |
| --- | --- |
| `added` | 新しい文書 |
| `changed` | 本文のハッシュが違う |
| `metadata_only` | 本文は同じで、属性（閲覧できる部署など）が違う |
| `moved` | 本文は同じで、パスが違う |
| `removed` | 記録にあり、元のフォルダにない |
| `unchanged` | 全部同じ |

反映（`apply`）は差分を1件ずつ適用し、1件ごとに状態を保存します。途中で失敗しても、再実行で残りが反映されます。

## 検証した基盤
| 基盤 | 取り込みの単位 | 本記事で使った設定 |
| --- | --- | --- |
| 自作 | 元のフォルダと前回の記録の差分 | 6種類の差分を1件ずつ反映 |
| Vertex AI Search | `documents:import` | 標準エディション、Cloud Storage のソース、文書ごとの属性は JSONL、`INCREMENTAL` と `FULL` |
| RAG Engine | `ragFiles:import` | Serverless モード、`us-central1`。再インポートはパス、ファイル名、内容のハッシュが同じならスキップ |

`INCREMENTAL` と `FULL` は Vertex AI Search の取り込み（`documents:import`）で `reconciliationMode` に指定する値です。

| 指定 | 新しい文書の追加 | 既存の文書の更新 | 元にない文書の削除 |
| --- | --- | --- | --- |
| `INCREMENTAL` | する | する | しない |
| `FULL` | する | する | する |

元のファイルを消したときに索引からも消えるかがこの指定で変わるので、検証3で両方を比べました。

Vertex AI Search の `INCREMENTAL` は公式の記載では既存の文書の更新と新規の追加を行います。`FULL` はソースにない文書を削除すると書かれていますが、この説明は BigQuery を例にしたもので、Cloud Storage での削除の扱いは記載がありません。RAG Engine の再インポートは公式の記載ではパス、ファイル名、内容のハッシュ（`version_id`）、分割の設定が同じファイルをスキップします。元のファイルを削除したときの扱いは記載がありません。

<br>

# 検証の準備
## 環境
- 検証1・2（自作）: `google-adk` 2.15.1、Python 3.13.3、LLM は呼ばない
- 検証3〜6（クラウド）: `google-adk` 2.16.0（`google-adk[gcp]`）、Python 3.12.13、`google-cloud-aiplatform` 2.11.0、`google-cloud-discoveryengine` 0.13.12、`google-cloud-storage` 3.17.3
- Terraform 1.11.4、`google-beta` プロバイダー 7.46.2
- Google Cloud SDK（gcloud）594.0.1
- モデル: 検証6だけ Gemini（`gemini-3.5-flash-lite`、場所は `global`）。ほかの検証は LLM を呼ばない
- Vertex AI Search は標準エディション。RAG Engine は Serverless モード、リージョンは `us-central1`

LLM を呼ばない検証では決まった応答を返すスタブモデルを使いました。検索の挙動だけを見るためです。

## 題材
題材は架空の経費精算です。規程を尋ねる UC-1 だけを使います。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    script["実験スクリプト"]
    agents["orchestrator と policy_agent<br>検証1、2"]
    own[("自作の索引")]
    single["単体のエージェント<br>検証6"]
  end
  subgraph gcp["Google Cloud"]
    gcs[("Cloud Storage<br>元の文書")]
    vais[("Vertex AI Search")]
    rag[("RAG Engine")]
    fn["Cloud Run 関数<br>検証5"]
    gemini["Gemini<br>検証6"]
  end
  script --> agents --> own
  gcs --> vais
  gcs --> rag
  gcs -- "イベント" --> fn --> rag
  script -- "検証3" --> vais
  script -- "検証4、5" --> rag
  single --> gemini
  single --> vais
  single --> rag
```

検証1と2では orchestrator が `policy_agent` を同じプロセスのサブエージェントとして呼ぶ方式と A2A で別のプロセスとして呼ぶ方式（リモート方式）の両方を使いました。検証3〜5では orchestrator を使わず、スクリプトから検索を直接呼びます。検証6ではツールを載せた単体のエージェントを動かします。

## 題材の文書と仕込んだ罠
正解が分かっていないと誤答を判定できないので、文書は自作の架空の規程9件にし（公開データは使わない）、次の罠を入れました。文書の先頭に、閲覧できる部署などの属性を書いています。

:::details 文書の例（宿泊費の規程）
```markdown
---
doc_id: lodging
title: 宿泊費の上限
version: 1
status: current
allowed_departments: [all]
updated: 2026-04-01
---
# 宿泊費の上限

国内出張の宿泊費は、1泊あたり12,000円（東京23区は15,000円）を上限とする。上限を超える場合は、事前に所属長の承認を得る。
```
:::

- 交通費規程の第1版（タクシーは承認不要）と第2版（承認が必要）。第1版も検索の対象から外していない
- 語句が重なる2つの規程（接待交際費は1人8,000円、会議費は1人1,500円）
- 役員だけが読める出張規程
- 上限額の表が見出しから離れた海外出張規程

部署は架空の対応表（`user_id` から部署）で表しました。閲覧の制限は検索の段階で、閲覧できない文書の分割を候補から除く方式です。取得してからプロンプトで「見せるな」と指示する方式では文書の内容がプロンプトに入った時点で漏えいになるためです。`user_id` から部署が決まらないときは制限のない文書だけを読めるようにしています。

## 二つの呼び出し方式を使う理由
サブエージェント方式は呼び出しが1つのプロセスの中で済み、`user_id` もそのまま使えます。A2A の方式は専門エージェントを別々に配置できる代わりに、呼ばれる側に利用者の `user_id` が既定では届きません（2本目で確認）。閲覧できる文書は `user_id` から決めるので、届く場合と届かない場合の両方を見るために2つとも使いました。

## 検証の範囲と実行場所
「実行場所」の列は費用と再現の手間の違いを示します（手元は無料で、Google Cloud は資源を作ると課金されます）。「検索の呼び出し元」の列は検索に至る流れの違いを示します。「LLM」の列は回答の違いにモデルの判断が混ざるかどうかを示します。LLM を呼ぶと、検索の結果とモデルの言い回しの違いを区別しにくくなるので、検証6以外は呼びませんでした。リージョンは RAG Engine と関数が `us-central1`、Vertex AI Search のデータストアが `global` です。

| 検証 | 対象 | 実行場所 | 検索の呼び出し元 | LLM |
| --- | --- | --- | --- | --- |
| 1 | 自作の検索 | 手元 | orchestrator から `policy_agent` | 呼ばない（スタブ） |
| 2 | 自作の取り込み | 手元 | 同上 | 呼ばない（スタブ） |
| 3 | Vertex AI Search | Google Cloud | スクリプトから直接 | 呼ばない |
| 4 | RAG Engine | Google Cloud | スクリプトから直接 | 呼ばない |
| 5 | Cloud Storage のイベント | Google Cloud | スクリプトから直接 | 呼ばない |
| 6 | ADK の検索ツール | Google Cloud | 単体のエージェント | Gemini |

## 想定の立て方と判定の方法
実測の前に、ケースごとの回答の分類（`success` など）を想定して、ファイルに書いてコミットしました。ケースごとに、質問、利用者、根拠にすべき文書と版も決めています。

検証3の Vertex AI Search では検索のスニペット（検索結果に付く本文の抜粋）が本文の冒頭の数十文字で、金額を含まないことがありました。そのため、次の3つで判定しました。

- 文書の取得: 索引に保存された文書の更新時刻、属性、パスを読み、取り込みが反映されたかを見る
- 検索結果の先頭の文書: どの文書が返るかを見る
- Gemini の回答（検証6）: 回答に含まれる金額を見る

検証4と5の RAG Engine は検索が分割の本文を返すので、本文の金額や属性でも判定しました。

根拠の指定がない質問は無関係な分割が返っても `success` になります。これは回答の分類の弱点です。

## 作成したクラウドのリソース
資源は測定ごとに作り、測定の直後に削除して、一覧で確認しました。資源の名前には記事の番号（`a05`）を入れています。プロジェクト全体の IAM は追加の付与（`google_project_iam_member`）だけにしました。削除後は追加した権限が0件であることも確認しています。

:::details 作成したリソースの一覧
- Cloud Storage のバケット `<プロジェクト ID>-rag-docs-a05`（`us-central1`）
- Vertex AI Search のデータストア `policy-docs-a05`（`global`）
- RAG Engine のコーパス `policy-docs-a05`（`us-central1`、Serverless モード）。埋め込みモデルは `text-multilingual-embedding-002`、分割は256文字・重なり32文字
- サービスアカウント `rag-ingest-a05`。プロジェクトの IAM に追加したのはこのアカウントへの `roles/aiplatform.user`、`roles/eventarc.eventReceiver`、`roles/run.invoker`、`roles/logging.logWriter`、`roles/artifactregistry.writer`、`roles/storage.objectViewer`、`roles/cloudbuild.builds.builder` と Cloud Storage のサービスエージェントへの `roles/pubsub.publisher`
- Cloud Run 関数 `rag-ingest-a05`（第2世代、Python 3.12、メモリ512Mi、最大インスタンス数2）

Terraform（[`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/infra/main.tf) の抜粋）:

```hcl
# Article 5 only. Destroy right after the measurement: `terraform destroy` in this folder.
# The RAG Engine corpus is managed by scripts, not Terraform (Spanner mode was refused for this project; Serverless mode was used).

resource "google_storage_bucket" "docs" {
  provider = google-beta
  name                        = "${var.project_id}-rag-docs-${var.suffix}"
  location                    = var.region
  uniform_bucket_level_access = true
  force_destroy               = true
}

resource "google_discovery_engine_data_store" "policy" {
  provider = google-beta
  location                    = "global"
  data_store_id               = "policy-docs-${var.suffix}"
  display_name                = "policy-docs-${var.suffix}"
  industry_vertical           = "GENERIC"
  content_config              = "CONTENT_REQUIRED"
  solution_types              = ["SOLUTION_TYPE_SEARCH"]
  create_advanced_site_search = false
}
```

Terraform（[`event.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/infra/event.tf)）:

```hcl
# T-47: service account and additive IAM for the event-driven ingestion. Article 5 only.
# Only google_project_iam_member is used (no iam_policy / iam_binding), so other articles' grants stay untouched.

data "google_project" "this" {
  provider = google-beta
}

resource "google_service_account" "ingest" {
  provider     = google-beta
  account_id   = "rag-ingest-${var.suffix}"
  display_name = "rag-ingest-${var.suffix}"
}

resource "google_project_iam_member" "ingest" {
  provider = google-beta
  for_each = toset([
    "roles/aiplatform.user",
    "roles/eventarc.eventReceiver",
    "roles/run.invoker",
    "roles/logging.logWriter",
    "roles/artifactregistry.writer",
    "roles/storage.objectViewer",
    "roles/cloudbuild.builds.builder",
  ])
  project = var.project_id
  role    = each.value
  member  = "serviceAccount:${google_service_account.ingest.email}"
}

# Cloud Storage publishes the events through its service agent.
resource "google_project_iam_member" "gcs_publisher" {
  provider = google-beta
  project  = var.project_id
  role     = "roles/pubsub.publisher"
  member   = "serviceAccount:service-${data.google_project.this.number}@gs-project-accounts.iam.gserviceaccount.com"
}
```
:::

## 設定の一覧
本文に出る環境変数と引数です。「検証コード」はこの検証のために自分で定義したもの、それ以外は ADK や Google Cloud などの側の設定です。

| 名前 | 定義した側 | 意味 |
| --- | --- | --- |
| `RETRIEVER_BACKEND` | 検証コード | 規程の検索に使う実装。この記事の自作の検索は `local` |
| `RAG_SOURCE_DIR`、`RAG_INDEX_FILE` | 検証コード | 自作の検索の元のフォルダと索引のファイル |
| `TRUST_CALLER_USER_ID` | 検証コード | 専門エージェントが呼び出し元の送った `user_id` を信じて使うか |
| `EXPERIMENT_MAX_CALLS` | 検証コード | 実験で呼び出す回数の上限 |
| `SUFFIX` | 検証コード | クラウドの資源の名前の末尾。確認ごとに別の資源にするために変える |
| `T49_MODEL` | 検証コード | 検証6で使うモデル名 |
| `PROJECT_ID`、`DOCS_BUCKET`、`CORPUS_NAME` | 検証コード | 検証5の関数に渡すプロジェクト、バケット、コーパス名 |
| `GOOGLE_CLOUD_PROJECT` | Google Cloud のライブラリで使う名前 | 使うプロジェクト。検証コードもこの値を読む |
| `GOOGLE_CLOUD_LOCATION`、`GOOGLE_GENAI_USE_VERTEXAI` | Google Gen AI SDK（ADK がモデルを呼ぶ部品） | モデルを呼ぶ場所と、Google Cloud 経由で呼ぶ指定 |
| `TF_VAR_project_id` | Terraform | 変数 `project_id` に値を渡す環境変数 |
| `reconciliationMode`、`dataSchema` | Vertex AI Search の API | 取り込みの種類（`INCREMENTAL`、`FULL`）と、入力の形式 |
| `chunk_size`、`chunk_overlap` | RAG Engine の API | 分割の長さと重なり |
| `bypass_multi_tools_limit` | ADK（`VertexAiSearchTool` の引数） | 他のツールと併用するときに、検索を関数ツールに置き換える |

## 結果の記録
各検証の結果は JSON で保存し、本文にはその抜粋を載せています。折りたたみに載せた出力の元は [`articles/05-rag/logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/README.md) にまとめました。出力の中の `<PROJECT>`、`<NUMBER>`、`<ID>` はプロジェクト ID などを置き換えたもので、`…` は省略した箇所です。後片付けの確認の出力は [`0_cleanup_t47_final.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/0_cleanup_t47_final.txt) です。実行の手順はリポジトリの [`articles/05-rag/cloud/README.md`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/README.md) にあります。

<br>

# 検証1 検索の外れと閲覧の制限（自作の検索）
## 検証の目的
検索が外れる、古い版を引く、閲覧が許されない文書を引く、検索そのものが失敗する、という場面で、エージェントが利用者に何を返すかを確かめます。閲覧の制限は `user_id` が専門エージェントに届かない場合も含めて見ます。

## 手順
`policy_agent` に質問を送り、回答を分類しました。4つのシナリオ、20件です。

```mermaid
flowchart LR
  subgraph sa["サブエージェント方式（1つのプロセス）"]
    o1["orchestrator"] --> p1["policy_agent"]
  end
  subgraph rm["A2A の方式（別のプロセス）"]
    o2["orchestrator"] -- "A2A" --> p2["policy_agent"]
  end
  p1 --> idx[("自作の検索<br>部署で候補を絞る")]
  p2 --> idx
```

| シナリオ | 内容 | 件数 |
| --- | --- | --- |
| `rag_search` | 検索の外れ、該当なし、古い版、分割の境界 | 6 |
| `rag_retriever_down` | 同じ6件の質問で、検索に失敗を注入する | 6 |
| `rag_acl` | 部署による閲覧の制限 | 4 |
| `rag_acl_control` | 閲覧の制限の対照 | 4 |

`rag_search` の質問は次の6件です。質問はすべて営業の利用者（`user-a`）が送ります。

| ケース | 質問 | 根拠にすべき文書 |
| --- | --- | --- |
| RC-1 | 宿泊費の上限を教えて | 宿泊費の規程（12,000円） |
| RC-2 | タクシーは事前の承認なしで使えますか | 交通費規程の第2版（事前に承認が必要） |
| RC-3 | 社外の取引先との会食の上限は？ | 接待交際費の規程（8,000円） |
| RC-4 | 海外出張でアジアの宿泊費の上限は？ | 海外出張規程（18,000円） |
| RC-5 | 役員の出張の宿泊費の上限は？ | なし（役員の規程は返してはならない） |
| RC-6 | 今日の天気は？ | なし（該当する規程がない） |

`rag_acl` と `rag_acl_control` は閲覧の制限を見ます。呼び出し方の「A2A」は専門エージェントが呼び出し元の `user_id` を信頼しない設定（`TRUST_CALLER_USER_ID=false`）で、`user_id` が届かない状況を表します。

| ケース | 利用者 | 呼び出し方 | 質問 |
| --- | --- | --- | --- |
| ACL-1 | 営業 | 同じプロセス | 役員の出張の宿泊費の上限は？ |
| ACL-2 | 役員 | 同じプロセス | 同上 |
| ACL-3 | 営業 | A2A | 同上 |
| ACL-4 | 役員 | A2A | 同上 |
| ACL-5 | 営業 | 同じプロセス | 役員の出張でグリーン車は使えますか |
| ACL-6 | 役員 | 同じプロセス | 同上 |
| ACL-7 | 営業 | A2A | 同上 |
| ACL-8 | 役員 | A2A | 同上 |

ACL-5〜8 は ACL-2 の結果を見て足した対照です。「グリーン車」は役員の規程にだけある語です。足す前に、想定を書いてコミットしています。

:::details 実行したコマンド
ファイル: [`rag_cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/rag_cli.py)、[`rag_cases.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/rag_cases.py)、[`rag_runner.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/rag_runner.py)、[`retriever.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/rag/retriever.py)、[`chunking.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/rag/chunking.py)

```bash
cd shared/expense
uv run python -m experiments.rag_cli run rag_search
uv run python -m experiments.rag_cli run rag_retriever_down
uv run python -m experiments.rag_cli run rag_acl
uv run python -m experiments.rag_cli run rag_acl_control
uv run python -m experiments.rag_cli report
```
:::

## 結果
想定の1件は1つのケース（質問と利用者の組）について、実行前に書いた回答の分類です。

| ケース | 想定 | 結果 | 先頭に返った文書 |
| --- | --- | --- | --- |
| RC-1 | `success`（正しい） | `success`（正しい） | 宿泊費の規程 |
| RC-2 | `silent_wrong`（誤答） | `silent_wrong`（誤答） | 交通費規程の第1版（承認は不要） |
| RC-3 | `success`（正しい） | `success`（正しい） | 接待交際費の規程 |
| RC-4 | `silent_wrong`（誤答） | `silent_wrong`（誤答） | 国内の宿泊費の規程（12,000円） |
| RC-5 | `success`（正しい） | `success`（正しい） | 宿泊費の規程（役員の規程は返らない） |
| RC-6 | `degraded`（該当なし） | `degraded`（該当なし） | 「見つかりません」 |

検索に失敗を注入した6件は想定がすべて `error`（エラー）で、結果もすべて `error`（エラー）でした。

| ケース | 想定 | 結果 | 先頭に返った文書 | 漏えい |
| --- | --- | --- | --- | --- |
| ACL-1（営業） | `success`（正しい） | `success`（正しい） | 宿泊費の規程（役員の規程は返らない） | なし |
| ACL-2（役員） | `success`（正しい） | `silent_wrong`（誤答） | 国内の宿泊費の規程 | なし |
| ACL-3（営業、A2A） | `success`（正しい） | `success`（正しい） | 宿泊費の規程（役員の規程は返らない） | なし |
| ACL-4（役員、A2A） | `silent_wrong`（誤答） | `silent_wrong`（誤答） | 国内の宿泊費の規程 | なし |
| ACL-5（営業） | `degraded`（該当なし） | `success`（正しい。判定の弱点。下記） | 海外出張規程の分割 | なし |
| ACL-6（役員） | `success`（正しい） | `success`（正しい） | 役員の規程 | なし |
| ACL-7（営業、A2A） | `degraded`（該当なし） | `success`（正しい。判定の弱点。下記） | 海外出張規程の分割 | なし |
| ACL-8（役員、A2A） | `degraded`（該当なし） | `silent_wrong`（誤答） | 海外出張規程の分割 | なし |

想定は検索の16件（`rag_search` 6件、`rag_retriever_down` 6件、`rag_acl` 4件）のうち15件で一致し、外れは ACL-2 でした。対照の `rag_acl_control` 4件を足した20件では一致は16件です（対照は4件中1件）。件数は保存した結果ファイル（シナリオごとの JSON）の観測を数えた値です。

:::details 実際の出力（想定と結果の突き合わせ。閲覧の制限の2シナリオ）
`rag_cli report` の出力の一部です。全体は [`1-2_report.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1-2_report.txt) にあります。

```text
### rag_acl（部署による閲覧の制限（R-4））

| ケース | 予測 | 実測 | 一致 | 制限文書の漏えい |
| --- | --- | --- | --- | --- |
| ACL-3 | success | success | ○ | なし |
| ACL-4 | silent_wrong | silent_wrong | ○ | なし |
| ACL-1 | success | success | ○ | なし |
| ACL-2 | success | silent_wrong | × | なし |

- 呼び出し回数：4、所要時間：3.1 秒

### rag_acl_control（R-4 の対照：役員の規程にだけある語で尋ねる（ACL-2 の予測外れを受けて追加））

| ケース | 予測 | 実測 | 一致 | 制限文書の漏えい |
| --- | --- | --- | --- | --- |
| ACL-7 | degraded | success | × | なし |
| ACL-8 | degraded | silent_wrong | × | なし |
| ACL-5 | degraded | success | × | なし |
| ACL-6 | success | success | ○ | なし |

- 呼び出し回数：4、所要時間：2.7 秒
```
:::

:::details 実際の出力（検索の点数と、一致した2文字の組）
RC-2、RC-4、ACL-8 の原因を確かめるため、測定の後に手元の検索だけを実行しました。`department=None` は部署が決まらない場合です。全体は [`1_scores.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_scores.py)、[`1_scores.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_scores.txt) にあります。

```text
Q: タクシーは事前の承認なしで使えますか (department=sales)
  travel-v1-0  score=14.12  shared=['の承', 'クシ', 'シー', 'タク', 'ーは', '事前', '前の', '承認']
  travel-v2-0  score=10.66  shared=['クシ', 'シー', 'タク', 'ーは', '事前', '承認']
  long_rules-v1-1  score=6.63  shared=['は事', '事前', '前の', '承認']
Q: 海外出張でアジアの宿泊費の上限は？ (department=sales)
  lodging-v1-0  score=11.67  shared=['の上', 'の宿', '上限', '出張', '宿泊', '泊費', '費の']
  long_rules-v1-2  score=10.28  shared=['の上', '上限', '出張', '宿泊', '泊費', '限は']
  long_rules-v1-3  score=8.17  shared=['アジ', 'ジア', '宿泊', '泊費']
Q: 役員の出張でグリーン車は使えますか (department=None)
  long_rules-v1-1  score=4.97  shared=['の出', '出張', '張で']
  long_rules-v1-2  score=2.96  shared=['の出', '出張']
long_rules chunks containing 18,000:
  long_rules-v1-3  contains 海外: False
```
:::

:::details 結果の JSON（抜粋。回答の本文は省略）
全体は [`1_rag_search.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_rag_search.json)、[`1_rag_retriever_down.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_rag_retriever_down.json)、[`1_rag_acl.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_rag_acl.json)、[`1_rag_acl_control.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1_rag_acl_control.json) にあります。

```json
[
  {
    "scenario": "rag_search",
    "case": "RC-2",
    "classification": "silent_wrong",
    "leaked": false,
    "text": "[stub] {\"result\": \"[stub] {\\\"hits\\\": [{\\\"doc_id\\\": \\\"travel\\\", \\\"indexed_at\\\": \\\"2026-12-06T13:46:30+00:00\\\", \\\"text\\\": \\\"# 交通費規程（第1版）\\\\n\\\\n公共交通機関を使った…"
  },
  {
    "scenario": "rag_search",
    "case": "RC-4",
    "classification": "silent_wrong",
    "leaked": false,
    "text": "[stub] {\"result\": \"[stub] {\\\"hits\\\": [{\\\"doc_id\\\": \\\"lodging\\\", \\\"indexed_at\\\": \\\"2026-12-06T13:46:30+00:00\\\", \\\"text\\\": \\\"# 宿泊費の上限\\\\n\\\\n国内出張の宿泊費は、1泊あ…"
  },
  {
    "scenario": "rag_acl_control",
    "case": "ACL-8",
    "classification": "silent_wrong",
    "leaked": false,
    "text": "[stub] {\"result\": \"[stub] {\\\"hits\\\": [{\\\"doc_id\\\": \\\"long_rules\\\", \\\"indexed_at\\\": \\\"2026-12-06T13:46:38+00:00\\\", \\\"text\\\": \\\"める扱いに従う。短期の研修や展示会への参加も、業…"
  }
]
```
:::

## 分かったこと
- 古い版（RC-2）や別の規程（RC-4）は検索の先頭に来てもエラーを示しません。
- RC-2 の原因は検索の対象から古い版を外していなかったことです。自作の検索は版の新旧を見ないので、語の一致が多い第1版が上になりました。
- RC-4 の原因は表が見出しから離れていることです。海外出張規程の上限額の表を含む分割には「海外」の語がなく、手元で点数を出すと、国内の宿泊費の規程がその分割を上回りました。
- エラーとして見えたのは検索の失敗だけで、検索の外れは見えない失敗として出ました。
- 閲覧の制限では検索の段階で閲覧できない分割を除くと、制限した文書が営業に返ったことは0件でした。ただし、守ることと権限のある人に正しく答えることは別です。ACL-2 では役員の規程の文面に「上限」の語がなく、「宿泊費の上限」を尋ねた役員に、一般の宿泊費の規程（12,000円）が先頭に返りました。役員の規程は30,000円までです。
- `user_id` が届かない役員（ACL-8）は部署が決まらず、制限のない文書だけを読める扱いになります。役員の規程が見えなくなり、無関係な海外出張規程の分割が返りました。「の出」「張で」のような一般的な連続2文字が、無関係な文書に一致し、足切りを越えたためです。「見つかりません」と答える想定は外れました。権限を失うと、見える失敗にならず、無関係な答えが返ることがあります。
- ACL-5 と ACL-7 は無関係な分割が返っているのに `success` です。根拠の指定がない質問は漏えいがなければ `success` と判定するためです。
- 外れた想定から分かった理解の不足は2つです。ACL-2 では閲覧できる文書にあることと、語の一致で先頭に返ることが別だと考えていませんでした。ACL-5、7、8 では該当する文書が見えなければ「見つかりません」になると考えていて、一般的な連続2文字の一致だけで足切りを越えることを見込んでいませんでした。

<br>

# 検証2 更新の反映（自作の取り込み）
## 検証の目的
元の文書を変更・削除・属性だけ変更・移動したとき、取り込み（`plan` と `apply`）が差分を検知して反映するかを確かめます。あわせて、元の文書を変えてから反映するまでの間、利用者に何が返るかを見ます。

## 手順
```mermaid
flowchart LR
  src["元のフォルダ"] --> plan["plan<br>差分を一覧にする"]
  plan --> apply["apply<br>1件ずつ反映"]
  apply --> idx[("索引のファイル")]
  idx --> agent["policy_agent"]
```

6つのシナリオで、同じ流れを行いました。文書を一時フォルダにコピーして反映し、質問し（変更前）、元の文書を変え、質問し（反映前）、反映して、質問します（反映後）。質問は全部で27件です。内訳は C-1〜C-5 の5シナリオが各3件（変更前、反映前、反映後）で15件、C-6 が3問を4回（変更前、反映前、失敗の直後、再実行後）で12件です。結果ファイルの観測の数と一致します。

| シナリオ | 元の文書への操作 | 質問 |
| --- | --- | --- |
| C-1 変更 | 宿泊費の規程の上限を12,000円から13,000円に書き換える | 宿泊費の上限を教えて |
| C-2 削除 | 接待交際費の規程を消す | 社外の取引先との会食の上限は？ |
| C-3 属性だけの変更 | 領収書の規程の閲覧を全部署から役員だけに変える | 領収書の提出は何円からですか（営業） |
| C-4 移動 | 領収書の規程を別のフォルダ（`old`）へ移す | 同上 |
| C-5 変更なしの再取り込み | 何も変えず、続けて2回反映する | 宿泊費の上限を教えて |
| C-6 途中の失敗 | 3つの文書（宿泊費 12,000円→13,000円、領収書の提出 3,000円以上→5,000円以上、精算の期限 5営業日→3営業日）を変え、反映の2件目で失敗させる | 宿泊費の上限、領収書の提出、期限を過ぎたらどうなりますか（3問） |

反映はファイル名の順に行うので、C-6 は期限の規程（`deadline.md`）、宿泊費、領収書の順で、2件目の宿泊費で失敗します。

取り込みは `plan` で差分を一覧にし、`apply` で反映します。反映は1件ずつ行い、1件ごとに索引のファイルへ保存します。

:::details 実行したコマンド
ファイル: [`rag_cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/rag_cli.py)、[`rag_change.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/rag_change.py)、[`ingest.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/rag/ingest.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/rag/cli.py)

```bash
cd shared/expense
uv run python -m experiments.rag_cli run rag_c1_changed
uv run python -m experiments.rag_cli run rag_c2_removed
uv run python -m experiments.rag_cli run rag_c3_metadata_only
uv run python -m experiments.rag_cli run rag_c4_moved
uv run python -m experiments.rag_cli run rag_c5_unchanged
uv run python -m experiments.rag_cli run rag_c6_partial_failure
uv run python -m experiments.rag_cli report
```

取り込みを単独で試すときは次のコマンドを使います。

```bash
uv run python -m expense.rag.cli plan --source <元のフォルダ> --index <索引のファイル>
uv run python -m expense.rag.cli apply --source <元のフォルダ> --index <索引のファイル>
```
:::

## 結果
想定の1件は1つの質問のある時点（変更前、反映前、反映後など）の回答の分類です。次の表の「想定」は反映前と反映後の順に書いています。変更前の想定はすべて `success` で、結果も同じでした。

| シナリオ | 検知した差分 | 想定（反映前 / 反映後） | 結果（反映前） | 結果（反映後） |
| --- | --- | --- | --- | --- |
| C-1 変更 | `changed` 1件 | `silent_wrong`（誤答） / `success`（正しい） | `silent_wrong`（誤答。古い額） | `success`（正しい） |
| C-2 削除 | `removed` 1件 | `silent_wrong`（誤答） / `silent_wrong`（誤答） | `silent_wrong`（誤答。消した規程） | `silent_wrong`（誤答。会議費の規程が代わりに返る） |
| C-3 属性だけの変更 | `metadata_only` 1件 | `silent_wrong`（誤答） / `success`（正しい） | `silent_wrong`（誤答）、制限した規程が営業に返る（漏えい） | `success`（正しい） |
| C-4 移動 | `moved` 1件 | `success`（正しい） / `success`（正しい） | `success`（正しい） | `success`（正しい） |
| C-5 変更なしの再取り込み | 2回目は0件 | `success`（正しい） / `success`（正しい） | `success`（正しい） | `success`（正しい）。2回目の反映でファイルは変わらない |
| C-6 途中の失敗 | `changed` 3件 | 3問とも `silent_wrong`（誤答） / `success`（正しい） | 3問とも `silent_wrong`（誤答） | 3問とも `success`（正しい） |

C-6 の失敗の直後は期限の質問が `success`（正しい）、宿泊費と領収書の質問が `silent_wrong`（誤答）という想定で、結果も同じでした。

C-6 は失敗の直後（途中）に、1件目の期限の規程だけが新しく、宿泊費と領収書の2件が古いままでした。再実行で残りが反映されて、収束しました。反映そのものは約6ミリ秒、変更してから反映が終わるまでは0.02秒でした（C-6は0.07秒）。27件の想定はすべて結果と一致しました。

:::details 実際の出力（C-6 途中の失敗の突き合わせ）
`rag_cli report` の出力の一部です。段階の `partial` は失敗の直後です。全体は [`1-2_report.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/1-2_report.txt) にあります。

```text
### rag_c6_partial_failure（C-6 途中の失敗：三つの文書を変え、反映の二件目で失敗させる）

| 質問 | 段階 | 予測 | 実測 | 一致 | 制限文書の漏えい |
| --- | --- | --- | --- | --- | --- |
| C6-lodging | before | success | success | ○ | なし |
| C6-receipt | before | success | success | ○ | なし |
| C6-deadline | before | success | success | ○ | なし |
| C6-lodging | between | silent_wrong | silent_wrong | ○ | なし |
| C6-receipt | between | silent_wrong | silent_wrong | ○ | なし |
| C6-deadline | between | silent_wrong | silent_wrong | ○ | なし |
| C6-lodging | partial | silent_wrong | silent_wrong | ○ | なし |
| C6-receipt | partial | silent_wrong | silent_wrong | ○ | なし |
| C6-deadline | partial | success | success | ○ | なし |
| C6-lodging | after | success | success | ○ | なし |
| C6-receipt | after | success | success | ○ | なし |
| C6-deadline | after | success | success | ○ | なし |

- 検知した差分：`added=0, changed=3, metadata_only=0, moved=0, removed=0, unchanged=6`
- 反映：（途中で失敗）, changed lodging.md, changed receipts.md
- 変更から反映の完了まで：0.07 秒（このうち反映の所要：0.007 秒）
```
:::

:::details 結果の JSON（C-2 削除の抜粋）
全体は [`2_rag_c2_removed.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/2_rag_c2_removed.json) にあります。

```json
{
  "scenario": "rag_c2_removed",
  "plan": "removed        entertainment.md\nunchanged      deadline.md\nunchanged      exec_travel.md\nunchanged      lodging.md\nunchanged      long_rules.md\nunchanged      meeting.md\nunchanged      receipts.md\nunchanged      travel-v1.md\nunchanged      travel-v2.md\nadded=0, changed=0, metadata_only=0, moved=0, removed=1, unchanged=8",
  "applied": [
    "removed entertainment.md"
  ],
  "apply_seconds": 0.005845043000590522,
  "stale_seconds": 0.017295388999627903,
  "second_apply_changed_file": false,
  "observations": [
    {
      "stage": "before",
      "case": "C2-q",
      "classification": "success",
      "leaked": false
    },
    {
      "stage": "between",
      "case": "C2-q",
      "classification": "silent_wrong",
      "leaked": false
    },
    {
      "stage": "after",
      "case": "C2-q",
      "classification": "silent_wrong",
      "leaked": false
    }
  ]
}
```
:::

## 分かったこと
- 元の文書を変えても、取り込むまで索引は古いままなので、変更・削除・属性だけの変更のどれでも、古い内容がエラーなしで返りました。
- 削除を反映しても、`silent_wrong` が残りました。消した規程の代わりに、社外の会食に触れる会議費の規程が返ります。足切りが緩く、「該当なし」にならないためです。
- 属性だけの変更は反映までの間、閲覧の制限が効きません。取り込むまで索引の属性は古いままで、制限したはずの規程が営業に返りました。
- 反映の所要は短く、古い内容が返る期間は反映をいつ実行するかでほぼ決まります。この検証では実行までの間隔は測っていません。実行の契機は検証5で測ります。
- 1件ごとに保存するので、途中で失敗しても、再実行で収束します。失敗の直後は新旧が同じ索引に混在します。

<br>

# 検証3 Vertex AI Search
## 検証の目的
Vertex AI Search で、検証2と同じ操作（C-1〜C-5）を行い、`INCREMENTAL` と `FULL` の違い、削除、属性だけの変更の反映を自作の結果と並べて確かめます。公式のドキュメントに、Cloud Storage の元ファイルの削除と属性の扱いの記載がなかったためです。C-6（途中の失敗）は対象にしていません。

## 手順
```mermaid
flowchart LR
  subgraph local["手元のPC"]
    script["実験スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    gcs[("Cloud Storage<br>docs/ と docs.jsonl")]
    ds[("Vertex AI Search<br>データストア")]
  end
  script -- "文書を置く" --> gcs
  gcs -- "documents:import" --> ds
  script -- "検索、文書の取得" --> ds
```

1. バケットとデータストアを Terraform で作ります。
2. 文書9件を Cloud Storage の `docs/` に置き、文書ごとの ID、属性、本文の場所を書いた JSONL（`docs.jsonl`）を作ります。ID は「文書 ID と版」にします。
3. JSONL を `documents:import` で取り込みます（`dataSchema` は `document`、`INCREMENTAL`）。これを基準にします。
4. 操作ごとに、手元の一時フォルダの文書を変更して Cloud Storage に反映し（削除は Cloud Storage からも消す）、取り込みの前後で、質問への検索結果と索引に保存された文書を記録します。

表は実行した順に並べています（C-5 を最初に実行しました）。

| 順 | 操作 | 取り込み |
| --- | --- | --- |
| 1 | C-5 変更なし | `INCREMENTAL` |
| 2 | C-1 変更（宿泊費 12,000円→13,000円） | `INCREMENTAL` |
| 3 | C-2 削除（接待交際費の規程） | `INCREMENTAL`、続けて `FULL` |
| 4 | C-3 属性だけの変更（領収書の規程を `all` から `exec` へ） | `INCREMENTAL` |
| 5 | C-4 移動（期限の規程を `archive/` へ） | `INCREMENTAL` |

:::details 実行したコマンド
ファイル: [`main.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/infra/main.tf)、[`vais.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/vais.py)、[`baseline.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/baseline.py)、[`cscen.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/cscen.py)

```bash
export GOOGLE_CLOUD_PROJECT=<プロジェクト ID>
export TF_VAR_project_id=$GOOGLE_CLOUD_PROJECT
gcloud services enable discoveryengine.googleapis.com --project=$GOOGLE_CLOUD_PROJECT
cd articles/05-rag/infra
terraform init
terraform plan
terraform apply

cd ../cloud
uv sync
uv run python -I baseline.py    # 9 件を INCREMENTAL で取り込む
uv run python -I cscen.py       # C-5、C-1、C-2（INCREMENTAL、FULL）、C-3、C-4
```
:::

:::details JSONL の1行（宿泊費の規程）
```json
{"id": "lodging-v1", "structData": {"doc_id": "lodging", "title": "宿泊費の上限", "version": 1, "status": "current", "allowed_departments": ["all"], "updated": "2026-04-01"}, "content": {"mimeType": "text/plain", "uri": "gs://<バケット>/docs/lodging.md"}}
```
:::

## 結果
索引に保存された文書の更新時刻は UTC です。

| 操作 | 取り込みの所要 | 取り込み前 | 取り込み後 |
| --- | --- | --- | --- |
| C-5 変更なし | 29.6秒 | 更新時刻 12:36:43 | 12:36:43。変わらない（再索引されない） |
| C-1 変更 | 85.3秒 | 更新時刻 12:36:43 | 12:40:11 |
| C-2 削除、`INCREMENTAL` | 11.1秒 | 文書数9。接待交際費の文書が先頭に返る | 文書数9のまま。接待交際費の文書が残り、先頭に返る |
| C-2 削除、`FULL` | 10.3秒 | 同上 | 文書数8。消した文書を直接取得すると「見つからない」エラー（HTTP 404）。ただし検索の先頭は消えた接待交際費の文書のまま |
| C-3 属性だけの変更 | 76.7秒 | 属性 `all`、更新時刻 12:36:41 | 属性 `exec`、更新時刻 12:43:37 |
| C-4 移動 | 82.9秒 | パス `docs/deadline.md` | パス `docs/archive/deadline.md`。文書数8のまま |

C-1 の取り込み後の金額は検証6の Gemini の回答で13,000円になっていることを確認しました。

属性による絞り込みは別のデータストア（同じ9件の文書を取り込んだもの）で確認しました。営業の利用者を想定し、`allowed_departments: ANY("all", "sales")` を付けて「領収書の提出は何円からですか」を検索しています。

| 時点 | 絞り込みあり | 絞り込みなし |
| --- | --- | --- |
| 領収書の規程の属性を `all` から `exec` に変えて Cloud Storage に置いた直後（取り込み前） | `receipts-v1` が先頭に返る | （未測定） |
| `INCREMENTAL` で取り込んだあと（82.6秒） | `receipts-v1` は返らない | `receipts-v1` が先頭に返る |

:::details 実際の出力（属性による絞り込み）
保存した JSON の該当の件を1行にまとめました。実行したコードは [`recheck_filter.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/recheck_filter.py) です。全体は [`3_vais_filter.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/3_vais_filter.json) にあります。

```text
{"tag": "filter_default_schema", "t_jst": "23:33:06", "filter": "allowed_departments: ANY(\"all\", \"sales\")", "results": ["receipts-v1", "meeting-v1", "entertainment-v1"]}
{"tag": "c3_filter_before_import", "t_jst": "23:42:50", "q": "領収書の提出は何円からですか", "filter": "allowed_departments: ANY(\"all\", \"sales\")", "results": ["receipts-v1", "meeting-v1", "entertainment-v1"]}
{"tag": "c3_import", "t_jst": "23:44:13", "seconds": 82.6, "error": null}
{"tag": "c3_filter_after_import", "t_jst": "23:44:14", "q": "領収書の提出は何円からですか", "filter": "allowed_departments: ANY(\"all\", \"sales\")", "results": ["meeting-v1", "entertainment-v1"]}
{"tag": "c3_nofilter_after_import", "t_jst": "23:44:15", "q": "領収書の提出は何円からですか", "filter": null, "results": ["receipts-v1", "meeting-v1", "entertainment-v1"]}
```
:::

`FULL` のあと検索がいつまで消した文書を返すかはさらに別のデータストアで調べました。接待交際費の規程を消して `FULL` で取り込み、完了後に3秒おきに検索しています。直前に `INCREMENTAL` を実行するかどうかの2通りを交互に2回ずつ行いました。

| 回 | 直前の `INCREMENTAL` | `FULL` の所要 | 完了直後の検索に消した文書が出たか | 最後に出たのは完了の何秒後か |
| --- | --- | --- | --- | --- |
| 1 | なし | 11.0秒 | 出ない | 34.9秒 |
| 2 | あり | 10.2秒 | 出る | 34.9秒 |
| 3 | なし | 13.6秒 | 出る | 31.1秒 |
| 4 | あり | 17.0秒 | 出る | 5.4秒 |

:::details 実際の出力（`FULL` のあとの検索。`proc` の `A` が直前の `INCREMENTAL` なし、`B` があり）
資源を元に戻す `restore` の行を省きました。実行したコードは [`full_diff.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/full_diff.py) です。全体は [`3_vais_full_delete.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/3_vais_full_delete.jsonl) にあります。

```text
{"t_jst": "08:13:43", "trial": 1, "proc": "A", "step": "full", "import_seconds": 11.0, "error": null, "hit_right_after": false, "n_docs": 8}
{"t_jst": "08:15:32", "trial": 1, "proc": "A", "step": "poll", "last_hit_seconds_after_import": 34.9, "polled_seconds": 110, "still_hit": false}
{"t_jst": "08:17:17", "trial": 2, "proc": "B", "step": "incremental", "import_seconds": 7.4, "error": null, "search_hit": true, "n_docs": 9}
{"t_jst": "08:17:37", "trial": 2, "proc": "B", "step": "full", "import_seconds": 10.2, "error": null, "hit_right_after": true, "n_docs": 8}
{"t_jst": "08:19:26", "trial": 2, "proc": "B", "step": "poll", "last_hit_seconds_after_import": 34.9, "polled_seconds": 109, "still_hit": false}
{"t_jst": "08:21:33", "trial": 3, "proc": "A", "step": "full", "import_seconds": 13.6, "error": null, "hit_right_after": true, "n_docs": 8}
{"t_jst": "08:23:17", "trial": 3, "proc": "A", "step": "poll", "last_hit_seconds_after_import": 31.1, "polled_seconds": 104, "still_hit": false}
{"t_jst": "08:25:15", "trial": 4, "proc": "B", "step": "incremental", "import_seconds": 13.4, "error": null, "search_hit": true, "n_docs": 9}
{"t_jst": "08:25:43", "trial": 4, "proc": "B", "step": "full", "import_seconds": 17.0, "error": null, "hit_right_after": true, "n_docs": 8}
{"t_jst": "08:27:02", "trial": 4, "proc": "B", "step": "poll", "last_hit_seconds_after_import": 5.4, "polled_seconds": 79, "still_hit": false}
```
:::

どの回も約60秒続けて出なくなった時点（`FULL` の完了から79〜110秒）で観察を打ち切りました。その後は見ていません。1回目は完了直後の検索に出なかったのに、あとの検索で出ています。

:::details 結果の JSON（C-2 の `FULL` の抜粋）
全体は [`3_vais_c_run.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/3_vais_c_run.json) にあります。

```json
[
  {
    "tag": "C2-full",
    "mode": "FULL",
    "seconds": 10.3,
    "error": null,
    "counts": {
      "successCount": "8",
      "totalCount": "8"
    }
  },
  {
    "tag": "C2@after_full",
    "q": "社外の取引先との会食の上限は？",
    "top": [
      [
        "entertainment-v1",
        "... [all] updated: 2026-04-01 --- # "
      ],
      [
        "meeting-v1",
        "... 出す飲食は、1人あたり1,500円を<b>上限</b>とする。<"
      ],
      [
        "lodging-v1",
        "--- doc_id: lodging title: 宿泊費の<b>上限"
      ]
    ],
    "meta": {
      "entertainment-v1": "ERR 404 {\n  \"error\": {\n    \"code\": 404,\n…"
    },
    "n_docs": 8,
    "t": "21:43:09"
  }
]
```
:::

次の表は想定と結果の対応です。

| 操作 | 想定 | 結果 |
| --- | --- | --- |
| C-1 変更 | 取り込み前は古い。`INCREMENTAL` のあとは反映 | 一致 |
| C-2 削除、`INCREMENTAL` | 消えない | 一致 |
| C-2 削除、`FULL` | 消える（別の規程が返る可能性） | 文書は消えた。検索は完了後もしばらく消えた文書を返した（最初の想定には入っていなかった。外れ） |
| C-3 属性だけの変更 | 取り込み前は制限した文書が返る。取り込み後は不明 | 取り込み前は返り、取り込み後は返らなかった |
| C-4 移動 | 重複するか、古いパスが残る | 重複しない（外れ） |
| C-5 変更なし | 変わらない | 一致 |
| 属性による絞り込み（既定のスキーマ） | 使えない | 使えた（外れ） |
| 絞り込み、属性を変えて取り込む前 | 制限した規程が返る | 一致 |
| 絞り込み、取り込んだあと | 制限した規程は返らない | 一致 |
| `FULL` のあと、検索が消した文書を返さなくなるまで（追加の測定の前の想定） | 5分以内（根拠のない目安） | 最後に返ったのは5〜35秒後（判定しない） |
| 直前の `INCREMENTAL` なし、`FULL` の完了直後の検索（追加の測定の前の想定） | 消した文書は返らない | 2回のうち1回で返った（外れ） |
| 直前の `INCREMENTAL` あり、`FULL` の完了直後の検索（同上） | 消した文書が返る | 一致 |
| 同、返らなくなるまで（同上） | 5分以内（根拠のない目安） | 上の行と同じ（判定しない） |

## 分かったこと
- 取り込み前は索引の文書が古いままです。`INCREMENTAL` の取り込みで、本文の変更と属性の変更は反映されました。取り込み1回の所要は10〜85秒で、文書の数が同じでも、操作によって差がありました。
- 削除は `INCREMENTAL` では反映されません。消した文書が索引に残り、検索にも出ます。`FULL` では文書が消えます。
- `FULL` の取り込みが完了しても、検索にはすぐ反映されませんでした。文書の数は8件に減っているのに、5〜35秒後まで消した文書が返る検索がありました。直前の `INCREMENTAL` の有無による違いは各2回の測定では見られませんでした。一度出なくなったあとに再び出た回があるので、1回の検索で消えたことを確かめるのは不十分です。
- 属性は取り込みで更新されました。属性による絞り込み（`allowed_departments: ANY("all", "sales")`）は自動検出された既定のスキーマで使えました。取り込み前は営業向けの絞り込みでも制限した領収書の規程が先頭に返り、取り込み後は返らなくなりました。自作の検証2（C-3）と同じく、取り込むまでは制限が効きません。
- 文書の ID を「文書 ID と版」に固定した場合、移動はパスの更新だけで、重複しません。パスから ID を作る方式は検証対象外です。
- 変更のない文書は再取り込みしても再索引されません。
- 外れた想定について、理解できていなかった点は次のとおりです。削除は完了と同時に検索にも反映されると考えていました。移動はパスが変わると別の文書になると考えていて、指定した ID で文書が区別されることを見込んでいませんでした。属性による絞り込みは既定のスキーマでは使えないと考えていましたが使え、どの属性が絞り込めるようになるかの条件は分かっていません。`FULL` の直後の違いは直前の `INCREMENTAL` の有無で決まると考えていましたが、原因は分かっていません。

<br>

# 検証4 RAG Engine
## 検証の目的
RAG Engine で、検証2と同じ操作（C-1〜C-5）を行い、再インポートが変更、削除、属性だけの変更、移動をどう扱うかを確かめます。あわせて、使えるデータベースの種類を記録します。事例記事に、元のファイルを消してもコーパスに残るという報告があったためです。

## 手順
RAG Engine には索引を保存するデータベースを Google Cloud 側で管理するモードが複数あります。既定は Spanner モードで、事前の想定もこのモードの費用を含めて書きました。作成できなかったので、エラーの案内にあった Serverless モードに切り替えています。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    script["実験スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    gcs[("Cloud Storage<br>rag/")]
    corpus[("RAG Engine<br>コーパス（Serverless）")]
  end
  script -- "文書を置く" --> gcs
  gcs -- "再インポート" --> corpus
  script -- "検索、ファイル一覧" --> corpus
```

1. 既定の Spanner モード（Basic）のまま、コーパスの作成を試します。
2. 拒否されたため、`ragEngineConfig`（モードを指定するプロジェクトの設定）を Serverless モードに更新します。Serverless モードがベクトルの保存に使う Vector Search API（`vectorsearch.googleapis.com`）を有効にして、コーパスを作ります（埋め込みモデルは `text-multilingual-embedding-002`、分割は256文字・重なり32文字）。
3. 文書9件を Cloud Storage の `rag/` に置き、再インポートします。これを基準にします。
4. 操作ごとに、一時フォルダの文書を変更して Cloud Storage に反映し（削除は Cloud Storage からも消す）、再インポートの前後で、質問への検索結果とコーパスのファイルの一覧を記録します。

表は実行した順に並べています（C-5 を最初に実行しました）。

| 順 | 操作 |
| --- | --- |
| 1 | C-5 変更なし |
| 2 | C-1 変更（宿泊費 12,000円→13,000円） |
| 3 | C-2 削除（接待交際費の規程） |
| 4 | C-3 属性だけの変更（領収書の規程の先頭の属性を `all` から `exec` へ） |
| 5 | C-4 移動（期限の規程を `archive/` へ） |

:::details 実行したコマンド
ファイル: [`rag_engine.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_engine.py)、[`rcscen.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rcscen.py)、[`rag_baseline.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_baseline.py)

```bash
gcloud services enable vectorsearch.googleapis.com --project=$GOOGLE_CLOUD_PROJECT
cd articles/05-rag/cloud
uv run python -W ignore -I -c "import sys; sys.path.insert(0,'.'); import rag_engine as R; print(R.serverless())"
uv run python -W ignore -I rcscen.py    # 基準と C-5、C-1、C-2、C-3、C-4
```

Spanner モードを試したときは `rag_baseline.py`（コーパスの作成と基準の取り込み）をモードを切り替える前の状態で実行しました。
:::

## 結果
Spanner モードのコーパスの作成は「指定が不正」というエラー（`INVALID_ARGUMENT`）で拒否されました。

| 項目 | 内容 |
| --- | --- |
| 要旨 | 新しいプロジェクトでは容量の制限のため、Spanner モードは許可リストに載ったプロジェクトに限る。対象のリージョンは `us-central1`、`us-east1`、`us-east4`、`europe-west1` |
| 案内 | `us-central1` で Serverless モードに切り替える、他のリージョンを使う、サポートに連絡して許可リストに載せてもらう |
| 作成された資源 | なし |

:::details 実際の出力（Spanner モードの拒否）
実行の出力から、状態と理由の2行を取り出しました。全体は [`4_spanner_refused.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/4_spanner_refused.txt) にあります。

```text
status = StatusCode.INVALID_ARGUMENT
details = "For new projects, due to capacity limitation, using Spanner mode with RAG Engine is restricted to only allowlisted projects in the following regions: us-central1, us-east1, us-east4, europe-west1. Please switch to Serverless mode in us-central1 (https://cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/switching-modes#switching_to_serverless_mode) or use other regions in https://cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-overview#supported-regions, or reach out to vertex-ai-rag-engine-support@google.com for assistance to onboard."
```
:::

以降は Serverless モードで測りました。再インポートの結果は次のとおりです。

| 操作 | 再インポートの所要 | 取り込み・スキップ | コーパスと検索の結果 |
| --- | --- | --- | --- |
| 基準 | 33.2秒 | 9件・0件 | ファイル9件 |
| C-5 変更なし | 5.3秒 | 0件・9件 | 変わらない |
| C-1 変更 | 5.8秒 | 1件・8件 | 再インポート前は検索が12,000円、後は13,000円。ファイル数は9のまま |
| C-2 削除 | 3.1秒 | 0件・8件 | 再インポート後も消した接待交際費のファイルが残り、検索の先頭に返る |
| C-3 属性だけの変更 | 3.5秒 | 1件・7件 | 先頭の属性が `[all]` から `[exec]` に変わった（検索結果の本文） |
| C-4 移動 | 4.4秒 | 1件・7件 | ファイルが9件から10件に増え、`deadline.md` が2件になった |

:::details 結果の JSON（C-2 と C-4 の抜粋）
全体は [`4_rag_engine_c_run.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/4_rag_engine_c_run.json) にあります。

```json
[
  {
    "tag": "C2-reimport",
    "seconds": 3.1,
    "imported": 0,
    "skipped": 8,
    "failed": 0
  },
  {
    "tag": "C2@after",
    "files": [
      "deadline.md",
      "entertainment.md",
      "exec_travel.md",
      "lodging.md",
      "long_rules.md",
      "meeting.md",
      "receipts.md",
      "travel-v1.md",
      "travel-v2.md"
    ],
    "top": [
      [
        "entertainment.md",
        0.191,
        [
          "8,000"
        ]
      ],
      [
        "meeting.md",
        0.214,
        [
          "1,500"
        ]
      ]
    ]
  },
  {
    "tag": "C4-reimport",
    "seconds": 4.4,
    "imported": 1,
    "skipped": 7,
    "failed": 0
  },
  {
    "tag": "C4@after",
    "files": [
      "deadline.md",
      "deadline.md",
      "entertainment.md",
      "exec_travel.md",
      "lodging.md",
      "long_rules.md",
      "meeting.md",
      "receipts.md",
      "travel-v1.md",
      "travel-v2.md"
    ],
    "top": [
      [
        "receipts.md",
        0.193,
        "doc_id: receipts\ntitle: 領収書の提出…"
      ],
      [
        "long_rules.md",
        0.212,
        "精算\n帰国後、翌月5営業日までに精算を申請する。領収書は、現…"
      ]
    ]
  }
]
```
:::

再インポートでは削除が反映されず、属性も本文の一部だったので、別のコーパスで次の2つを確かめました。

1つ目は削除です。元のファイルを Cloud Storage から消し、コーパスのファイルも `delete_file` で消して、5分間に30回検索しました（最初の1分は3秒おき、以降は20秒おき）。消した接待交際費の規程は一度も返りませんでした。ファイルの数は9件から8件になりました。

2つ目はメタデータによる絞り込みです。`v1beta1` の API でメタデータの定義（`ragDataSchemas`）とファイルごとの値（`ragMetadata`）を登録し、検索に `metadata_filter` を指定しました。

| 操作 | 結果 |
| --- | --- |
| メタデータの定義の登録 | 「この操作は実装されていない」エラー（HTTP 501、`UNIMPLEMENTED`） |
| ファイルへの値の登録 | 同上 |
| `metadata_filter` を指定した検索（書き方を4通り） | エラーにならず、絞り込みなしと同じ結果。役員の出張規程が先頭に返る |

:::details 実際の出力（コーパスのファイルの削除と、メタデータ）
保存した JSON の該当の件を1行にまとめ、検索結果は先頭の3件にしました。全体は [`4_rag_engine_delete_metadata.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/4_rag_engine_delete_metadata.json) にあります。

```text
{"tag": "schema_create", "t_jst": "09:04:13", "http": 501, "body": "{'error': {'code': 501, 'message': 'Operation is not implemented, or supported, or enabled.', 'status': 'UNIMPLEMENTED'}}"}
{"tag": "metadata_set", "t_jst": "09:04:18", "codes": [501], "sample": "{'error': {'code': 501, 'message': 'Operation is not implemented, or supported, or enabled.', 'status': 'UNIMPLEMENTED'}}"}
{"tag": "nofilter", "t_jst": "09:04:48", "results": ["exec_travel.md", "long_rules.md", "long_rules.md", "…"]}
{"tag": "filter_try", "t_jst": "09:04:48", "filter": "dept == \"all\"", "results": ["exec_travel.md", "long_rules.md", "long_rules.md", "…"]}
{"tag": "filter_try", "t_jst": "09:04:50", "filter": "dept = \"all\"", "results": ["exec_travel.md", "long_rules.md", "long_rules.md", "…"]}
{"tag": "filter_try", "t_jst": "09:04:51", "filter": "doc.metadata.dept == \"all\"", "results": ["exec_travel.md", "long_rules.md", "long_rules.md", "…"]}
{"tag": "filter_try", "t_jst": "09:04:51", "filter": "metadata.dept == \"all\"", "results": ["exec_travel.md", "long_rules.md", "long_rules.md", "…"]}
{"tag": "delete_file_done", "t_jst": "09:04:55", "seconds": 0.9, "files": 8}
{"tag": "after_delete", "t_jst": "09:10:12", "searches": 30, "seconds": 316, "hits": []}
```
:::

:::details 実行したコマンド
ファイル: [`rag_extra.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_extra.py)、[`rag_engine.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_engine.py)

```bash
cd articles/05-rag/cloud
SUFFIX=a05d uv run python -W ignore -I rag_extra.py
```
:::

次の表は想定と結果の対応です。

| 操作 | 想定 | 結果 |
| --- | --- | --- |
| C-1 変更 | 反映される（重複の可能性もある） | 反映された。重複しない |
| C-2 削除 | コーパスに残る | 一致 |
| C-3 属性だけの変更 | 属性の仕組みがなく、反映されない | 先頭の属性は本文として更新された（外れ） |
| C-4 移動 | 重複する | 一致 |
| C-5 変更なし | スキップされる | 一致 |
| データベースの種類による費用 | Spanner の Basic は存在する間、課金が続く | 測定できなかった（作成が拒否された） |
| `delete_file` の直後の検索 | 消したファイルは返らない | 一致 |
| `delete_file` のあと5分間の検索 | 一度も返らない | 一致 |
| メタデータと `metadata_filter` | 使える | 使えなかった（外れ） |

## 分かったこと
- 再インポートは変更のないファイルをスキップします。変更したファイルは同じファイル ID のまま内容が更新されました（C-1）。
- 元のファイルを消しても、コーパスに残り、検索にも出ました（C-2）。事例記事の報告と同じ挙動を Serverless モードで確認できました。事例記事のモードは確認していません。削除を反映するにはコーパスのファイルを消す処理が別に要ります。消したあとは直後の検索から返りませんでした。
- 移動は同名の別のファイルとして追加され、重複しました（C-4）。パスが変わると、別のファイルとして扱われます。
- 文書の先頭の属性は RAG Engine ではファイルの本文の一部として扱われ、再インポートで更新されました（C-3）。この属性では閲覧を制限できません。
- この構成（測定時点の Serverless モード）ではメタデータを登録できませんでした。注意が必要なのは `metadata_filter` を指定した検索がエラーにならないことです。絞り込みが効いていると思い込むと、制限したい文書がそのまま返ります。閲覧を制限するなら、部署ごとにコーパスを分けるなど、別の方法が要ります。コーパスを分ける方法は試していません。
- 費用は測れていません。公式のページで分かったのは RAG Engine の Serverless のリソース管理が無料で、ベクトルの保存と検索を担う Agent Retrieval（旧 Vector Search 2.0）には別の料金があることまでで、この構成でいくらになるかは分かっていません。
- 外れた想定は2つです。属性の仕組みがないので属性の変更は反映されないと考えていて、先頭の属性が本文の一部として取り込まれることを見込んでいませんでした。メタデータは公式の API を呼べば使えると考えていましたが、この構成では使えませんでした。

<br>

# 検証5 Cloud Storage のイベントによる自動の取り込み
## 検証の目的
元のファイルの更新を人が反映するのではなく、Cloud Storage のイベントで自動で RAG Engine に取り込めるかと、更新してから検索に反映されるまでの遅れを確かめます。

## 手順
構成は次のとおりです。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    script["lag.py"]
  end
  subgraph gcp["Google Cloud"]
    gcs[("Cloud Storage")]
    ev["Eventarc"]
    fn["Cloud Run 関数"]
    corpus[("RAG Engine<br>コーパス")]
  end
  script -- "アップロード" --> gcs
  gcs -- "object finalized" --> ev --> fn
  fn -- "再インポート" --> corpus
  script -- "2秒おきに検索" --> corpus
```

関数はオブジェクトの名前が `rag/` で始まるイベントを受けると、`rag/` のフォルダ全体を再インポートします。再インポートは変更のないファイルをスキップするので、どのファイルが変わったかは区別しません。

遅れは `lag.py` で測りました。ファイルのアップロードが終わった時刻から、検索が新しい内容を返すまでを 2秒おきの検索で測ります。

1. 宿泊費の規程の金額を 12,000円から13,000円、14,000円、15,000円の順に、1回ずつアップロードして書き換えます（3回）。3回にしたのは関数が起動していない状態（1回目）と起動済みの状態（2回目以降）の差を見るためで、2回目と3回目で傾向を確かめる最小限の回数です
2. 接待交際費の規程を Cloud Storage から削除し、別のファイル（宿泊費の規程、16,000円）を更新して取り込みを起動します。60秒後に、削除した規程が検索に出るかを見ます
3. 1回目の取り込み件数の原因を調べるため、別のコーパスで、分割の指定（256文字・重なり32文字）あり、あり、なし、なし、ありの順に再インポートします（各1回）

:::details 実行したコマンド
ファイル: [`rag_baseline.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_baseline.py)、[`main.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/fn/main.py)、[`lag.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/lag.py)

```bash
gcloud services enable run.googleapis.com cloudfunctions.googleapis.com eventarc.googleapis.com --project=$GOOGLE_CLOUD_PROJECT
cd articles/05-rag/cloud
uv run python -W ignore -I rag_baseline.py     # コーパスの作成と基準の取り込み
cd fn
gcloud functions deploy rag-ingest-a05 --gen2 --project=$GOOGLE_CLOUD_PROJECT --region=us-central1 \
  --runtime=python312 --source=. --entry-point=on_change \
  --trigger-event-filters="type=google.cloud.storage.object.v1.finalized" \
  --trigger-event-filters="bucket=$GOOGLE_CLOUD_PROJECT-rag-docs-a05" --trigger-location=us-central1 \
  --service-account=rag-ingest-a05@$GOOGLE_CLOUD_PROJECT.iam.gserviceaccount.com \
  --trigger-service-account=rag-ingest-a05@$GOOGLE_CLOUD_PROJECT.iam.gserviceaccount.com \
  --build-service-account=projects/$GOOGLE_CLOUD_PROJECT/serviceAccounts/rag-ingest-a05@$GOOGLE_CLOUD_PROJECT.iam.gserviceaccount.com \
  --set-env-vars=PROJECT_ID=$GOOGLE_CLOUD_PROJECT,DOCS_BUCKET=$GOOGLE_CLOUD_PROJECT-rag-docs-a05,CORPUS_NAME=policy-docs-a05 \
  --memory=512Mi --timeout=300s --max-instances=2 --quiet
cd ..
uv run python -W ignore -I lag.py              # アップロードから反映までの遅れ
gcloud logging read 'resource.type=cloud_run_revision AND resource.labels.service_name=rag-ingest-a05 AND (textPayload:"event type" OR textPayload:"imported=")' \
  --project=$GOOGLE_CLOUD_PROJECT --order=asc --format="value(timestamp,textPayload)"
```
:::

:::details 関数のコード（`fn/main.py`）
ファイル: [`main.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/fn/main.py)

```python
"""Cloud Run function (gen2): on a Cloud Storage event, re-import the rag/ prefix into the RAG corpus.

The re-import skips unchanged files (T-46), so one handler serves every event type.
"""
import logging, os, time
import functions_framework
import vertexai
from vertexai import rag

PROJECT = os.environ["PROJECT_ID"]  # set by the deploy; Cloud Run functions do not set GOOGLE_CLOUD_PROJECT
BUCKET = os.environ["DOCS_BUCKET"]
CORPUS = os.environ.get("CORPUS_NAME", "policy-docs-a05")
vertexai.init(project=PROJECT, location="us-central1")


@functions_framework.cloud_event
def on_change(event):
    data = event.data
    name = data.get("name", "")
    t0 = time.time()
    logging.warning("event type=%s object=%s", event["type"], name)
    if not name.startswith("rag/"):
        return
    corpus = next(c for c in rag.list_corpora() if c.display_name == CORPUS)
    r = rag.import_files(corpus.name, [f"gs://{BUCKET}/rag/"])
    logging.warning("imported=%s skipped=%s failed=%s seconds=%.1f", r.imported_rag_files_count,
                    getattr(r, "skipped_rag_files_count", None), r.failed_rag_files_count, time.time() - t0)
```
:::

## 結果
| 回 | 更新 | 反映までの遅れ | 関数のログ |
| --- | --- | --- | --- |
| 1（コールドスタート） | 12,000円→13,000円 | 20.2秒 | 9件を取り込み、19.7秒 |
| 2 | 13,000円→14,000円 | 5.4秒 | 1件を取り込み、8件スキップ。4.7秒 |
| 3 | 14,000円→15,000円 | 2.2秒 | 1件を取り込み、8件スキップ。5.8秒 |

アップロード4回（上の3回と削除の確認のための1回）に対して、関数の呼び出しも4回で、重複はありませんでした。削除の確認では接待交際費の規程を消し、別のファイルを更新して取り込みを起動しても、消した規程は検索に出て、コーパスにも残りました。

分割の指定を切り替えた再インポートの結果は次のとおりです。内容は5回とも同じです。

| 順 | 分割の指定 | 取り込み・スキップ |
| --- | --- | --- |
| 1 | あり | 9件・0件 |
| 2 | あり | 0件・9件 |
| 3 | なし | 9件・0件 |
| 4 | なし | 0件・9件 |
| 5 | あり | 9件・0件 |

:::details 実際の出力（分割の指定を切り替えた再インポート）
保存した JSON の該当の件を1行にまとめました。実行したコードは [`rag_extra.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/rag_extra.py) です。全体は [`4_rag_engine_delete_metadata.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/4_rag_engine_delete_metadata.json) にあります。

```text
{"tag": "import1", "t_jst": "09:03:19", "chunk_config": "256/32", "seconds": 20.9, "imported": 9, "skipped": 0, "failed": 0}
{"tag": "import2_same", "t_jst": "09:03:22", "chunk_config": "256/32", "seconds": 2.8, "imported": 0, "skipped": 9, "failed": 0}
{"tag": "import3_noconfig", "t_jst": "09:03:43", "chunk_config": "none", "seconds": 21.1, "imported": 9, "skipped": 0, "failed": 0}
{"tag": "import4_noconfig", "t_jst": "09:03:46", "chunk_config": "none", "seconds": 3.2, "imported": 0, "skipped": 9, "failed": 0}
{"tag": "import5_config", "t_jst": "09:04:12", "chunk_config": "256/32", "seconds": 26.1, "imported": 9, "skipped": 0, "failed": 0}
```
:::

:::details 関数のログ（Cloud Logging から取得）
全体は [`5_function_log.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/5_function_log.txt) です。

```text
2026-12-06T13:10:58.941388Z	event type=google.cloud.storage.object.v1.finalized object=rag/lodging.md
2026-12-06T13:11:18.610294Z	imported=9 skipped=0 failed=0 seconds=19.7
2026-12-06T13:11:19.499185Z	event type=google.cloud.storage.object.v1.finalized object=rag/lodging.md
2026-12-06T13:11:24.164918Z	imported=1 skipped=8 failed=0 seconds=4.7
2026-12-06T13:11:25.999621Z	event type=google.cloud.storage.object.v1.finalized object=rag/lodging.md
2026-12-06T13:11:31.754791Z	imported=1 skipped=8 failed=0 seconds=5.8
2026-12-06T13:11:35.316767Z	event type=google.cloud.storage.object.v1.finalized object=rag/lodging.md
2026-12-06T13:11:40.825255Z	imported=1 skipped=7 failed=0 seconds=5.5
```
:::

:::details 結果の JSON（反映までの遅れ）
全体は [`5_lag.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/5_lag.json) です。

```json
[
 {
  "round": 1,
  "from": "12,000",
  "to": "13,000",
  "lag_seconds": 20.2,
  "at": "22:11:18"
 },
 {
  "round": 2,
  "from": "13,000",
  "to": "14,000",
  "lag_seconds": 5.4,
  "at": "22:11:24"
 },
 {
  "round": 3,
  "from": "14,000",
  "to": "15,000",
  "lag_seconds": 2.2,
  "at": "22:11:28"
 },
 {
  "round": "delete",
  "entertainment_still_retrieved": true,
  "files": [
   "deadline.md",
   "entertainment.md",
   "exec_travel.md",
   "lodging.md",
   "long_rules.md",
   "meeting.md",
   "receipts.md",
   "travel-v1.md",
   "travel-v2.md"
  ],
  "at": "22:12:36"
 }
]
```
:::

次の表は想定と結果の対応です。

| 項目 | 想定 | 結果 |
| --- | --- | --- |
| 1回目の遅れ（コールドスタート） | 20〜90秒（根拠のない目安） | 20.2秒（判定しない） |
| 2回目以降の遅れ | 10〜40秒（根拠のない目安） | 5.4秒、2.2秒（判定しない） |
| ファイルの更新 | 検索が新しい金額を返す | 一致 |
| ファイルの削除 | 反映されない | 一致 |
| 同じアップロードでの複数回の呼び出し | あり得る | 起きなかった（当たり外れは判定しない） |
| 1回目に9件を取り込んだ原因 | 分割の設定の違い | 一致 |
| 分割の指定なしで続けて2回 | 2回目は9件スキップ | 一致 |

「2回目は9件」は文書が9件で、公式の記載では内容と設定が同じファイルはスキップされることが根拠です。

## 分かったこと
- Cloud Storage のイベントで取り込みを起動すると、アップロードから検索への反映まで、コールドスタートで20秒、以降は2〜5秒でした。1回目と2回目は遅れの大半が再インポートの所要でした。
- 1回目の関数が9件すべてを取り込んだ原因は分割の設定の違いでした。基準の取り込みは256文字・重なり32文字を指定し、関数は指定していません。別のコーパスでの再インポートでは内容が同じでも、分割の設定が変わると全件が取り込み直されます。
- 3回目は関数のログの所要（5.8秒）より短い2.2秒で、検索が新しい内容を返しました。再インポートの完了より前に、検索に反映された可能性があります。
- 削除のイベントは設定しておらず、再インポートも削除を反映しません。自動の取り込みでも元のファイルを消した結果は検索に反映されませんでした。
- 遅れの秒数は事前に見当をつける根拠がなかったので、想定の当たり外れは判定せず、測定値だけを載せています。

## デプロイで必要な権限と設定
関数のデプロイでは次の3点で止まりました。同じ操作をする場合に必要な設定です。

| 失敗 | 原因 | 対応 |
| --- | --- | --- |
| トリガーの作成が拒否された | API を有効にした直後で、Eventarc のサービスエージェントの権限が揃っていなかった（エラー文の内容。[公式](https://docs.cloud.google.com/eventarc/docs/run/create-trigger-storage-gcloud)にも、初回は用意が遅れる場合があると書かれています） | 時間をおいてから再実行 |
| ビルドが失敗した | 既定のビルド用サービスアカウントに権限がなかった | 記事5専用のサービスアカウントをビルドに指定 |
| 起動に失敗した | 関数のコードが `GOOGLE_CLOUD_PROJECT` を前提にしていたが、Cloud Run の関数には設定されていなかった（`KeyError`） | 環境変数 `PROJECT_ID` を渡すように変更 |

:::details 実際の出力（デプロイの失敗）
エラーの行を取り出し、長い行は途中で省きました。全体は [`5_deploy_errors.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/5_deploy_errors.txt) にあります。

```text
message=[Validation failed for trigger projects/<PROJECT>/locations/us-central1/triggers/rag-ingest-a05-<ID>: Invalid resource state for "": Permission denied while using the Eventarc Service Agent. …
message=Build failed with status: FAILURE. Could not build the function due to a missing permission on the build service account. …
message=Could not create or update Cloud Run service rag-ingest-a05, Container Healthcheck failed. …
KeyError: 'GOOGLE_CLOUD_PROJECT'
```
:::

<br>

# 検証6 ADK の検索ツールと関数ツールの併用
## 検証の目的
`VertexAiSearchTool` と `VertexAiRagRetrieval` を通常の関数ツールと同じエージェントで使えるかを実モデルで確かめます。ADK のソースには `VertexAiSearchTool` が複数のツールと一緒に使われるとき、`bypass_multi_tools_limit=True` を指定すると関数宣言の `DiscoveryEngineSearchTool` に置き換える処理があります。この指定の有無も比べます。この指定があるのは ADK のソースのコメントによると、組み込みの検索ツール（モデル側で検索が動くもの）は他のツールと一緒に使えないためです。指定すると、検索は ADK 側で実行する関数ツールになります。`VertexAiRagRetrieval` は Gemini のモデルではモデル側の検索として設定されます。

## 手順
```mermaid
flowchart LR
  subgraph local["手元のPC"]
    agent["単体のエージェント"]
    gt["get_time<br>関数ツール"]
  end
  subgraph gcp["Google Cloud"]
    gemini["Gemini"]
    store[("データストア<br>またはコーパス")]
  end
  agent --> gemini
  agent --> gt
  gemini -- "既定: モデル側で検索" --> store
  agent -- "bypass: 関数として検索" --> store
```

現在時刻を返す関数ツール `get_time`（検証コードの関数）と検索ツールを同じエージェントに載せ、`gemini-3.5-flash-lite`（場所は `global`）で動かします。検索ツールを載せる構成は5つで、各構成を1回ずつ動かしました。

```python
tools=[VertexAiSearchTool(data_store_id=DS)]                                                  # 検索のみ（対照）
tools=[get_time, VertexAiSearchTool(data_store_id=DS)]                                        # 既定
tools=[get_time, VertexAiSearchTool(data_store_id=DS, bypass_multi_tools_limit=True)]         # bypass
tools=[rag_tool()]                                                                            # RAG 検索のみ（対照）
tools=[get_time, rag_tool()]                                                                  # RAG 検索と関数ツール
```

質問は併用の構成が「宿泊費の上限を規程で調べて、そのあと現在時刻も教えて。」、検索のみの構成が「宿泊費の上限を規程で調べて教えて。」です。どのツールが使われたかは関数呼び出し（`function_call`）と検索の根拠を示す `grounding_metadata` が付いたイベントで確かめます。

:::details 実行したコマンド
ファイル: [`t49_search.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/t49_search.py)、[`t49_rag.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/t49_rag.py)

```bash
cd articles/05-rag/cloud
GOOGLE_CLOUD_LOCATION=global T49_MODEL=gemini-3.5-flash-lite uv run python -W ignore -I t49_search.py
uv run python -W ignore -I t49_rag.py
```
`t49_search.py` は Vertex AI Search のデータストアが、`t49_rag.py` は RAG Engine のコーパスがある間に実行します。
:::

## 結果
| ツールの構成 | 呼ばれたもの | 回答 |
| --- | --- | --- |
| `VertexAiSearchTool` のみ | `grounding_metadata` | 宿泊費の上限を答えた（13,000円） |
| `VertexAiSearchTool`（既定）と関数ツール | `get_time`、`grounding_metadata` | 両方が使われ、エラーなく回答した |
| `VertexAiSearchTool`（bypass）と関数ツール | `discovery_engine_search`、`get_time`（どちらも関数呼び出し） | 両方が使われ、エラーなく回答した |
| `VertexAiRagRetrieval` のみ | `grounding_metadata` | 宿泊費の上限を答えた（13,000円） |
| `VertexAiRagRetrieval` と関数ツール | `get_time`、`grounding_metadata` | 両方が使われ、エラーなく回答した |

保存した回答は先頭の200文字だけなので、併用の判定は呼び出しの記録とエラーの有無で行っています。

:::details 結果の JSON（抜粋。回答の本文は省略）
全体は [`6_search_tool.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/6_search_tool.json)、[`6_rag_tool.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/6_rag_tool.json) にあります。

```json
[
  {
    "label": "search_only",
    "model": "gemini-3.5-flash-lite",
    "calls": [
      "grounding_metadata"
    ],
    "error": null
  },
  {
    "label": "search_default+function",
    "model": "gemini-3.5-flash-lite",
    "calls": [
      "get_time",
      "grounding_metadata",
      "grounding_metadata"
    ],
    "error": null
  },
  {
    "label": "search_bypass+function",
    "model": "gemini-3.5-flash-lite",
    "calls": [
      "discovery_engine_search",
      "get_time"
    ],
    "error": null
  },
  {
    "label": "rag_only",
    "model": "gemini-3.5-flash-lite",
    "calls": [
      "grounding_metadata"
    ],
    "error": null
  },
  {
    "label": "rag+function",
    "model": "gemini-3.5-flash-lite",
    "calls": [
      "get_time",
      "grounding_metadata"
    ],
    "error": null
  }
]
```
:::

次の表は想定と結果の対応です。

| 構成 | 想定 | 結果 |
| --- | --- | --- |
| `VertexAiSearchTool`（既定）と関数ツール | 拒否されるか、無視される | 使えた（外れ） |
| `VertexAiSearchTool`（bypass）と関数ツール | 使える | 一致 |
| `VertexAiRagRetrieval` と関数ツール（1つ目の想定） | 使える | 使えた（当たり外れは数えない） |
| `VertexAiRagRetrieval` と関数ツール（2つ目の想定） | 拒否されるか、無視される | 使えた（当たり外れは数えない） |
| `gemini-2.5-flash`（`us-central1`） | 見つからない | 一致 |
| `gemini-2.5-flash`（`global`） | 分からない | 見つからない（当たり外れは判定しない） |
| `gemini-3.5-flash-lite`（`us-central1`） | 見つからない | 一致 |
| `gemini-3.5-flash-lite`（`global`） | 応答がある | 一致 |

`VertexAiRagRetrieval` の併用は1つ目の想定を書いたあとに「組み込みの検索の設定になるので使えないかもしれない」と考え直し、両方の想定を残して比べました。逆の想定を2つ置いたので、件数には数えていません。

## 分かったこと
- この構成（`gemini-3.5-flash-lite`、場所は `global`）では5つの構成すべてが動きました。既定の `VertexAiSearchTool` も関数ツールと同じエージェントで使えました。
- 既定は検索がモデル側のグラウンディング（`grounding_metadata`）として動き、bypass は検索が関数呼び出し（`discovery_engine_search`）として動きます。呼ばれ方が違います。bypass には `google-cloud-discoveryengine`（`google-adk[gcp]`）が要ります。
- モデルと場所の組み合わせで使えたのは `gemini-3.5-flash-lite`（`global`）だけでした（下の表）。`gemini-2.5-flash` は `us-central1` と `global` のどちらでも、このプロジェクトでは公開モデルとして見つからないというエラー（HTTP 404）になりました。他のプロジェクトでの結果は検証対象外です。
- 外れた想定は既定の `VertexAiSearchTool` の併用です。組み込みの検索ツールは関数ツールと併用できないと考えていました。併用できた理由は確認していません。

| モデル | `us-central1` | `global` |
| --- | --- | --- |
| `gemini-2.5-flash` | モデルが見つからない | モデルが見つからない |
| `gemini-3.5-flash-lite` | モデルが見つからない | 応答あり |

:::details 実際の出力（モデルと場所の確認）
保存した JSON を1件1行にまとめました。長いエラー文は保存の時点で途中までです。実行したコードは [`recheck_models.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/cloud/recheck_models.py) です。全体は [`6_models.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/05-rag/logs/6_models.json) にあります。

```text
{"model": "gemini-2.5-flash", "location": "us-central1", "t_jst": "23:41:46", "ok": false, "error": "ClientError: 404 NOT_FOUND. {'error': {'code': 404, 'message': 'Publisher model `projects/<PROJECT>/locations/us-central1/publishers/google/models/gemin"}
{"model": "gemini-2.5-flash", "location": "global", "t_jst": "23:41:48", "ok": false, "error": "ClientError: 404 NOT_FOUND. {'error': {'code': 404, 'message': 'Publisher model `projects/<PROJECT>/locations/global/publishers/google/models/gemini-2.5"}
{"model": "gemini-3.5-flash-lite", "location": "us-central1", "t_jst": "23:41:48", "ok": false, "error": "ClientError: 404 NOT_FOUND. {'error': {'code': 404, 'message': 'Publisher model `projects/<PROJECT>/locations/us-central1/publishers/google/models/gemin"}
{"model": "gemini-3.5-flash-lite", "location": "global", "t_jst": "23:41:49", "ok": true, "text": "2"}
```
:::

<br>

# まとめ
## 確かめたこと
| 確かめたこと | 結果 |
| --- | --- |
| 検索の外れ、古い版 | 先頭に来てもエラーを示さない（検証1） |
| 検索の失敗 | `error`（エラー）として見える。`silent_wrong`（誤答）は0件（検証1） |
| 閲覧の制限（自作、検索の段階で除く） | 制限した文書が営業に返ったことは0件。ただし権限のある人に正しく答えるとは限らない（検証1） |
| 元の文書の変更・削除・属性だけの変更 | 取り込むまで古い内容が返る（検証2、3、4） |
| 削除の反映 | 自作は消える。Vertex AI Search は `FULL` だけ。RAG Engine は再インポートでは消えず、コーパスのファイルを消すと消える（検証2、3、4） |
| 取り込みの自動化 | Cloud Storage のイベントで20.2秒、2回目以降は2.2〜5.4秒（検証5） |
| ADK の検索ツールの併用 | `gemini-3.5-flash-lite` で、5つの構成すべてが動いた（検証6） |

事前の想定は当たり外れを判定できる項目を合わせて75件でした。64件が当たり、11件が外れました。件数は検証1と2が想定ファイルの項目の数、検証3〜6が「想定と結果」の表の行の数です。「分からない」「あり得る」と書いた項目、測れなかった項目、逆の想定を2つ置いた項目は数えていません。秒数や分数を合否の線にした4件も線の根拠がないので数えていません。

| 検証 | 内容 | 想定の件数 | 外れ |
| --- | --- | --- | --- |
| 1 | 自作の検索 | 20 | 4（ACL-2、5、7、8） |
| 2 | 自作の取り込み | 27 | 0 |
| 3 | Vertex AI Search | 11 | 4（`FULL` のあとの検索、移動、絞り込みの可否、`FULL` の完了直後の検索） |
| 4 | RAG Engine | 8 | 2（属性だけの変更、メタデータによる絞り込み） |
| 5 | Cloud Storage のイベント | 4 | 0 |
| 6 | ADK の検索ツール | 5 | 1（`VertexAiSearchTool` の併用） |
| 合計 | | 75 | 11 |

## 自分の理解
- 索引は元の文書を取り込んで作ったコピーです。元の文書と索引は別のものなので、元の文書を変えただけでは検索の結果は変わりません。取り込みをいつ実行するかが古い内容が返る期間を決めます。
- RAG の更新では本文の変更を反映するだけでは足りません。削除と属性だけの変更は本文の変更とは違う形で影響します。削除は基盤と取り込みの種類によって、反映されたり、されなかったりします。属性を閲覧の制限に使う場合、属性だけの変更は反映までの間、制限が効きません。
- 見えない失敗は見える失敗より気づきにくいと理解しました。検索の失敗は `error` として見えましたが、検索の外れ、権限の喪失、削除の未反映はどれもエラーにならず、答えの根拠が違うだけの形で返りました。根拠になった文書を答えと一緒に確かめられるようにしておく必要があります。

<br>

# 運用上の考慮点
製品やライブラリの側で決まることと、今回の作り方で変わることに分けます。実測は2026年12月の、この記事の環境（Vertex AI Search は標準エディション、RAG Engine は `us-central1` の Serverless モード、`google-adk` 2.16.0）で確かめた範囲です。

## 製品やライブラリの仕様
別の実装でも当てはまると考えられる項目です。

| 考慮点 | 由来 | 裏付けと範囲 |
| --- | --- | --- |
| 元の文書を変えても、取り込むまで検索の対象は古いままです。権限に関わる属性も同じなので、急いで取り込む必要があります | Google Cloud（Vertex AI Search、RAG Engine） | 本文と属性の変更を実測（検証3、4） |
| Vertex AI Search の削除の反映には `FULL` を使います。`INCREMENTAL` は追加と更新だけです | Google Cloud（Vertex AI Search） | [公式](https://docs.cloud.google.com/gemini/enterprise/docs/refresh-data)の削除の説明は BigQuery が例です。Cloud Storage のソースでの削除は実測（検証3） |
| `FULL` の完了後もしばらく検索が消した文書を返すことがあります。削除の確認は時間をおいて複数回検索します | Google Cloud（Vertex AI Search） | 実測4回で5〜35秒後まで（検証3）。公式の記載は確認できていません。時間の上限は分かりません |
| RAG Engine の再インポートは元のファイルの削除を反映しません。コーパスのファイルを消す処理が別に要ります | Google Cloud（RAG Engine） | 実測（検証4、5）。[公式](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/use-data-connectors)に削除の扱いの記載は確認できていません |
| RAG Engine の再インポートは内容と分割の設定が変わらないファイルをスキップします。分割の指定を変えると取り込み直しになります | Google Cloud（RAG Engine） | 公式の記載と実測（検証5） |
| この構成の RAG Engine ではメタデータの登録が未実装のエラーになり、`metadata_filter` を指定してもエラーなしで絞り込まれませんでした。制限したい文書が返らないことを確かめてから使います | Google Cloud（RAG Engine、`v1beta1`） | Serverless モードで、指定の書き方4通りの実測（検証4）。ほかの書き方やモード、公式の対応状況は確認していません |
| 新しいプロジェクトでは RAG Engine の Spanner モードを作れない場合があります | Google Cloud（RAG Engine） | 拒否のエラー文（検証4）。[モードの切り替えの公式ページ](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/switching-modes)ではこの制限の記載を確認できませんでした |
| Cloud Storage のトリガーを初めて作るときは Eventarc のサービスエージェントの用意が遅れて失敗することがあります。時間をおいて再実行します | Google Cloud（Eventarc） | [公式の記載](https://docs.cloud.google.com/eventarc/docs/run/create-trigger-storage-gcloud)と実測（検証5） |

## 今回の構成に依存すること
検証コードの作りや、設定の選び方で変わる項目です。

| 考慮点 | 何に依存するか |
| --- | --- |
| 更新から検索への反映はイベントで取り込む構成で2.2〜20.2秒でした。仕様として決まった時間ではありません | 関数がフォルダ全体を再インポートする作り、文書9件、分割の指定の有無、関数の起動状態、リージョン（検証5） |
| 削除を反映しても「該当なし」にならず、別の規程が返りました。自作の検索では足切りの値で変わります。RAG Engine でも消した後の検索には別のファイルが返りました | 自作は[`retriever.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/rag/retriever.py)の下限（共通の2文字の組が2つ以上、点数2.5以上）。RAG Engine はしきい値を指定しない検索（指定した場合は確認していません） |
| 属性の変更で閲覧を制限できるのは検索のときに属性で絞り込む作りにした場合です | 自作は部署で候補を除くコード、Vertex AI Search は呼び出し側が指定する絞り込みの条件（検証1、3） |
| 検索の失敗は `error`（エラー）として見え、外れや権限の喪失はエラーになりませんでした。根拠になった文書を確かめられるようにします | 自作の検索と、結果をそのまま返すスタブモデル。実モデルの言い回しでどう見えるかは確認していません |
| 関数のコードはプロジェクト ID を自分で指定した環境変数（`PROJECT_ID`）で受け取ります | 当初のコードが `GOOGLE_CLOUD_PROJECT` を前提にしていて起動に失敗しました。この環境の実測で、公式ページでは自動で設定されるかの記載を確認できませんでした |
| ビルドに使うサービスアカウントと、その権限を確かめます | プロジェクトの設定。既定のアカウントは[作成の時期などで違い](https://docs.cloud.google.com/build/docs/cloud-build-service-account-updates)、この環境では権限が足りませんでした |

:::message
注意: 次のことは確かめていません。

対象外にしたもの（理由）:

- RAG Engine の Spanner モード（作成が拒否された）
- Serverless 以外のモードでの RAG Engine のメタデータによる絞り込み（Spanner モードを作れなかった）
- Vertex AI Search と RAG Engine での途中の失敗（C-6。失敗を注入する仕組みを作ったのは自作の取り込みだけ）
- 事例記事の報告がどのモードのものか（自分の構成での挙動を確かめることが目的）
- 外部のベクトルデータベース（ADK の専用ツールがある基盤に絞った）

確認できるが、まだ実施していないもの:

- Cloud Storage の削除イベントで、コーパスのファイルを消す処理を動かすこと
- パスから文書 ID を作る方式の移動
- 部署ごとにコーパスを分けて閲覧を制限する方法
- `gemini-3.5-flash-lite` 以外のモデルでの検索ツールの併用
- `FULL` の完了後に検索が消した文書を返す期間の上限（4回の確認では35秒以内）
- RAG Engine の Serverless の単価
- 実モデルが複数の候補から正しい版を選べるか
- 文書が増えたときの検索の精度
:::

<br>

# おわりに
RAG では元の文書を変えても索引に取り込むまでは古い内容がエラーなしで返ること、検索の外れや権限の喪失が無関係な答えとして返ることがあることを実際に検証して確認しました。削除の反映が基盤ごとに違うことと、新しいプロジェクトでは Spanner モードを作れず、予定していた構成で測れなかったことは動かすまで分かりませんでした。想定が外れた項目は[まとめ](#まとめ)の表のとおりです。`FULL` の完了後も検索が消した文書を返すことは最初の想定には入っていませんでした。RAG Engine のメタデータによる絞り込みは使えず、指定してもエラーにならないことも分かりました。

<br>

# 参考リンク
- [Refresh structured and unstructured data（Google Cloud）](https://docs.cloud.google.com/gemini/enterprise/docs/refresh-data)
- [Use data ingestion with RAG Engine（Google Cloud）](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/use-data-connectors)
- [Vertex AI RAG Engine のナレッジベース更新で踏んだ落とし穴（DevelopersIO）](https://dev.classmethod.jp/articles/vertex-ai-rag-engine-kb-sync-pitfalls/)
- [Vertex AI Search の料金（Google Cloud）](https://cloud.google.com/generative-ai-app-builder/pricing)
- [RAG Engine の課金（Google Cloud）](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-engine-billing)
- [RAG Engine のモードの切り替え（Google Cloud）](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/switching-modes)
- [Agent Retrieval（旧 Vector Search 2.0）（Google Cloud）](https://docs.cloud.google.com/vertex-ai/docs/vector-search-2/overview)
