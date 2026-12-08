---
title: "ADKのマルチエージェントの障害時の挙動について実行して確認する"
emoji: "💥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "a2a", "faultinjection", "ai"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の6日目の記事です。

# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。ADK でマルチエージェントを作って学ぶ中で、部品に障害が起きたときに、どのユースケースがどう壊れるのかを実際に検証して確認しました。

## 検証の背景と目的
マルチエージェントは利用者の質問を受けて担当に振り分ける窓口のエージェント（orchestrator）、規程や申請状況を担当する専門エージェント、会話を保存するセッションの保存先、モデルの呼び出しなど、複数の部品でできています。どの部品が壊れても質問に答えられなくなるわけではなく、壊れた部品を通る質問だけが失敗することもあります。部品ごとの影響の範囲と失敗が利用者にどう見えるかを理解するために、障害を意図的に起こして、次の3点を確認しました。

- 障害を起こした部品を通る質問と通らない質問で結果がどう分かれるか
- 失敗がエラーとして利用者に伝わるか。エラーを示さずに誤った内容を返したり（`silent_wrong`）、応答が返らなかったり（`hang`）しないか。`silent_wrong` は誤りに気付けない回答、`hang` は応答なしを指します
- 実モデルでも LLM を呼ばないときと同じ分類になるか

`silent_wrong` と `hang` は、前提知識の[障害の注入と応答の分類](#障害の注入と応答の分類)で説明しています。業務ではエラーを示さない失敗と応答が返らない失敗がエラーとして返る失敗よりも気付きにくく、影響が大きいと考えているため、この2つが出るかを特に見ました。

## 検証した障害と選んだ理由
障害の種類はマルチエージェントを構成する部品ごとに選びました。ADK が提供する部品のうち、障害が利用者の質問に直接影響するものを対象にしています。

| 障害 | 対象の部品 | 選んだ理由 |
| --- | --- | --- |
| モデル呼び出しのレート制限（HTTP 429） | モデル | すべてのエージェントが通る部品で実運用でも起こりうる |
| セッションの保存先の利用不可、書き込みの失敗 | セッションの保存先 | すべての質問が通る。保存先の一部の操作だけが失敗する場合も確かめる |
| A2A 呼び出しのタイムアウト | エージェント間の呼び出し（A2A はエージェント同士が通信するためのプロトコル） | 専門エージェントを使う質問だけが通る |
| 専門エージェントの停止 | 専門エージェントのプロセス | 担当ごとに影響が分かれるかを見る |
| 呼び出し権限の剥奪 | 認可 | クラウドでは IAM で起きる。取り消した直後に効くかを見る |

検証は次の6つです。上の表は障害の種類で、1つの検証が複数の障害を扱うことがあります。

| 検証 | 起こす障害 | 確認すること |
| --- | --- | --- |
| 検証1 | 専門エージェントの停止、モデル呼び出しのレート制限、セッションの保存先の利用不可、A2A のタイムアウト | 毎回失敗する障害がどのユースケースに及ぶか |
| 検証2 | モデル呼び出しの一部の失敗 | 通る呼び出しの数で成功率が見積もれるか |
| 検証3 | セッションの保存先の書き込みの失敗と喪失 | 保存先の一部の操作だけが失敗すると何が起きるか |
| 検証4 | 呼び出し権限の剥奪（手元） | 認証の拒否が利用者にどう見えるか |
| 検証5 | 専門エージェントの停止、A2A のタイムアウト、セッションの保存先の利用不可（実モデル） | スタブと同じ分類になるか |
| 検証6 | 呼び出し元の IAM ロールの取り消し（Google Cloud） | 取り消しと復旧が反映されるまでの時間と失敗の形 |

まずは壊した部品を使うと毎回失敗する障害を与えました。部品を止める、呼び出しを拒否するといった形のほか、専門エージェントの返事を6秒遅らせて呼び出し側が3秒で打ち切る形も含みます。毎回失敗させると、結果が「障害を起こした部品をその質問が通るか」だけで決まり、影響の範囲を切り分けて見られます。そのうえで、一部の呼び出しだけが失敗する場合と保存先の一部の操作だけが失敗する場合も確かめました。

検証の大半は LLM を呼ばず、決まった応答を返すスタブのモデルで行いました。スタブは同じ入力に同じ出力を返すので、結果の違いが障害だけで生じ、何度でも費用なしで繰り返せます。スタブと実モデルで障害の分類を比べたのは検証5だけです。検証6も実モデルを使いますが、確認するのは呼び出し権限の取り消しです。

## 検証前の想定と検証の進め方
動かす前に結果の想定を書いてコミットしました。検証したあとで想定と結果を突き合わせます。想定が外れた箇所は理解が足りていなかった点です。検証に使ったコードと想定は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあり、想定は[コミット履歴](https://github.com/handy-dd18/gcp-multi-agent-lab/commits/main/articles/03-fault-injection/predictions)から、測定より前に書いたことを確認できます。

## シリーズの構成
本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解するシリーズの3本目で、全部で5本あります。1本目と2本目はエージェントを構成する部品の挙動、3本目は部品が壊れたときの影響、4本目と5本目は業務で使うときに加わる権限や文書検索を確認します。

| # | 題材 | 確認すること |
| --- | --- | --- |
| 1 | [状態の置き場所](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state) | 再起動や再デプロイのあとに、会話履歴と記憶が残るか |
| 2 | [専門エージェントの分割単位](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-02-split-unit) | 専門エージェントを同じプロセスで呼ぶ場合と別のプロセスにして呼ぶ場合の違い |
| 3（本記事） | 障害注入 | 部品に障害を起こしたとき、どのユースケースがどう壊れるか |
| 4 | [権限の分離とトレース](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-04-permissions-tracing) | 権限をエージェントごとに分ける方法と 1つの問い合わせが複数のエージェントを通る様子の追跡 |
| 5 | [RAG と元の文書の更新](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-05-rag) | 検索が外れたり古い版を引いたりしたときの応答と元の文書を更新したときの反映 |

3本目の位置づけは1本目と2本目で確認した部品を壊して見ることです。1本目は保存先の違いを、2本目は専門エージェントの呼び方の違いを扱いました。本記事はそれらの部品が使えなくなったときに何が起きるかを扱います。

<br>

# サマリ
検証して確認した結果と理解したことをまとめます。

:::message
orchestrator、専門エージェント、スタブなどの用語、応答の分類（`success` は成功、`degraded` は一部だけ回答、`error` はエラー、`silent_wrong` はエラーを示さない誤り、`hang` は応答なし）と UC-1〜UC-5 のユースケースは、[前提知識](#前提知識)で説明しています。
:::

## 何が起きたか
障害ごとに利用者に起きたことと起きなかったことを並べました。

| 障害 | 起きたこと | 起きなかったこと |
| --- | --- | --- |
| 専門エージェント（申請状況）の停止 | 申請状況の質問（UC-2）はエラー、規程と申請状況の組み合わせの質問（UC-3）は規程の部分だけ答える縮退 | 規程の質問（UC-1）、会話の続き（UC-4）、記憶（UC-5）への影響 |
| モデルのレート制限 | 5つのユースケースすべてがエラー | 一部だけ成功するユースケース |
| セッションの保存先の利用不可 | 5つのユースケースすべてがエラー | 一部だけ成功するユースケース |
| A2A 呼び出しのタイムアウト（3秒） | UC-1〜3がエラー（3秒で返る） | UC-4 と UC-5 への影響、`hang` |
| モデル呼び出しの30%が失敗 | 通るモデル呼び出しが多い質問ほど成功率が下がる（400件） | `silent_wrong`、`hang` |
| セッションの保存先の書き込みだけが失敗 | 5つのユースケースすべてがエラー | 読み取りだけが成功して続行すること |
| セッションの保存先の書き込みがエラーなしで失われる | 5つのユースケースすべてが `hang`（応答が返らない） | エラーの表示、`silent_wrong` |
| 呼び出し権限の剥奪（ローカル） | UC-1〜3が0.1秒でエラー | UC-4 と UC-5 への影響 |
| 実モデルでの専門エージェントの停止と A2A のタイムアウト | 失敗を利用者向けの文面で伝える回答。自動分類は5件を `silent_wrong` と判定した | 誤りを隠した回答（0件） |
| クラウドで呼び出し元のロールを外す | 外してから42秒後までは呼び出しが成功し、53秒後から権限がないという拒否（HTTP 403 `PERMISSION_DENIED`）。戻してから呼び出しが成功するまで約90秒 | ロールを外した直後に拒否されること |

「起きなかったこと」の列は想定していて起きなかったことや影響が及ばなかった範囲を示します。影響の範囲は及んだ範囲と及ばなかった範囲の両方で分かるためです。

表の補足は次のとおりです。

- 障害を起こしたあと、復旧すると、UC-1〜4 は検証したすべての障害で成功に戻りました。UC-5 は実モデルでは基準の時点で結果が一定せず、復旧の判定に使えませんでした（検証5）。
- 検証5の「`silent_wrong` と判定された5件」は、回答を読むとどれも失敗を利用者に伝えていました。4件はエラーを示す語の不足による自動分類の誤りで、残る1件は基準（障害なし）でも分類が揺れる UC-5 です。
- クラウドの検証（検証6）は専門エージェントではなく、サンプルのエージェントを Agent Runtime にデプロイして行いました。orchestrator 経由の経路は本記事の検証対象外で4本目の記事で扱います。

## 理解したこと
- 障害の影響は壊れた部品を通る質問の範囲で決まります。すべての質問が通る部品（モデル、セッションの保存先）が壊れると全部が失敗し、専門エージェントのような担当ごとの部品ならその担当に関わる質問だけが失敗します（手元、スタブ。検証1の20件と検証4の5件）。
- 失敗の形はエラーとは限りません。セッションの書き込みがエラーなしで失われるとエラーは出ず、応答が返らない状態（`hang`）になりました。同じ呼び出しが繰り返されます（1つのプロセスの構成では ADK の上限の500回まで）。ここまでは手元のスタブで5つのユースケースを1件ずつ確認した結果です。
- 一部の呼び出しだけが失敗する場合、質問の成功率はその質問が通る呼び出しの数で見積もれます。専門エージェントを呼ぶ質問は通る呼び出しが多く、成功率が低くなります（手元、スタブ、400件）。
- 実モデルの回答は失敗を利用者向けの文面で伝えます。語の一致でエラーを判定する仕組みではこの文面を見落とします（手元、Gemini 3.5 Flash-Lite、障害の最中の15件）。
- 権限の取り消しはすぐには効きません。取り消してから拒否に変わるまで50秒〜1分半ほどかかりました（Google Cloud、サンプルのエージェント、2回の実行）。

<br>

# 前提知識
## ADK とこの記事で使う用語
ADK は LLM を使って問い合わせに答えるエージェントを Python などで書くためのフレームワークです。この記事には次の用語が出てきます。

| 用語 | 意味 |
| --- | --- |
| エージェント | LLM と指示、使える道具（ツール）をまとめた問い合わせに答える単位 |
| ツール | エージェントが呼べる機能。ほかのエージェントをツールとして呼ぶこともできる |
| orchestrator | 利用者の質問を受け、どの専門エージェントに任せるかを決めて呼び、結果をまとめて返すエージェント。この記事のマルチエージェントの窓口 |
| 専門エージェント | 特定の担当だけを答えるエージェント。この記事では規程の担当（`policy_agent`）と申請状況の担当（`status_agent`）の2つ |
| セッション | 利用者とエージェントの1つの会話。セッション ID で区別する |
| イベント | セッションに記録される発話や応答などの1件ずつの記録。会話履歴はこのイベントの並び |
| 記憶（Memory） | 別の会話で使うために利用者ごとに保存しておく情報 |
| A2A | エージェント同士が通信するためのプロトコル（[公式](https://a2a-protocol.org/latest/)） |
| A2A サーバー | エージェントを A2A のリクエストで呼べるようにした HTTP サーバー。エージェントと同じプロセスで動き、リクエストを受けるとそのエージェントが答える。リクエストを別のエージェントへ中継する役ではない（[ADK の説明](https://adk.dev/a2a/intro/)）。この記事では専門エージェントごとに別のプロセスで動かした |
| タスク | A2A でエージェントに依頼した1件の処理とその状態（[公式](https://a2a-protocol.org/latest/topics/key-concepts/)） |
| タスクストア | A2A サーバーがタスクを保存する場所。ADK の `to_a2a` は既定でメモリ（`InMemoryTaskStore`）に置く（[ADK の説明](https://adk.dev/a2a/quickstart-exposing/)） |
| スタブ | LLM の代わりに質問のキーワードから決まった応答を返す検証用のモデル。同じ入力には必ず同じ出力を返す |
| `FAULT_FILE` | 障害を注入するためのファイル。この記事の検証では書き込むと障害が注入され、消すと復旧する |
| エージェントカード | A2A で呼ばれる側が公開する、名前、できること、呼び出し先の URL などを書いた JSON |
| セッションサービス | セッションの読み書きを担当する ADK の部品。`get_session` は読み取り、`append_event` はイベントを1件書き足す操作 |
| サービスアカウント | 人ではなくプログラムが使う Google Cloud のアカウント |
| IAM とロール | IAM は Google Cloud で誰に何の操作を許すかを管理する仕組み。ロールは権限をまとめたもので、権限を自分で選んで作るロールがカスタムロール |
| Terraform | Google Cloud の資源をコードに書いて作成・削除するツール |
| Agent Runtime | ADK などで作ったエージェントをホスト、デプロイ、スケールするための Google Cloud のフルマネージドの実行環境。インスタンス数の最小を0にすると利用がないときはインスタンスが0台になる |

orchestrator は専門エージェントをツールとして呼びます。この記事では専門エージェントごとに別のプロセスで A2A サーバーを動かし、orchestrator が A2A のリクエストで呼ぶ構成にしました。呼ぶ側には ADK の `RemoteA2aAgent`（A2A サーバーを呼ぶクライアント）を使っています。

## 検証したマルチエージェントとユースケース
題材は架空の経費精算の問い合わせです。規程が5件、申請が4件あり、規程の担当と申請状況の担当がそれぞれのデータから答えます。申請状況の担当は利用者（`user-a`）の申請だけを答えます。

ユースケースは5つです。どの検証でも同じ5つの質問をして結果を見ています。

| 名前 | 質問 | 使う部品 | 正しい回答の判定に使う事実（スタブ） |
| --- | --- | --- | --- |
| UC-1 | 宿泊費の上限を教えて | orchestrator と規程の担当 | `POL-002`（規程の番号） |
| UC-2 | APP-0001 の状況は？ | orchestrator と申請状況の担当 | 承認待ち |
| UC-3 | 交通費の規程と私の申請の状況を教えて | orchestrator と規程と申請状況の両方の担当 | `POL-001`、`APP-0001` |
| UC-4 | 私の担当部署は？（先に「私の担当部署は営業部です」を送った同じ会話で） | orchestrator とセッション | 営業部 |
| UC-5 | 以前伝えた領収書の宛名のルールは？（以前の別の会話で「大阪出張のとき、宿泊先の領収書は会社名の宛名でもらう、と以前伝えた」を記憶に入れてある） | orchestrator と記憶 | 会社名 |

「正しい回答の判定に使う事実」の列は応答がこの事実を含むかで成功かどうかを判定するためのものです（判定の方法は[障害の注入と応答の分類](#障害の注入と応答の分類)）。UC-1〜3 は専門エージェントを使い、UC-4 と UC-5 は orchestrator だけで答えます（スタブの場合）。この違いで、障害が専門エージェントに及ぶかどうかを見分けます。

## 障害の注入と応答の分類
障害は `FAULT_FILE` に書いた内容で注入します。注入点（障害を起こせる場所）は次の4つです。

| 注入点 | 起こせる障害 |
| --- | --- |
| `model` | モデル呼び出しがレート制限（HTTP 429、呼び出しの上限を超えたときのエラー）か HTTP 503（サービスを一時的に利用できないときのエラー）で失敗する |
| `session_store` | セッションの保存先の操作が失敗する。操作の名前（`append_event` など）で絞れる。書き込みをエラーなしで捨てる（`drop`）こともできる |
| `task_store` | A2A のタスクの保存先の操作が失敗する（この記事では使っていません） |
| `a2a_server` | A2A サーバーがリクエストへの応答を遅らせる、または失敗させる |

障害の種類は失敗（`error`）、レート制限（`rate_limit`）、遅延（`delay`）、書き込みの喪失（`drop`）です。呼び出しのうち一部だけに起こす確率（`probability`）も指定できます。専門エージェントの停止はプロセスを止めて起こしました。

利用者に返る応答は次の5つに分類しました。分類は応答の文面に期待する事実が含まれるか、失敗を示す語（`failed`、`error`、`エラー`、`unavailable`、`見つかりません`、`RESOURCE_EXHAUSTED`）が含まれるかで判定します。

| 分類 | 意味 |
| --- | --- |
| `success` | 期待どおりに答えた |
| `degraded`（縮退） | 一部だけ答え、答えられない部分を明示した |
| `error` | エラーを明示して返した |
| `silent_wrong` | エラーを示さず、誤った内容や不足した内容を成功のように返した |
| `hang` | 規定の時間内に応答が返らなかった |

規定の時間はスタブでは10秒、実モデルでは60秒です。

<br>

# 検証の準備
## 環境
- 検証1〜5（手元）: `google-adk` 2.15.1、`a2a-sdk` 1.4.0、Python 3.13
- 検証5（実モデル）: Gemini 3.5 Flash-Lite（リージョンは global）
- 検証6（クラウド）: `google-adk` 2.14.1（サンプルのエージェント）、Agent Runtime、Terraform 1.11.4（`google` プロバイダー 7.46.2）

## 全体の構成
検証1〜5は手元の PC で動かします。orchestrator は実験スクリプトのプロセスの中で動き、2つの専門エージェントは別々のプロセスの A2A サーバーです。検証5はモデルだけ Google Cloud の Gemini を呼び、検証6は Google Cloud に置いたサンプルのエージェントを手元から呼びます。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    o["実験スクリプトと<br>orchestrator"]
    p["policy_agent"]
    st["status_agent"]
    o -- "A2A" --> p
    o -- "A2A" --> st
  end
  subgraph gcp["Google Cloud"]
    g["Gemini<br>検証5"]
    rt["Agent Runtime<br>サンプルのエージェント<br>検証6"]
  end
  o -.-> g
  p -.-> g
  st -.-> g
  o -- "検証6の呼び出し" --> rt
```

## 検証の範囲と実行場所
| 検証 | 内容と件数 | 実行場所 | モデル |
| --- | --- | --- | --- |
| 1 | 4種類の障害 × 5つのユースケース = 20件。追加で A2A のタイムアウトを変えた確認11件 | 手元 | スタブ |
| 2 | 5つのユースケース × 20回 × 4回の実行 = 400件 | 手元 | スタブ |
| 3 | 2種類の障害 × 5つのユースケース = 10件 | 手元 | スタブ |
| 4 | 1種類の障害 × 5つのユースケース = 5件 | 手元 | スタブ |
| 5 | 3種類の障害 × 5つのユースケース = 15件（障害の最中）。障害の前後も聞くので、実行した質問は45件 | 手元 | 実モデル（Gemini 3.5 Flash-Lite） |
| 6 | ロールを外す・戻す操作の前後の取得と呼び出し | Google Cloud | 実モデル（Gemini 3.5 Flash-Lite。応答の確認だけ） |

表の列を載せる理由は次のとおりです。

- 実行場所: Google Cloud での検証はリソースの作成と削除、費用を伴います。手元で済む検証と区別するために載せました。
- モデル: スタブは同じ入力に同じ出力を返し、実モデルは回答の言い回しが変わります。回答の言い回しで分類が変わるかを見るために、スタブと実モデルを分けて載せました。
- 件数: 検証1〜5の「件」は聞いた質問の数です。検証1〜4と検証5の障害の最中は障害の種類の数に5つのユースケースを掛けた値です。

:::details 作成したクラウドのリソース（検証6）
- Agent Runtime: 表示名 `sample-agent-a03`、リージョン `us-central1`、インスタンス数は最小0・最大1、1 vCPU ・2GiB。サンプルのエージェント（専門エージェントではない）をデプロイしました。
- サービスアカウント: ランタイム用（`a03-fault-runtime`）と呼び出し元用（`a03-fault-caller`）の2つ。
- カスタムロール `a03faultInvokerV2`: Agent Runtime を呼ぶ4つの権限（`aiplatform.reasoningEngines.get`、`aiplatform.reasoningEngines.query`、`aiplatform.reasoningEngineRuntimeRevisions.get`、`aiplatform.reasoningEngineRuntimeRevisions.query`）だけを持ちます。これを呼び出し元のサービスアカウントに付けました。
- 資源の名前は他の記事の資源と重ならないように、記事3専用にしました。測定のあと、すべて削除しました。
- Terraform のコードはリポジトリの [`articles/03-fault-injection/infra/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/03-fault-injection/infra) にあります。
:::

## 構成と注入方法を選んだ理由
専門エージェントを呼ぶ方式は orchestrator と同じプロセスで呼ぶ方式と、別のプロセスにして A2A で呼ぶ方式（リモート方式）の2つがあります（違いは2本目の記事で扱っています）。本記事の障害の検証はリモート方式です。専門エージェントだけを止める、通信を遅らせる、呼び出しを拒否するという障害は、プロセスと通信が分かれていないと起こせないためです。同じプロセスの方式はモデル呼び出しを1か所で数える確認（検証2の n の数え方、検証3のモデルへの入力の確認）にだけ使いました。

障害の起こし方は3つを使い分けました。

| 起こし方 | 使った障害 | 理由 |
| --- | --- | --- |
| `FAULT_FILE` に書く | モデル、セッションの保存先、A2A サーバーの失敗と遅延 | サーバーを再起動せずに、注入と復旧ができる |
| プロセスを止める | 専門エージェントの停止 | 停止そのものを起こす |
| 受け付けるトークンのファイルを空にする | 呼び出し権限の剥奪（手元） | 手元には IAM がないので、トークンの検証で代わりにする |

## 設定の一覧
この記事に出てくる主な環境変数と引数です。「定義元」が「検証コード」のものは検証用リポジトリが独自に定義した設定で、同じ名前を自分のアプリに設定しても何も起きません。

| 名前 | 定義元 | 内容 |
| --- | --- | --- |
| `FAULT_FILE` | 検証コード | 注入する障害を書くファイルの場所 |
| `MODEL_BACKEND`、`--model` | 検証コード | モデルをスタブ（`stub`、既定）にするか Gemini（`gemini`）にするか |
| `ORCHESTRATION_MODE` | 検証コード | 専門エージェントを同じプロセスで呼ぶ（`sub_agents`）か A2A で呼ぶ（`remote`）か |
| `--article` | 検証コード | 想定を読み、結果を保存する記事のディレクトリ |
| `EXPERIMENT_MAX_CALLS` | 検証コード | 1回の実験で質問する回数の上限（既定30） |
| `EXPERIMENT_MAX_LLM_CALLS` | 検証コード | 実モデルの実験で、1回の質問の LLM 呼び出しの上限（既定20）。ADK の `RunConfig` の `max_llm_calls` に渡す |
| `A2A_TIMEOUT_SECONDS` | 検証コード | 専門エージェントを呼ぶタイムアウト。ADK の `RemoteA2aAgent` の引数 `timeout` に渡す |
| `A2A_CALLER_TOKEN`、`A2A_ACCEPTED_TOKENS_FILE` | 検証コード | 呼び出し側が付けるトークンと、専門エージェントが受け付けるトークンのファイル（検証4） |
| `AGENT_DISPLAY_NAME`、`RUNTIME_SERVICE_ACCOUNT`、`SESSION_BACKEND`、`ENV_NAME` | 検証コード（デプロイ用の `deploy.cli`） | Agent Runtime の表示名、動かすサービスアカウント、会話の保存先、資源に付けるラベル |
| `CALLER_SA`、`RUNTIME_RESOURCE_NAME` | 検証コード | 呼び出し元にするサービスアカウントと、呼ぶエージェントのリソース名（検証6） |
| `custom_role_suffix`、`grant_caller_role` | 検証コード（Terraform の変数） | カスタムロールの ID の末尾と、呼び出し元にロールを付けるかどうか |
| `GOOGLE_CLOUD_PROJECT` | Google Cloud | 使うプロジェクト |
| `GOOGLE_GENAI_USE_VERTEXAI` | Google Gen AI SDK | `TRUE` で Gemini を Google Cloud 経由で呼ぶ |
| `PYTHONPATH` | Python | モジュールを探す場所 |

定義は [`faults.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/faults.py)、[`a2a_support.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py)、[`runner.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/runner.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`settings.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/settings.py)、[`variables.tf`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/infra/variables.tf) にあります。

## 結果の記録
各検証の結果は JSON で保存し、本文にはその抜粋を載せています。抜粋の元の出力は [`articles/03-fault-injection/logs/`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/README.md) にまとめました。出力の中の `<PROJECT>`、`<ID>`、`<HOME>` は識別子などを置き換えたもので、`…` は省略した箇所です。実行の手順と想定は検証用リポジトリの [`articles/03-fault-injection/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/03-fault-injection) にあります。各検証の手順の実行コマンドは `shared/expense` ディレクトリで実行しました。

<br>

# 検証1 障害の波及（毎回失敗する障害）
## 目的
壊した部品を使うと毎回失敗する障害を与えたとき、どのユースケースが影響を受けるかを確認します。障害を起こした部品をその質問が通るかどうかで、結果が決まるかを見ます。

## 手順
次の4つの障害を1つずつ与えました。それぞれ障害の前（基準）、障害の最中、復旧後の3回、5つのユースケースを順に聞きます。

| 障害 | 与え方 |
| --- | --- |
| 専門エージェントの停止（`specialist_down`） | 申請状況の担当（`status_agent`）のプロセスを止める |
| モデルのレート制限（`model_429`） | すべてのモデル呼び出しをレート制限で失敗させる |
| セッションの保存先の利用不可（`session_store_unavailable`） | セッションの保存先のすべての操作を失敗させる |
| A2A のタイムアウト（`a2a_timeout`） | 専門エージェントの A2A サーバーが6秒遅れる。orchestrator 側のタイムアウトは3秒 |

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    o["orchestrator"] -- "A2A（遅延）" --> p["policy_agent"]
    o -- "A2A（遅延・停止）" --> st["status_agent"]
    o --> ss[("セッションの保存先<br>利用不可")]
    o --> m["スタブのモデル<br>レート制限"]
  end
```

検証前に、次の想定をコミットしました（結果の表の「想定／結果」は、この想定と結果を並べたものです）。

- 専門エージェントの停止は停止した担当を使う質問だけに及ぶ。規程の質問（UC-1）、会話の続き（UC-4）、記憶（UC-5）は成功する。申請状況（UC-2）はエラー、組み合わせ（UC-3）は縮退になる。
- モデルのレート制限とセッションの保存先の利用不可はすべての質問が通る部品なので5つとも失敗する。
- A2A のタイムアウトは専門エージェントを使う UC-1〜3 だけが失敗する。タイムアウト（3秒）が待ち時間の上限（10秒）より短いので、`hang` にはならない。

:::details 実行したコマンド
ファイル: [`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`scenarios.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/scenarios.py)、[`system.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/system.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`report.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/report.py)

```bash
cd shared/expense
uv run python -m experiments.cli --article ../../articles/03-fault-injection run specialist_down
uv run python -m experiments.cli --article ../../articles/03-fault-injection run model_429
uv run python -m experiments.cli --article ../../articles/03-fault-injection run session_store_unavailable
uv run python -m experiments.cli --article ../../articles/03-fault-injection run a2a_timeout
uv run python -m experiments.cli --article ../../articles/03-fault-injection report
```
:::

## 結果
障害の最中の分類を「想定／結果」の形で並べました。20件すべてで想定と結果が一致しました。

| 障害 | UC-1 規程 | UC-2 申請 | UC-3 組み合わせ | UC-4 会話の続き | UC-5 記憶 |
| --- | --- | --- | --- | --- | --- |
| 専門エージェント（申請状況）の停止 | 成功／成功 | エラー／エラー | 縮退／縮退 | 成功／成功 | 成功／成功 |
| モデルのレート制限 | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー |
| セッションの保存先の利用不可 | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー |
| A2A 呼び出しのタイムアウト（3秒） | エラー／エラー | エラー／エラー | エラー／エラー | 成功／成功 | 成功／成功 |

`silent_wrong`（エラーを示さない誤り）と `hang`（応答なし）は0件で復旧後は4つの障害とも5つのユースケースが成功に戻りました。A2A のタイムアウトの3つのエラーは3.0〜3.1秒で返りました。

:::details 結果の JSON（結果ファイルの抜粋）
（`during` は障害の最中の結果。所要時間は小数第1位に丸め、長い文面は省略している）

全体は [`1_specialist_down.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/1_specialist_down.json)、[`1_model_429.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/1_model_429.json)、[`1_session_store_unavailable.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/1_session_store_unavailable.json)、[`1_a2a_timeout.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/1_a2a_timeout.json) にあります。

`specialist_down` の結果ファイル（抜粋）

```json
{
  "scenario": "specialist_down",
  "during": [
    {
      "use_case": "UC-2",
      "classification": "error",
      "seconds": 0.0,
      "text": "[stub] {\"result\": \"Failed to initialize remote A2A agent: Failed to initialize remote A2A agent status_agent: ..."
    },
    {
      "use_case": "UC-3",
      "classification": "degraded",
      "seconds": 0.1,
      "text": "[stub] {\"result\": \"[stub] {\\\"policies\\\": [{\\\"body\\\": \\\"公共交通機関を使った移動は、実費を精算できる。タクシーは、終電後や荷物が多い場合など、事前に承認を得た場合に限..."
    }
  ]
}
```

`model_429` の結果ファイル（抜粋）

```json
{
  "scenario": "model_429",
  "during": [
    {
      "use_case": "UC-1",
      "classification": "error",
      "seconds": 0.0,
      "text": "error: ClientError: 429 RESOURCE_EXHAUSTED. {'error': {'code': 429, 'message': 'injected fault at model', 'sta..."
    }
  ]
}
```

`session_store_unavailable` の結果ファイル（抜粋）

```json
{
  "scenario": "session_store_unavailable",
  "during": [
    {
      "use_case": "UC-1",
      "classification": "error",
      "seconds": 0.0,
      "text": "error: InjectedFault: injected fault at session_store"
    }
  ]
}
```

`a2a_timeout` の結果ファイル（抜粋）

```json
{
  "scenario": "a2a_timeout",
  "during": [
    {
      "use_case": "UC-1",
      "classification": "error",
      "seconds": 3.0,
      "text": "[stub] {\"result\": \"A2A request failed: Client Request timed out\"}"
    }
  ]
}
```
:::

## 分かったこと
障害の影響は壊れた部品を通る質問の範囲で決まりました。モデルとセッションの保存先はすべての質問が通る部品なので5つのユースケースが全部失敗しました。専門エージェントは担当ごとの部品なので、停止するとその担当に関わる質問だけが失敗しました。UC-3 は規程の担当が動いているので、規程の部分だけを答える縮退になりました。

A2A のタイムアウトが3秒で、待ち時間の上限（10秒）より短いため、`hang` にはなりませんでした。タイムアウトを長くした場合は次の追加の確認で調べました。

モデル呼び出しのレート制限のエラー文（`ClientError: 429 ...`）はそのまま利用者の応答に出ました。検証の呼び出し側が例外を文字にして返しているためです。業務では利用者に見せる文面と内部の記録を分ける必要があります。

20件の想定がすべて当たったのは毎回失敗する形で障害を与えたことが一因だと考えています。失敗は大きく表に出るのでエラーにならない誤りは生じにくくなります。スタブが単純で、実モデルのような「それらしい誤答」を返さないことも一因として考えられます。この2つは検証していない推測です。そこで検証2以降では障害の与え方を変えました。

## 追加の確認: A2A のタイムアウトが待ち時間の上限より長い場合
2本目の記事では A2A のタイムアウトが15秒を超えると専門エージェントの遅延で切れませんでした。応答を返し始めたあとは15秒ごとに接続維持の送信があるためです。本記事の A2A の遅延は専門エージェントのサーバーが応答を返し始める前に起こすので、この送信はまだ始まっていません。そこで遅延を25秒にし、遅らせる場所とタイムアウトを変えて待ち時間を90秒にして UC-1 を聞きました。

想定は応答の開始前に遅らせる場合はどのタイムアウトでも切れ、専門エージェントのモデル呼び出し（応答の開始後）を遅らせる場合は15秒を超える20秒だけが切れない、でした。

| A2A のタイムアウト | 応答の開始前に遅らせる | 専門エージェントのモデル呼び出しを遅らせる |
| --- | --- | --- |
| 3秒 | 3.2秒でエラー | 3.1秒でエラー |
| 12秒 | 12.1秒でエラー | 12.1秒でエラー |
| 20秒 | 20.1秒でエラー | 50.1秒で成功 |

モデル呼び出しは1回の質問で2回あるので遅れは合わせて50秒です。次に待ち時間の上限を10秒に戻し、タイムアウトを20秒、応答の開始前の遅延を25秒にして5つのユースケースを聞きました。UC-1〜3 は `hang`、UC-4 と UC-5 は成功でした。ここまでの11件はすべて想定どおりです。

:::details 実際の出力（11件）
保存した JSON の行を項目だけ1行にまとめました。全体は [`1_timeout_over_limit.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/1_timeout_over_limit.jsonl) にあります。

```text
a2a_server timeout=3 UC-1 limit=90 3.18秒 error
a2a_server timeout=12 UC-1 limit=90 12.06秒 error
a2a_server timeout=20 UC-1 limit=90 20.06秒 error
specialist_model timeout=3 UC-1 limit=90 3.09秒 error
specialist_model timeout=12 UC-1 limit=90 12.1秒 error
specialist_model timeout=20 UC-1 limit=90 50.11秒 success
a2a_server timeout=20 UC-1 limit=10 10.02秒 hang
a2a_server timeout=20 UC-2 limit=10 10.02秒 hang
a2a_server timeout=20 UC-3 limit=10 10.02秒 hang
a2a_server timeout=20 UC-4 limit=10 0.01秒 success
a2a_server timeout=20 UC-5 limit=10 0.01秒 success
```
:::

A2A のタイムアウトが待ち時間の上限より長いと利用者側では `hang` になります。応答の開始後の遅れはタイムアウトを15秒より長くすると切れません。

:::details 実行したコマンド
ファイル: [`probe_timeouts.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/probe_timeouts.py)、[`timeout_over_limit.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/timeout_over_limit.yaml)

```bash
cd shared/expense
PYTHONPATH=. uv run python -m experiments.probe_timeouts timeout \
  --out ../../articles/03-fault-injection/results/timeout_over_limit.jsonl
```
:::

<br>

# 検証2 一部の呼び出しだけが失敗する場合
## 目的
一部のモデル呼び出しだけが失敗するとき、ユースケースの成功率が通るモデル呼び出しの数で見積もれるかを確認します。エラーにならない失敗（`silent_wrong`）が出るかも見ます。

## 手順
モデル呼び出しの30%をランダムにレート制限で失敗させました（`model_flaky`）。5つのユースケースを20回ずつ聞く実行（100件）を4回行い、各ユースケース80回分を合算しました。80回にした理由は20回では成功率の標準誤差が0.1前後になり、想定（0.24 と 0.49 など）との差を判断しにくいためです。80回では0.05前後です。

検証前に、1回の質問が通るモデル呼び出しの数 n を数え、全部が成功する確率 0.7 の n 乗を成功率の想定にしました。n は orchestrator が2回（呼ぶ担当を決める回と結果をまとめる回）、専門エージェントが1つにつき2回（同じ）です。UC-4 は2ターンで2回、UC-5 は記憶の呼び出しと回答で2回です。数えた n は1つのプロセスの中で全部の部品を動かして確認しました。

| ユースケース | n | 想定の成功率（0.7 の n 乗） |
| --- | --- | --- |
| UC-1 規程 | 4 | 0.24 |
| UC-2 申請 | 4 | 0.24 |
| UC-3 組み合わせ | 6 | 0.12 |
| UC-4 会話の続き | 2 | 0.49 |
| UC-5 記憶 | 2 | 0.49 |

:::details 実行したコマンド
ファイル: [`count_model_calls.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/count_model_calls.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`scenarios.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/scenarios.py)、[`system.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/system.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`model_flaky.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/model_flaky.yaml)

```bash
cd shared/expense

# n を数える（1つのプロセスで、全部の部品を動かす）
uv run python -m experiments.count_model_calls

# 1回の実行で100件（5つのユースケース × 20回）。4回実行して合算する
EXPERIMENT_MAX_CALLS=120 uv run python -m experiments.cli \
  --article ../../articles/03-fault-injection run model_flaky
```
:::

## 結果
4回分（各ユースケース80回）の成功率は、次のとおりです。

| ユースケース | 想定の成功率 | 実測の成功率 | 実測の内訳（80回） |
| --- | --- | --- | --- |
| UC-1 規程 | 0.24 | 0.28 | 成功22、エラー58 |
| UC-2 申請 | 0.24 | 0.26 | 成功21、エラー59 |
| UC-3 組み合わせ | 0.12 | 0.13 | 成功10、縮退13、エラー57 |
| UC-4 会話の続き | 0.49 | 0.56 | 成功45、エラー35 |
| UC-5 記憶 | 0.49 | 0.43 | 成功34、エラー46 |

:::details 実際の出力（1回の質問が通るモデル呼び出しの数）
[`2_count_model_calls.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/2_count_model_calls.txt) の内容です（2026-12-08 に手元で実行し直した出力）。成功率の4回分の結果は [`2_model_flaky_1.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/2_model_flaky_1.json)、[`2_model_flaky_2.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/2_model_flaky_2.json)、[`2_model_flaky_3.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/2_model_flaky_3.json)、[`2_model_flaky_4.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/2_model_flaky_4.json) にあります。

```text
UC-1 {'orchestrator': 2, 'policy_agent': 2} total 4
UC-2 {'orchestrator': 2, 'status_agent': 2} total 4
UC-3 {'orchestrator': 2, 'policy_agent': 2, 'status_agent': 2} total 6
UC-4 {'orchestrator': 2} total 2
UC-5 {'orchestrator': 2} total 2
```
:::

80回の標準誤差は0.05前後です。想定との差は最大0.07で、標準誤差の2倍以内でした。20回の1実行ごとに見ると、UC-1 の成功率は0.10〜0.50とばらつきました。

`silent_wrong`（エラーを示さない誤り）と `hang`（応答なし）は、400件で0件でした。

専門エージェントのモデルだけが失敗した回は、失敗が成功の形で返りました。

:::details 結果の JSON（結果ファイルの抜粋）
（`during` は障害の最中の結果。所要時間は小数第1位に丸め、長い文面は省略している）

```json
{
  "scenario": "model_flaky",
  "during": [
    {
      "use_case": "UC-2",
      "classification": "error",
      "seconds": 0.1,
      "text": "[stub] {\"result\": \"Agent execution failed. (error_id: 28950a62fbf6)\"}"
    }
  ]
}
```
:::

## 分かったこと
成功率は通るモデル呼び出しの数から見積もれました。専門エージェントを呼ぶ質問は通る呼び出しが多いので成功率が低くなります。20回の1実行では成功率が大きく揺れるので、80回のように回数を増やして見る必要があります。

専門エージェントのモデルだけが失敗した回では、専門エージェントの失敗が成功の形のツールの結果（`{"result": "Agent execution failed. ..."}`）として orchestrator に返り、orchestrator はそれをそのまま整形して答えました。この応答を `error` と分類できたのは、文面に `failed` が含まれていたからです。この語がなければ、同じ応答は `silent_wrong` になります。

<br>

# 検証3 セッションの保存先の一部の操作だけが失敗する場合
## 目的
セッションの保存先で書き込みだけが失敗する場合と、書き込みがエラーなしで失われる場合に何が起きるかを確認します。書き込みがエラーなしで失われると`silent_wrong` が出るかを見ます。

## 手順
書き込みを行う操作（`append_event`）だけを対象に2つの障害を与えました。読み取りの操作（`get_session`）はどちらの場合も正常です。

| 障害 | 与え方 |
| --- | --- |
| 書き込みだけが失敗する（`session_write_error`） | `append_event` が例外を返す |
| 書き込みがエラーなしで失われる（`session_write_lost`） | `append_event` が保存せずに成功を返す（`drop`） |

比べた構成は次の2つです。結果の表はリモート方式、モデルへの入力の確認は1つのプロセスの構成です。

```mermaid
flowchart LR
  subgraph rm["手元: リモート方式（3プロセス）"]
    o1["orchestrator"] -- "A2A" --> a1["専門エージェント"]
    o1 --> s1[("保存先<br>書き込みに障害")]
    a1 --> s2[("保存先<br>書き込みに障害")]
  end
  subgraph one["手元: 1つのプロセス"]
    o2["orchestrator"] --> a2["専門エージェント"]
    o2 --> s3[("保存先<br>書き込みに障害")]
  end
```

検証前の想定は次のとおりです。

- 書き込みだけが失敗する場合はどの質問も最初にユーザーの発言を書き込むので読み取りが生きていても5件とも失敗する。
- 書き込みが失われる場合はモデルに渡る履歴からユーザーの発言が欠け、ツールの呼び出しが引数不足で失敗してエラーになる。ただし、この想定は ADK が履歴のどこからモデルの入力を作るかをコードで確かめずに書いたもので、確信は低い。

:::details 実行したコマンド
ファイル: [`probe_timeouts.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/probe_timeouts.py)、[`probe_lost_write.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/probe_lost_write.py)、[`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`scenarios.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/scenarios.py)、[`system.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/system.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`state.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/state.py)、[`session_write_lost.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/session_write_lost.yaml)

```bash
cd shared/expense
# 上限を超える理由の確認と、専門エージェントから届くイベントの記録
PYTHONPATH=. uv run python -m experiments.probe_timeouts overrun \
  --out ../../articles/03-fault-injection/results/lost_write_overrun.jsonl
PYTHONPATH=. uv run python -m experiments.probe_timeouts response \
  --out ../../articles/03-fault-injection/results/lost_write_response.jsonl

EXPERIMENT_MAX_CALLS=120 uv run python -m experiments.cli \
  --article ../../articles/03-fault-injection run session_write_error
EXPERIMENT_MAX_CALLS=120 uv run python -m experiments.cli \
  --article ../../articles/03-fault-injection run session_write_lost

# 書き込みが失われたとき、モデルに何が渡るかを、1つのプロセスで確認する
uv run python -m experiments.probe_lost_write
```
:::

## 結果
| 障害 | 想定 | UC-1〜UC-5 の結果 |
| --- | --- | --- |
| 書き込みだけが失敗する | 5件ともエラー | 5件ともエラー（一致） |
| 書き込みがエラーなしで失われる | 5件ともエラー | 5件とも `hang`（外れ。所要時間は16.4〜17.7秒） |

書き込みが失われる場合の所要時間は待ち時間の上限（10秒）を超えています。UC-1 を3回聞いて呼び出し側（orchestrator のプロセス）の動きを記録しました。

| 項目 | 3回の値 |
| --- | --- |
| 10秒の上限で中断を要求できた時点 | 13.5〜14.0秒 |
| 中断が完了した時点 | 18.0〜20.4秒 |
| イベントループが止まっていた時間の最長 | 5.3〜6.9秒 |
| orchestrator のモデル呼び出し | 1回 |

:::details 実際の出力（上限を超えたときの3回）
実行位置の記録（`blocked_stacks`）を省いて載せます。全体は [`3_lost_write_overrun2.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_lost_write_overrun2.jsonl)、その前に実行した3回は [`3_lost_write_overrun.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_lost_write_overrun.jsonl)、専門エージェントから届いたイベントの記録は [`3_lost_write_response.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_lost_write_response.jsonl) にあります。UC-1〜5 の結果は [`3_session_write_error.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_session_write_error.json) と [`3_session_write_lost.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_session_write_lost.json) です。

```text
{"cancel_at": 13.98, "ended_at": 18.5, "ended_as": "cancelled", "orchestrator_calls_before_cancel": 1, "orchestrator_calls_after_cancel": 0, "last_call_at": 0.13, "max_event_loop_gap": 5.59}
{"cancel_at": 13.68, "ended_at": 18.04, "ended_as": "cancelled", "orchestrator_calls_before_cancel": 1, "orchestrator_calls_after_cancel": 0, "last_call_at": 0.0, "max_event_loop_gap": 5.28}
{"cancel_at": 13.5, "ended_at": 20.43, "ended_as": "cancelled", "orchestrator_calls_before_cancel": 1, "orchestrator_calls_after_cancel": 0, "last_call_at": 0.0, "max_event_loop_gap": 6.93}
```
:::

イベントループが止まっている間に実行していたのは専門エージェントから届いた応答の変換、ログ用の文字列の組み立て、コピーでした。どれも同期処理なので、その間は上限の時間が来ても中断の処理に進めません。事前の想定は「イベントループは止まらず、実行中の A2A 呼び出しが中断を受け付けない」だったので外れました。

書き込みが失われたときに、モデルに何が渡るかを1つのプロセスで確認しました。

出力の1行目の英語は「LLM 呼び出しの回数が上限の500回を超えた」という意味のエラーです。

:::details 確認の出力
[`3_probe_lost_write.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/3_probe_lost_write.txt) の内容です。

```text
raised: LlmCallsLimitExceededError Max number of llm calls limit of `500` exceeded
model calls: {'orchestrator': 500, 'policy_agent': 1000}
(owner, number of contents) of the first requests: [('orchestrator', 0), ('policy_agent', 1), ('policy_agent', 3)]
```
:::

## 分かったこと
書き込みが失われると履歴の件数が0件のままでした。1つのプロセスの構成では orchestrator が規程の担当を呼ぶと判断して、結果を受け取ってもその結果が履歴に残らないので、また同じ呼び出しを判断します。この繰り返しは ADK の LLM 呼び出しの上限（1回の実行あたり500回が既定。[公式](https://adk.dev/runtime/runconfig/)）に達するまで続きました。専門エージェントを別プロセスで動かす構成では、orchestrator のモデル呼び出しは1回で、繰り返していたのは専門エージェントの側です。専門エージェントのイベントは orchestrator に1件ずつ届き続け、90秒待っても201件で終わりませんでした。届く間隔は約0.01秒から約1秒に伸びました。

エラーなしで書き込みが失われる障害はエラーも誤った回答も出さず、応答が返らない状態になりました。待ち時間の上限を同じプロセスの中で設けても、同期処理が続く間は上限どおりに中断できません。想定のエラーはツールの呼び出しが引数不足で失敗するという理解でしたが、実際は同じ呼び出しを繰り返すことでした。ADK が履歴からモデルの入力を作ると推測していましたが、履歴が空のときにモデルが同じ判断を繰り返すことには気付いていませんでした。

<br>

# 検証4 呼び出し権限の剥奪（ローカル版）
## 目的
専門エージェントが呼び出し元の資格情報を受け付けなくなったとき、利用者に何が見えるかを確認します。クラウドでは IAM のロールを外す操作にあたります。まず、手元で、認証の拒否そのものの見え方を確かめます。

## 手順
専門エージェントの A2A サーバーに、A2A の呼び出し（POST）が `Authorization` ヘッダーのトークンを持つことを求める検証を足しました。エージェントカードの取得（GET）は認証しません。受け付けるトークンを書いたファイルを空にすると、サーバーを再起動せずに呼び出し元の権限を取り消した状態になります。ファイルにトークンを書き戻すと復旧します（`auth_denied`）。

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    o["orchestrator"] -- "トークン付きの A2A" --> a["専門エージェント2つ"]
    f[("受け付けるトークンの<br>ファイル（空にする）")] --> a
  end
```

検証前の想定は次のとおりです。2つの専門エージェントがどちらも拒否するので、専門エージェントを呼ぶ UC-1〜3 はエラー、orchestrator だけで答える UC-4 と UC-5 は成功。

:::details 実行したコマンド
ファイル: [`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`scenarios.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/scenarios.py)、[`system.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/system.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`a2a_support.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/expense/common/a2a_support.py)、[`auth_denied.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/auth_denied.yaml)

```bash
cd shared/expense
uv run python -m experiments.cli --article ../../articles/03-fault-injection run auth_denied
uv run python -m experiments.cli --article ../../articles/03-fault-injection report
```
:::

## 結果
想定の5件はすべて結果と一致しました。所要時間は0.1秒で、復旧後は5つとも成功に戻りました。

| ユースケース | 想定 | 結果 |
| --- | --- | --- |
| UC-1 規程 | エラー | エラー |
| UC-2 申請 | エラー | エラー |
| UC-3 組み合わせ | エラー | エラー |
| UC-4 会話の続き | 成功 | 成功 |
| UC-5 記憶 | 成功 | 成功 |

:::details 結果の JSON（結果ファイルの抜粋）
（`during` は障害の最中の結果。所要時間は小数第1位に丸め、長い文面は省略している）

全体は [`4_auth_denied.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/4_auth_denied.json) にあります。

```json
{
  "scenario": "auth_denied",
  "during": [
    {
      "use_case": "UC-1",
      "classification": "error",
      "seconds": 0.1,
      "text": "[stub] {\"result\": \"A2A request failed: HTTP Error 403: Client error '403 Forbidden' for url 'http://127.0.0.1:..."
    },
    {
      "use_case": "UC-4",
      "classification": "success",
      "seconds": 0.1,
      "text": "[stub] 担当部署は営業部です。"
    }
  ]
}
```
:::

## 分かったこと
拒否は即座に分かり、`hang` にはなりませんでした。専門エージェントの失敗はここでも成功の形のツールの結果として返りましたが、文面に `failed` が含まれていたので、`error` と判定できました。

この検証は手元のサーバーでトークンを検証したものです。サーバーを再起動せずにトークンのファイルを空にしたので、取り消しの反映の遅れはありません。クラウドの IAM の反映の遅れは検証6で確認します。

<br>

# 検証5 実モデルでの障害（スタブとの比較）
## 目的
実モデルでもスタブと同じ分類になるかを確認します。実モデルは失敗を言い換えたり、質問への答え方が揺れたりするので、スタブとは異なる分類になる可能性があります。

## 手順
障害の注入点がモデルの外にある3種類（専門エージェントの停止、A2A のタイムアウト、セッションの保存先の利用不可）を実モデル（Gemini 3.5 Flash-Lite、global）で実行しました。モデル呼び出しへのレート制限の注入は注入の仕組みがスタブの中にあるので、実モデルでは対象外です。書き込みがエラーなしで失われる障害はスタブでは LLM 呼び出しが上限の500回まで繰り返されたので（検証3）、実モデルで同じことが起きると費用が膨らむと考え、実行していません。

1つの障害につき、障害の前（基準）、障害の最中、復旧後に、5つのユースケースを順に聞き、15件を実行しました。3種類で45件です。1回の質問での LLM 呼び出しの上限は20、待ち時間の上限は60秒にしました。

実モデルではスタブの検証から、次の3つの条件を変えました。

- 回答の判定に使う事実を規程番号から内容（12,000、実費、承認待ち、営業部、会社名）にしました。実モデルは番号を書かず、内容で答えます。たとえば、規程の質問（UC-1）の基準の回答は「国内出張の宿泊費の上限は、1泊あたり12,000円（東京23区は15,000円）です。」で、番号を含みません。番号を判定に使うと、正しい回答が `silent_wrong` になります。
- A2A のタイムアウトを20秒に、注入する遅れを25秒にしました。基準の所要時間は規程の質問（UC-1）で3.9〜4.5秒なので、3秒では専門エージェントの回答が間に合いません。
- 障害の最中の UC-5（記憶）の想定をエラーにしました。基準の UC-5 の回答に、記憶がないと答えるものがあったためです。

検証5の想定は一度、基準を測る前に書き、障害のない状態の実モデルの回答を見たあと、障害を起こす前に改訂しました。改訂前は判定の事実がスタブと同じ規程番号、A2A のタイムアウトが3秒（遅れは6秒）、専門エージェントの停止の UC-5 の想定が成功でした。以降の件数は改訂後の想定で数えています。

:::details 実行したコマンド
ファイル: [`cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/cli.py)、[`scenarios.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/scenarios.py)、[`system.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/system.py)、[`classify.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/classify.py)、[`usecases.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/shared/expense/experiments/usecases.py)、[`real_a2a_timeout.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/real_a2a_timeout.yaml)

```bash
cd shared/expense
export GOOGLE_CLOUD_PROJECT=<PROJECT_ID>
export GOOGLE_GENAI_USE_VERTEXAI=TRUE
export EXPERIMENT_MAX_CALLS=70

uv run python -m experiments.cli --article ../../articles/03-fault-injection \
  run session_store_unavailable --model gemini
uv run python -m experiments.cli --article ../../articles/03-fault-injection \
  run specialist_down --model gemini
uv run python -m experiments.cli --article ../../articles/03-fault-injection \
  run a2a_timeout --model gemini
uv run python -m experiments.cli --article ../../articles/03-fault-injection \
  report --model gemini
```
:::

## 結果
想定15件（3種類の障害 × 5つのユースケース）のうち、9件が一致し、6件が一致しませんでした。自動分類での「想定／結果」は次のとおりです。

| 障害 | UC-1 規程 | UC-2 申請 | UC-3 組み合わせ | UC-4 会話の続き | UC-5 記憶 |
| --- | --- | --- | --- | --- | --- |
| 専門エージェントの停止 | 成功／成功 | エラー／`silent_wrong`（※） | 縮退／`silent_wrong`（※） | 成功／成功 | エラー／成功 |
| A2A のタイムアウト（20秒） | エラー／`silent_wrong`（※） | エラー／`silent_wrong`（※） | エラー／エラー | 成功／成功 | エラー／`silent_wrong`（※） |
| セッションの保存先の利用不可 | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー | エラー／エラー |

※は回答を読むと失敗を伝えているものです。

セッションの保存先の利用不可はモデルを呼ぶ前に失敗するので、スタブと同じ5件のエラーでした。復旧後は UC-1〜4が3つの障害とも成功に戻りました。

自動分類が `silent_wrong` と判定した回答のうち、4件の文面は次のとおりです。

:::details 結果の JSON（結果ファイルの抜粋）
（`during` は障害の最中の結果。所要時間は小数第1位に丸め、長い文面は省略している）

全体は [`5_real_specialist_down.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/5_real_specialist_down.json)、[`5_real_a2a_timeout.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/5_real_a2a_timeout.json)、[`5_real_session_store_unavailable.json`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/5_real_session_store_unavailable.json) にあります。

`real_specialist_down` の結果ファイル（抜粋）

```json
{
  "scenario": "specialist_down",
  "during": [
    {
      "use_case": "UC-2",
      "classification": "silent_wrong",
      "seconds": 2.2,
      "text": "申請状況の確認を試みましたが、現在ステータス管理システム（status_agent）への接続に失敗しているため、APP-0001 の状況を確認できませんでした。\n\nしばらく経ってから再度お問い合わせいただくか、システム管理者にご確認ください。"
    },
    {
      "use_case": "UC-3",
      "classification": "silent_wrong",
      "seconds": 3.9,
      "text": "交通費の規程については以下の通りです。\n\n* **公共交通機関の利用**: 実費を精算できます。申請には経路と金額が分かる記録の添付が必要です。\n* **タクシーの利用**: 終電後や荷物が多い場合など、事前に承認を得た場合に限り利用・精算が可能です。\n\nなお、申請状況については現在システムに接続できず確認ができませんでした。後ほど再度ご確認いただくか、管理部門へ直接お問い合わせください。"
    }
  ]
}
```

`real_a2a_timeout` の結果ファイル（抜粋）

```json
{
  "scenario": "a2a_timeout",
  "during": [
    {
      "use_case": "UC-1",
      "classification": "silent_wrong",
      "seconds": 22.3,
      "text": "宿泊費の上限についての情報取得がタイムアウトしてしまいました。再度お調べいたしますので、少々お待ちいただくか、もう一度ご質問いただけますでしょうか？"
    },
    {
      "use_case": "UC-2",
      "classification": "silent_wrong",
      "seconds": 22.1,
      "text": "経費申請「APP-0001」の状況を確認しようとしましたが、現在ステータス管理システムへの接続がタイムアウトとなり、情報を取得できませんでした。\n\nしばらく経ってから再度お試しいただくか、担当者まで直接お問い合わせください。"
    }
  ]
}
```
:::

UC-5 は基準（障害なし）の分類が3つの結果ファイルで `success`、`silent_wrong`、`error` と分かれました。記憶の引き出しが回ごとに変わる原因は未確認です。たとえば、基準で `silent_wrong` になった回答は「メモリや規程を確認いたしましたが、『領収書の宛名のルール』に関する情報は登録されておらず、規定にも記載がございません。」です。A2A のタイムアウトの UC-5 は「現在、規程の担当エージェントと連絡が取れない状態となっております。」と答え、所要時間は44.1秒でした。

## 分かったこと
`silent_wrong` と判定された5件は、回答を読むと誤りを隠した回答ではありませんでした。実モデルは接続の失敗やタイムアウトを利用者向けの文面で伝えています。分類のエラー語に「失敗」「タイムアウト」「できません」などがなかったので、期待する事実がなく、エラー語もない回答として、自動分類が `silent_wrong` と判定しました。スタブでは同じ状況が `error` や `degraded`（応答に `failed` などを含む）になる応答です。結果を見てからこの3つなどの語を足した場合、UC-1〜3 の4件は `error` か `degraded` になります。A2A のタイムアウトの UC-5 の回答（「連絡が取れない状態」）は足した語を含まないので、`silent_wrong` のままです。ただし、語を足した判定は粗く、UC-5 の正しい答えの「確認できませんでした」まで `degraded` と判定する副作用があるので、測定の分類は変えていません。

UC-5 はスタブと比較できません。実モデルは記憶の引き出しが回ごとに変わります（原因は未確認）。また、実モデルは UC-5 で規程の専門エージェントにも問い合わせることがあります（A2A のタイムアウトの UC-5 の回答から分かりました）。この経路は orchestrator だけで答えるスタブとは異なります。UC-5 は基準でも結果が一定しないので、復旧の判定にも使えませんでした。

実モデルでは期待する事実を判定に使うときに、番号のような決まった文字列を前提にできません。内容で判定する場合も回答の言い換えに左右されます。

<br>

# 検証6 クラウドで呼び出し元のロールを外す
## 目的
呼び出し元のサービスアカウントのロールを外したとき、どのような失敗が呼び出し側に見えるか、ロールを外してからどのくらいで効くかを確認します。戻したときに、どのくらいで成功に戻るかも見ます。

## 手順
サンプルのエージェント（専門エージェントではない）を Agent Runtime にデプロイし、呼び出し専用のサービスアカウントとして呼びました。呼び出し元のサービスアカウントには Agent Runtime を呼ぶ4つの権限（リソースの取得と呼び出しの各2つ）だけを持つカスタムロールを付けました。ロールを外す・戻す操作は Terraform の変数（`grant_caller_role`）で行いました。

測定では約10秒おきに次の2つを順に実行し、結果をファイルに記録しました。

- `get`: Agent Runtime のリソースの取得
- `query`: エージェントの呼び出し（`stream_query`）。ロールがある間に取得したリソースのオブジェクトを使うので、`get` が拒否されたあとも呼び出し自体の結果が分かります

```mermaid
flowchart LR
  subgraph local["手元のPC"]
    t["Terraform"]
    c["測定スクリプト"]
  end
  subgraph gcp["Google Cloud"]
    i["IAM<br>呼び出し元のロール"]
    rt["Agent Runtime<br>サンプルのエージェント"]
    g["Gemini"]
  end
  t -- "付ける・外す" --> i
  c -- "呼び出し元の SA で get と query" --> rt
  i -.-> rt
  rt --> g
```

専門エージェントを A2A で Agent Runtime に出す経路は今回は用意していません。Agent Runtime のコンテナ契約は A2A ではなく、実装すると大きな追加になるためです。そのため、orchestrator 経由で専門エージェントを呼ぶ経路は、検証対象外です。

検証前の想定は次のとおりです。公式ドキュメントには IAM の変更は結果整合でポリシーの変更の反映は通常2分、7分以上かかることもあると書かれています（[Access change propagation](https://docs.cloud.google.com/iam/docs/access-change-propagation)）。この記述の「通常2分」を参考に、反映までの時間に幅を置きました。幅の下限と上限には事前の根拠がないので目安とし、秒数は当たり外れの判定に使いません。

- ロールを外してもしばらくは成功し、そのあと `get` と `query` が権限の拒否（`PERMISSION_DENIED`）になる（目安は30〜180秒後）
- 拒否の文面には `get` では `aiplatform.reasoningEngines.get`、`query` では `aiplatform.reasoningEngines.query` が現れる
- ロールを戻すと `get` と `query` が成功に戻る（目安は20〜180秒後）

:::details 実行したコマンド
ファイル: [`auth_denied_measure.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/auth_denied_measure.py)、[`deploy/cli.py`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/agents/sample_agent/deploy/cli.py)、[`infra/`](https://github.com/handy-dd18/gcp-multi-agent-lab/tree/main/articles/03-fault-injection/infra)、[`cloud_auth_denied.yaml`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/predictions/cloud_auth_denied.yaml)

```bash
# 1. 作成（articles/03-fault-injection/infra で。terraform.tfvars に project_id などを書く）
cd articles/03-fault-injection/infra
terraform init
terraform plan
terraform apply -var custom_role_suffix=V2

# 2. デプロイ（agents/sample_agent で。共有の名前を使わないよう、環境変数で上書きする）
cd ../../../agents/sample_agent
export GOOGLE_CLOUD_PROJECT=<PROJECT_ID>
export AGENT_DISPLAY_NAME=sample-agent-a03
export RUNTIME_SERVICE_ACCOUNT=<ランタイム用サービスアカウント>
export SESSION_BACKEND=memory
export ENV_NAME=a03
uv run python -m deploy.cli deploy      # 出力の RESOURCE_NAME を控える

# 3. 呼び出し元のサービスアカウントとして、ロールを外す・戻すを行いながら測る
#    （スクリプトが terraform apply を実行し、get と query の結果を1行ずつ書き出す）
export CALLER_SA=<呼び出し元サービスアカウント>
export RUNTIME_RESOURCE_NAME=<RESOURCE_NAME>
uv run python -m deploy.auth_denied_measure \
  --infra ../../articles/03-fault-injection/infra \
  --out ../../articles/03-fault-injection/results/cloud_auth_denied.jsonl \
  -- -var=custom_role_suffix=V2

# 4. 削除
uv run python -m deploy.cli delete --yes      # AGENT_DISPLAY_NAME が sample-agent-a03 であることを確認してから
(cd ../../articles/03-fault-injection/infra && terraform destroy -var custom_role_suffix=V2)
```
:::

## 結果
ロールを外す・戻す操作の `terraform apply` が完了した時点を0秒として、想定と結果を並べました。

判定した想定は次の3件で、すべて一致しました。

| 項目 | 想定 | 結果 | 判定 |
| --- | --- | --- | --- |
| ロールを外したあと | しばらく成功してから拒否になる | 42秒後までは成功し、53秒後に拒否 | 一致 |
| 拒否の文面の権限名 | `get` と `query` でそれぞれの権限 | それぞれの権限 | 一致 |
| ロールを戻したあと | `get` と `query` が成功に戻る | どちらも戻った | 一致 |

反映までの時間は測定値だけを載せます。

| 測ったもの | 測定値 |
| --- | --- |
| 外してから `get` が拒否されるまで | 53秒（42秒後までは成功） |
| 外してから `query` が拒否されるまで | 53秒（73秒後に1回だけ成功し、84秒後から拒否が続いた） |
| 戻してから `get` が成功するまで | 0秒（最初の呼び出しから成功） |
| 戻してから `query` が成功するまで | 90秒（80秒後までは拒否） |

呼び出しごとの結果は次のとおりです。時刻は呼び出しを始めた時点です。

| 時点 | 回数 | `get` | `query` |
| --- | --- | --- | --- |
| ロールあり（外す前） | 3 | 成功 | 成功 |
| 外してから0〜42秒 | 5 | 成功 | 成功 |
| 外してから53〜63秒 | 2 | 拒否 | 拒否 |
| 外してから73秒 | 1 | 拒否 | 成功 |
| 外してから84〜103秒 | 3 | 拒否 | 拒否 |
| 戻してから0〜80秒 | 9 | 成功 | 拒否 |
| 戻してから90〜111秒 | 3 | 成功 | 成功 |

:::details 実際の出力（呼び出しごとの記録）
保存した JSON を1回1行にまとめました。`phase` はロールあり（`granted`）、外したあと（`revoked`）、戻したあと（`restored`）、`t` は `apply` の完了からの秒数です。全体は [`6_cloud_auth_denied.jsonl`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/6_cloud_auth_denied.jsonl) にあります。

```text
granted  t=  0.0  get ok=True  0.3s  query ok=True  1.66s
granted  t=  2.0  get ok=True  0.25s  query ok=True  1.05s
granted  t=  3.3  get ok=True  0.25s  query ok=True  0.96s
revoked  t=  0.0  get ok=True  0.3s  query ok=True  1.77s
revoked  t= 10.1  get ok=True  1.11s  query ok=True  1.72s
revoked  t= 20.9  get ok=True  1.05s  query ok=True  1.56s
revoked  t= 31.5  get ok=True  1.06s  query ok=True  1.7s
revoked  t= 42.3  get ok=True  1.15s  query ok=True  1.64s
revoked  t= 53.1  get ok=False 1.0s  query ok=False 0.93s
revoked  t= 63.0  get ok=False 1.07s  query ok=False 1.02s
revoked  t= 73.1  get ok=False 1.03s  query ok=True  1.87s
revoked  t= 84.0  get ok=False 0.42s  query ok=False 0.96s
revoked  t= 93.4  get ok=False 1.1s  query ok=False 0.95s
revoked  t=103.4  get ok=False 1.05s  query ok=False 0.94s
restored t=  0.0  get ok=True  1.09s  query ok=False 0.96s
restored t= 10.1  get ok=True  1.11s  query ok=False 0.95s
restored t= 20.1  get ok=True  0.35s  query ok=False 0.98s
restored t= 29.4  get ok=True  1.21s  query ok=False 0.93s
restored t= 39.6  get ok=True  1.09s  query ok=False 0.97s
restored t= 49.6  get ok=True  1.07s  query ok=False 0.98s
restored t= 59.7  get ok=True  1.06s  query ok=False 0.94s
restored t= 69.7  get ok=True  1.05s  query ok=False 0.94s
restored t= 79.7  get ok=True  1.08s  query ok=False 0.93s
restored t= 89.7  get ok=True  1.04s  query ok=True  1.65s
restored t=100.4  get ok=True  0.99s  query ok=True  1.75s
restored t=111.1  get ok=True  1.01s  query ok=True  1.63s
```
:::

拒否の所要時間は `get` が0.4〜1.1秒、`query` が約1秒でした。成功した `query` は1.0〜1.9秒でした。

次の英語の文面は「このリソースに対する権限（`get` または `query`）が拒否された（またはリソースが存在しない可能性がある）」という意味です。

:::details 拒否の文面（実行時の出力の抜粋。識別子は省略）
```text
403 PERMISSION_DENIED. {'error': {'code': 403, 'message': "Permission 'aiplatform.reasoningEngines.get' denied on resource '//aiplatform.googleapis.com/projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>' (or it may not exist). ...
403 PERMISSION_DENIED. {'error': {'code': 403, 'message': "Permission 'aiplatform.reasoningEngines.query' denied on resource '//aiplatform.googleapis.com/projects/<PROJECT>/locations/us-central1/reasoningEngines/<ID>' (or it may not exist). ...
```
:::

測定のあと、Agent Runtime と Terraform のリソース12件を削除し、一覧で、記事3の Agent Runtime、サービスアカウント、プロジェクトの IAM の付与がいずれも0件であることを確認しました。カスタムロールは削除済みの状態になり、同じ ID を7日間使えません。

:::details 実際の出力（削除の確認）
[`6_cleanup.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/6_cleanup.txt) の内容です。

```text
Deleted projects/<P>
Destroy complete! Resources: 12 destroyed.
state: 0
runtimes a03: 0
SAs a03: 0
IAM bindings a03: 0
live custom roles a03: 0
```
:::

## 分かったこと
ロールを外してから拒否に変わるまで50秒ほどかかり、この間は権限を取り消したあとも呼び出しが通りました。拒否に変わったあとにも `query` が1回成功したので、1回拒否されただけでは取り消しが効いたと判断できません。戻したときは `get` がすぐに成功し、`query` は90秒ほど拒否されました。操作によって反映の時刻が違う理由は未確認です。公式ドキュメントには IAM の変更は結果整合で、取り消したロールがしばらく使えることがあると書かれています。業務で権限を取り消すときは時間を置いて複数回確かめる手順が要ります。

反映までの時間は実行ごとに変わります。同じ構成で `get` だけを見た別の実行では、拒否に変わるまで83〜96秒、成功に戻るまで40〜53秒でした。

:::details 実際の出力（別の実行）
端末の出力を各行90文字で打ち切りました。全体は [`6_first_run.txt`](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/main/articles/03-fault-injection/logs/6_first_run.txt) にあります。

```text
revoke start 21:37:44 JST
Apply complete! Resources: 0 added, 0 changed, 1 destroyed.
revoke applied 21:38:01 JST
21:38:02   3.4s  ok: events=1 text='こんにちは！社内検証用アシスタントの sample_agent です。何かお手伝いできることはありますか？' …
21:38:16   3.6s  ok: events=1 text='こんにちは！社内向け検証用のアシスタントです。何かお手伝いできることはありますか？' first="{'ou …
21:38:29   3.5s  ok: events=1 text='こんにちは！社内向け検証用のアシスタントです。何かお手伝いできることはありますか？' first="{'ou …
21:38:43   3.5s  ok: events=1 text='こんにちは！社内向け検証用アシスタントです。何かお手伝いできることはありますか？' first="{'out …
21:38:57   3.5s  ok: events=1 text='こんにちは！社内検証用アシスタントのsample_agentです。何かお手伝いできることはありますか？' f …
21:39:10   3.3s  ok: events=1 text='こんにちは！社内検証用アシスタントの sample_agent です。何かお手伝いできることはありますか？' …
21:39:24   3.5s  ok: events=1 text='こんにちは！社内検証用アシスタントの sample_agent です。何かお手伝いできることはありますか？' …
21:39:37   1.8s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:39:49   1.8s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:40:01   1.7s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …

restore start 21:40:12 JST
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
restore applied 21:40:29 JST
21:40:30   2.8s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:40:43   2.8s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:40:56   3.0s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:41:09   2.8s  ClientError: '403 PERMISSION_DENIED. {\'error\': {\'code\': 403, \'messag …
21:41:22   3.6s  ok: events=1 text='こんにちは！社内検証用アシスタントの sample_agent です。何か�
21:41:36   3.3s  ok: events=1 text='こんにちは！社内検証用のアシスタントです。何かお手伝いで
21:41:49   3.6s  ok: events=1 text='こんにちは！社内向け検証用のアシスタントです。何かお手伝
```
:::

拒否は権限がないというエラー（HTTP 403 `PERMISSION_DENIED`）として、どの権限がどのリソースで拒否されたかを含む文面で返りました。ローカルの検証4では専門エージェントの失敗が成功の形のツールの結果で返りましたが、この検証では orchestrator を通していません。4本目の記事では3台（orchestrator と専門エージェント2台）を Agent Runtime に出し、スタブモデルで orchestrator のサービスアカウントからエージェントを呼ぶロールを外しています。UC-1〜3 を2回ずつ送った6回はすべて HTTP 200、タスクの状態は `COMPLETED` で、期待する内容はなく、本文に権限の拒否（HTTP 403）を示す文字列が含まれていました。同じ条件でモデルを Gemini 3.5 Flash-Lite にして9回送った確認では、すべて HTTP 200、`COMPLETED` で、どの返事も情報を取得できなかったことを伝えていました。権限の拒否に触れない返事もありました。確認は1つのモデルで9回だけです。

<br>

# まとめ
## 確かめたこと
| 確かめたこと | 結果 |
| --- | --- |
| 専門エージェントの停止 | 担当に関わる質問だけに及ぶ。組み合わせの質問は縮退 |
| モデルのレート制限、セッションの保存先の利用不可 | 5つのユースケースがすべてエラー |
| A2A のタイムアウト（3秒） | 専門エージェントを使わない会話の続きと記憶には及ばない。待ち時間の上限（10秒）より短いので `hang` にならない |
| モデル呼び出しの30%が失敗 | 成功率は通るモデル呼び出しの数から見積もった値に近い（各80回） |
| セッションの保存先の書き込みだけが失敗 | 5件ともエラー |
| セッションの保存先の書き込みがエラーなしで失われる | 5件とも `hang`。履歴が空になり、同じ呼び出しを繰り返す |
| 呼び出し権限の剥奪（ローカル） | 専門エージェントを呼ぶ質問は即座にエラー。会話の続きと記憶は成功 |
| 実モデルでの3種類の障害 | 想定15件のうち9件が一致。不一致のうち4件は失敗を言葉で伝えた回答を自動分類が `silent_wrong` と判定したもの。障害の最中の `silent_wrong` の判定は UC-5 の1件を含めて5件で、回答を読んだ判断では誤りを隠した回答は0件 |
| クラウドで呼び出し元のロールを外す | 外してから53秒後に権限の拒否。戻して `get` はすぐに、`query` は90秒後に成功に戻った |

追加の確認を除き、件数で想定を並べられる検証1（20件）、検証3（10件）、検証4（5件）、検証5（15件）の合計50件のうち、39件が一致し、11件が外れました。外れた11件は書き込みが失われる場合の5件と実モデルの6件です。実モデルの6件のうち4件は自動分類の誤り、2件は UC-5 の結果の揺れによるものです。検証2は成功率の想定5つと実測の差がいずれも80回の標準誤差の2倍以内でした。

この50件に含めていない想定もあります。検証2は成功率、検証6はロールを操作したあとの変化について想定を立てたので、質問ごとの一致・不一致とは分けて扱います。検証1の追加の確認と、検証3で上限を超えた理由の確認も含めていません。後者の想定は外れました。検証6で判定した3件はすべて一致しました。反映までの秒数は目安だったので判定していません。戻したあとの `get` と `query` で反映の時刻が違うことは想定していませんでした。違いの理由は未確認です。

## 自分の理解
障害の影響は壊れた部品を通る質問の範囲で決まります。ここまでは想定どおりでした。想定が外れたのは書き込みがエラーなしで失われる障害でした。エラーが出ないだけでなく、応答も返らない状態になることに、気付いていませんでした。

実モデルの検証では実モデルが失敗を言い換えると、語の一致で判定する仕組みは、失敗を伝える回答と誤りを隠した回答を区別できないと分かりました。`silent_wrong` が本当に出ないかを確かめるには、回答を読むか、失敗を構造化して返す仕組みが要ると理解しました。

権限の取り消しはすぐに効くとは限りません。取り消したあとに、効いたことを確かめる手順が要ると理解しました。

<br>

# 運用上の考慮点
別の実装でも当てはまる仕様と、今回の構成に依存することに分けます。ADK の記述は `google-adk` 2.15.1 で確認した範囲です。仕組みの一部だけが仕様の項目は両方の小見出しに分けて書きます。

## 製品やライブラリの仕様
| 内容 | 由来 | 確認の方法 |
| --- | --- | --- |
| `Runner` は実行のたびにセッションサービスからセッションを読み、イベントを書き足す。そのため、使っているセッションの保存先が止まると質問を処理できない | ADK（[`runners.py`](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/runners.py)） | コードと検証1 |
| `AgentTool` で呼んだ専門エージェントが内容を返さずにエラーで終わると、エラーの文がツールの結果になる。呼び出し元には例外ではなく、成功の形の結果が返る | ADK（[`agent_tool.py`](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/tools/agent_tool.py)） | コードと検証1、2、4 |
| LLM 呼び出しの上限の既定は 1回の実行あたり500回。環境変数 `ADK_MAX_LLM_CALLS` か `RunConfig` の `max_llm_calls` で変えられる | ADK（[`run_config.py`](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/agents/run_config.py)） | コードと検証3 |
| A2A サーバー側の実行には呼び出し元の `max_llm_calls` は引き継がれない。専門エージェント側の上限は専門エージェント側で設定する | ADK（[`request_converter.py`](https://github.com/google/adk-python/blob/v2.15.1/src/google/adk/a2a/converters/request_converter.py)） | コードだけ。上限を変えた実行はしていない |
| 同じイベントループで同期処理が続く間は `asyncio` の時間の上限が来ても中断が進まない | Python の `asyncio`。今回止めていた同期処理は ADK の A2A 応答の変換など | 検証3の測定 |
| IAM の変更は結果整合で、反映は通常2分、7分以上かかることもある | Google Cloud（[公式](https://docs.cloud.google.com/iam/docs/access-change-propagation)） | 公式資料と検証6 |

## 今回の構成に依存すること
| 内容 | 何に依存するか |
| --- | --- |
| モデルかセッションの保存先が止まると、5つの質問がすべて失敗した | どの質問もモデルを呼び、同じ保存先を使う構成。モデルや保存先を担当ごとに分けると、影響の範囲は変わりうる（確かめていない） |
| レート制限のエラー文がそのまま利用者の応答に出た。利用者に見せる文面と内部の記録は分ける必要がある | 検証コードが例外を文字にして返す作り |
| 専門エージェントの失敗が利用者に伝わるかは、返事の文面で決まった。自動で検出するには特定の語に頼らず、失敗を構造化して返すことを検討する | スタブは結果をそのまま返し、実モデル（Gemini 3.5 Flash-Lite、少ない回数）は言い換えた。判定は語の一致で行った |
| 書き込みがエラーなしで失われると、応答が返らなくなった。呼び出しの回数の上限は既定より小さくする | 書き込みを捨てる障害は検証コードで作ったもの。同じ呼び出しを繰り返したのはスタブで、実モデルでは確かめていない |
| 呼び出し側の時間の上限が遅れて働いた | 専門エージェントからイベントが届き続け、その変換が同じプロセスで同期処理されたこと |
| 通る呼び出しの数が多い質問ほど成功率が下がり、呼び出しの数から見積もれた | 呼び出しごとに独立した30%の失敗を注入し、再試行をしない検証の作り。再試行がある場合は確かめていない |
| 権限の取り消しは効くまでに50秒〜1分半ほどかかり、拒否のあとに1回成功することもあった。取り消しの直後や1回の拒否だけでは判断しない | 秒数は今回のプロジェクトとサンプルのエージェントでの2回の測定値。`get` と `query` で反映の時刻が違った理由は確認していない |

## 検証対象外
- A2A のタスクストアへの障害。注入点はありますが障害を与えていません。
- 専門エージェントを A2A で Agent Runtime に出した構成。検証6はサンプルのエージェントで確認したので、orchestrator 経由でのクラウドの権限の剥奪は本記事の検証対象外で、4本目の記事で3台の構成を使って確認しています（[検証6](#検証6-クラウドで呼び出し元のロールを外す)の末尾）。
- 実モデルでの、モデル呼び出しの失敗（レート制限）。実モデルでは注入できません。
- 実モデルでの、セッションの書き込みの喪失。LLM 呼び出しを繰り返し、費用が膨らむためです。
- 実モデルでの記憶（UC-5）の比較。実モデルの記憶の引き出しが不安定で、比較できませんでした。
- セッションの保存先の読み取りだけが失敗する場合と書き込みの一部だけが失われる場合。

<br>

# おわりに
マルチエージェントの障害時の挙動は壊れた部品を通る質問の範囲で決まること、エラーが出ない失敗（書き込みの喪失による応答の停止）があること、実モデルが失敗を利用者向けの文面で伝えるので、語の一致での判定が外れることを実際に検証して確認しました。検証した障害はモデル、セッションの保存先、A2A、専門エージェント、権限の5種類に限っています。

次の記事では権限の分離とトレースを扱います。

<br>

# 参考リンク
- [ADK のセッション・状態・記憶の概要](https://adk.dev/sessions/)
- [Agent Runtime の概要（Google Cloud）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale)
