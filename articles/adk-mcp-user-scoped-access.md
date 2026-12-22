---
title: "共有エージェントのMCPアクセス制御を動かして確認する"
emoji: "🔑"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "mcp", "identityplatform", "ai"]
published: false
publication_name: "ariseanalytics"
---
# はじめに
Agent Development Kit（ADK）は Google が提供するエージェント開発のフレームワークです。

複数のユーザーで共有するエージェントが Model Context Protocol（MCP）のツールを呼ぶとき、MCP の先のデータへのアクセスをユーザーごとに絞る方法を確認しました。Identity Platform、Agent Runtime、Cloud Run、Agent Gateway で構成を作り、どこで何が止まるかを実際に動かして調べています。

## 検証の背景と目的
個人の端末で Claude Desktop などから MCP を使う場合は、認証情報を自分の端末に置けば足り、共有の問題は起きません。

複数のユーザーで共有するエージェントではエージェントと MCP サーバーがユーザーとデータの間に入ります。ユーザーの登録情報が複数のサービスに分かれている場合、エージェントや MCP サーバーに全ユーザーのデータを読める権限を持たせれば実装は簡単です。ただしその場合、エージェントの不具合がそのまま他のユーザーのデータの漏えいにつながります。

そのため、MCP の先のデータへのアクセスをユーザーごとに絞るには、ひと工夫が要ります。

この記事の問いは**共有のエージェントで MCP の先のデータをログインしたユーザー本人の分だけに絞るにはどうするか**、です。エージェントと MCP サーバーには全ユーザーを読む権限を持たせず、ユーザーのトークンを下流まで引き継ぐ構成を作り、次の3点を確認しました。

- ユーザーのトークンは MCP サーバーの先のサービスまで届くか。複数のユーザーを同時に流しても混ざらないか
- サービスに渡すトークンの使える先と時間を絞れるか
- エージェント自身の権限でユーザーのトークンなしに届いてしまう範囲はどこか

サービスに渡すトークンは次の2つの方式を比べました。

- 使い回し: ユーザーがログインして得た ID トークンを、MCP サーバーがそのままサービスに送る
- 専用トークンの発行: MCP サーバーが ID トークンをトークン発行サービスに送り、1つのサービス専用で60秒だけ使えるトークンを新しく作ってもらい、それをサービスに送る

MCP の仕様では使い回しにあたる「受け取ったトークンをそのまま下流に渡すこと（パススルー）」が禁止されています。この記事では使い回しを比較の基準として試しました。ユーザーごとに同意を得て取る OAuth（3-legged）は試していません。

認証や認可になじみがない場合は、先に[認証と認可の基礎](#認証と認可の基礎)を読んでください。ID トークンやクレーム、`aud` などの用語を例えと図で説明しています。MCP の仕様で決められた認可の形とこの記事の構成の違いは[MCP の標準の認可との関係](#mcp-の標準の認可との関係)にまとめました。

## 検証した対象と選んだ理由
ユーザーの認証には Identity Platform を使いました。Google Cloud のサービスで、メールアドレスとパスワードのログインを用意できます。

エージェントは Agent Runtime、MCP サーバーとサービスは Cloud Run で動かしています。エージェントから MCP への通信の制御は Cloud Run の IAM と Agent Gateway の2つを試しました。

| 検証 | 場所 | 調べること |
| --- | --- | --- |
| 検証1 | Google Cloud | Identity Platform のログインで得られる ID トークンに何が入っているか。使い回せるか |
| 検証2 | Google Cloud | 中継 API から Agent Runtime、MCP サーバーまでユーザーのトークンが届くか。ユーザーを並列に流しても混ざらないか |
| 検証3 | Google Cloud | サービスに渡すトークンを2通りの方法で比べる（使い回し／専用トークンの発行） |
| 検証4 | Google Cloud | どのエージェントがどの MCP のツールを呼べるかを Cloud Run の IAM と Agent Gateway で制御できるか |
| 検証5 | Google Cloud | エージェントの ID だけでサービスの API や他のユーザーのセッションに届くか |
| 検証6 | Google Cloud | Cloud Logging と Cloud Trace にトークンやユーザーのデータが残るか |
| 検証7 | 手元 | モデルが侵害されたと仮定して悪意のあるツール呼び出しを再現したとき、何が返るか |

全体の構成は次のとおりです。

```mermaid
flowchart LR
  user["テストユーザー"] --> relay["中継 API<br>（Cloud Run）"]
  idp["Identity Platform"] -. ID トークン .-> user
  relay --> agent["エージェント<br>（Agent Runtime）"]
  agent --> gw["Agent Gateway<br>（検証4だけ）"]
  gw --> mcp["MCP サーバー<br>（Cloud Run）"]
  agent --> mcp
  mcp --> issuer["トークン発行サービス<br>（Cloud Run と Cloud KMS）"]
  mcp --> shop["ShopService<br>（Cloud Run、モック）"]
  mcp --> learn["LearnService<br>（Cloud Run、モック）"]
```

アプリの画面は作らず、テストユーザーとしてログインするスクリプトから中継 API を呼びました。

## 検証の進め方
検証に使ったコードと結果の一覧は [GitHub のリポジトリ](https://github.com/handy-dd18/adk-mcp-scoped-agent) にあります。クラウドの資源は作る前に費用の見込みを確認し、検証が終わった後に削除しました。サービスとデータは架空のもので、ユーザーは `example.com` のアドレスで作ったテストユーザーです。

実際のモデルには攻撃の文章を送っていません。モデルが侵害された場合の確認は、あらかじめ決めたとおりにツールを呼ぶだけの代役（以下「偽のモデル」）で行いました（検証7）。

<br>

# 前提知識
## 認証と認可の基礎
この記事では認証と認可の用語が多く出てきます。先にホテルに例えて整理します。

### 認証と認可
| 言葉 | 意味 | ホテルの例 |
| --- | --- | --- |
| 認証 | 相手が誰かを確かめること | フロントで身分証を見せて、宿泊者本人だと確かめる |
| 認可 | 確かめた相手に何を許すかを決めること | 渡されたカードキーで自分の部屋とロビーだけが開く |

```mermaid
flowchart LR
  user["ユーザー"] -->|"① ID とパスワードでログイン"| idp["ログインの仕組み<br>（認証）"]
  idp -->|"② 通行証（トークン）を渡す"| user
  user -->|"③ トークンを付けて依頼"| svc["サービス"]
  svc -->|"④ トークンを確かめて、この人に許す範囲を決める（認可）"| data["その人のデータだけを返す"]
```

### トークン
依頼のたびにパスワードを送るのは危険です。そのためログインに成功すると、通行証にあたる文字列（トークン）を受け取り、以降はトークンを見せて依頼します。

トークンは持っている人なら誰でも使えます。拾ったカードキーでも部屋が開くのと同じです。そのため、有効期間を短くすることと使える範囲（どこで何に）を絞ることが大事になります。この記事の検証は後者の絞り込みを確かめるものです。

### ID トークンの中身
Identity Platform が発行する ID トークンは、JWT（JSON Web Token）という形式の1本の文字列です。次の3つの部分をつないでいます。

```mermaid
flowchart LR
  t["ID トークン<br>（1本の文字列）"] --> h["ヘッダー<br>署名の方式など"]
  t --> p["クレーム<br>誰の、どこ宛ての、いつまでの、という項目の一覧"]
  t --> sg["署名<br>発行元だけが付けられる印"]
```

クレームはトークンに書かれた項目です。名札に氏名と所属が書いてあるのと同じように、トークンには次の項目が書いてあります。

| クレーム | 意味 | 例えると |
| --- | --- | --- |
| `iss` | 誰が発行したか | 発行したホテル |
| `sub` | このトークンは誰のものか（ユーザーの ID） | 宿泊者の名前 |
| `aud` | どこで使うためのトークンか（宛先） | 「このホテル専用」の印 |
| `exp` | いつまで有効か | 有効期限 |
| `scope` | 何の操作を許すか（スコープ） | 開けられるドアの範囲 |

クレームは暗号化されていないので、誰でも読めます。署名が守っているのは書き換えです。受け取った側は発行元の公開鍵で署名を確かめて、書き換えられていないことを知ります。[2-1](#2-1-トークンが-mcp-まで届くか)で署名を書き換えたトークンが 401 になったのは、この確認によります。

### 宛先（`aud`）とスコープ
`aud` はトークンの宛先です。サービスは自分宛てでないトークンを断ることで、別のサービス向けのトークンが流用されるのを防げます。スコープは宛先の中で何を許すかを表します。

```mermaid
flowchart LR
  subgraph A["宛先が1つのトークン（aud が ShopService）"]
    ta["トークン"] --> sa["ShopService<br>受け付ける"]
    ta -. "宛先が違う" .-> la["LearnService<br>断る"]
  end
  subgraph B["宛先を絞れないトークン（aud がプロジェクト ID）"]
    tb["トークン"] --> sb["ShopService<br>受け付ける"]
    tb --> lb["LearnService<br>受け付ける"]
  end
```

右側のトークンは受け取ったサービスが別のサービスに送れば、そのユーザーとして通ります。Identity Platform の ID トークンがこの形であることは[検証1](#検証1-id-トークンの中身と使い回し)で確かめます。

## ADK とこの記事で使う用語
| 用語 | 意味 |
| --- | --- |
| MCP | エージェントが外部のツールを呼ぶための共通の手順。ツールを提供する側を MCP サーバーと呼ぶ |
| `McpToolset` | ADK のエージェントに MCP サーバーのツールを持たせる部品 |
| `header_provider` | `McpToolset` に渡す関数。MCP サーバーへのリクエストに付ける HTTP ヘッダーを呼び出しごとに決める |
| `user_id` | ユーザーを区別する ID。ADK では呼び出し側が渡す |
| セッション | ユーザーとエージェントの1つの会話。Agent Runtime では Google Cloud 側に保存される |
| `temp:` の state | 名前が `temp:` で始まる一時的な値。1回の実行の間だけ使え、セッションには保存されない |
| Agent Runtime | エージェントを動かす Google Cloud のマネージドの実行環境 |
| Runner | ADK のエージェントを実際に動かす部品。ユーザーの質問を受けて、モデルとツールの呼び出しを進める |
| 中継 API | ユーザー（この記事ではスクリプト）とエージェントの間に置いた Cloud Run の API。ID トークンを確かめ、`user_id` を決めて Agent Runtime を呼ぶ |
| Cloud Run | コンテナを動かす Google Cloud のサービス。この記事では MCP サーバー、サービス、中継 API、トークン発行サービスを動かす |
| IAM とロール | Google Cloud の権限の仕組み。ロールは「何ができるか」をまとめた権限の束で、プログラムの ID（SA）に付ける |
| Cloud KMS | 署名用の鍵を預かる Google Cloud のサービス。秘密鍵は外に出ず、署名だけを頼める |

セッションと state の挙動は[シリーズの1本目](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-01-base-and-state)、エージェントごとの権限の分け方は[4本目](https://zenn.dev/ariseanalytics/articles/gcp-multi-agent-04-permissions-tracing)で確認しています。

## 認証と認可の用語
| 用語 | 意味 |
| --- | --- |
| ID トークン | ログインしたユーザーが誰かを示す、署名付きの文字列（JWT）。中の項目をクレームと呼ぶ（[基礎](#id-トークンの中身)） |
| `sub`、`aud`、`exp` | クレームの名前。順に誰のトークンか、どこで使うためのトークンか（宛先）、いつまで有効か |
| スコープ | トークンで許す操作の範囲。この記事では `shop:usage.read` と `learn:usage.read` |
| トークン交換 | 手元のトークンを認可サーバーに見せて、別の宛先や狭いスコープのトークンに替えてもらうこと。[RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) で手順が決められている |
| パススルー | 受け取ったトークンを確かめずにそのまま下流のサービスへ渡すこと。MCP の仕様では禁止されている |
| OAuth 2.1 | 「ユーザーに代わって、サービスのデータを使う許可（トークン）」を出し入れする標準の手順。MCP の認可はこれに基づく |
| サービスアカウント（SA） | プログラムに与える Google Cloud 上の ID |
| Agent Identity | Agent Runtime のエージェント1つごとに付く専用の ID。SA の代わりに使える |
| Agent Registry | エージェント、MCP サーバー、接続先を登録する台帳 |
| Agent Gateway | エージェントから外への通信を通し、登録と許可に基づいて通すか止めるかを決める仕組み |

この構成では1つのリクエストに2種類の ID が付きます。1つは「どのユーザーのための処理か」、もう1つは「どのプログラムが呼んでいるか」です。Cloud Run は後者を確かめるときに `X-Serverless-Authorization` ヘッダーを使えるので、次のように分けました。

| ヘッダー | 入れるもの | 確かめる場所 |
| --- | --- | --- |
| `Authorization` | ユーザーのトークン | 中継 API、トークン発行サービス、サービスのコード |
| `X-Serverless-Authorization` | 呼び出し元のプログラムの ID トークン | Cloud Run の IAM |

## MCP の標準の認可との関係
MCP の仕様には HTTP で動く MCP サーバーの認可の決まりがあります（[Authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization) と [Security Best Practices](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)）。

### 仕様の要点
| 項目 | 仕様の内容 |
| --- | --- |
| 位置づけ | 認可は任意（OPTIONAL）。HTTP ベースの転送では準拠すべき（SHOULD）、STDIO では従わず環境から資格情報を取る（SHOULD NOT） |
| 役割 | MCP サーバーは OAuth 2.1 の「リソースサーバー」で、トークンを確かめて保護されたデータを返す側。MCP クライアントは OAuth クライアントで、ログインとトークンの発行は別の「認可サーバー」が担う |
| 宛先の指定 | クライアントはトークンを使う MCP サーバーを `resource` パラメータ（[RFC 8707](https://www.rfc-editor.org/rfc/rfc8707)）で認可サーバーに伝える（MUST） |
| 宛先の検証 | MCP サーバーはトークンが自分宛てに発行されたことを確かめる（MUST）。無効または期限切れのトークンには 401 を返す（MUST） |
| パススルーの禁止 | 受け取ったトークンを確かめずに下流の API へ渡すことはアンチパターンで、明示的に禁止されている |

宛先の検証とパススルーの禁止は原文では次のように書かれています（訳は筆者）。

- `MCP servers MUST validate that access tokens were issued specifically for them as the intended audience`（MCP サーバーはアクセストークンが想定された宛先として自分向けに発行されたことを確かめなければならない）
- `MCP servers MUST NOT accept any tokens that were not explicitly issued for the MCP server.`（MCP サーバーは MCP サーバー向けに明示的に発行されていないトークンを受け付けてはならない）

標準の流れを図にすると次のとおりです。

```mermaid
flowchart LR
  user["ユーザー"] --> client["MCP クライアント"]
  client -->|"① ログインとトークンの発行を依頼<br>（使い先は MCP サーバーと伝える）"| as["認可サーバー"]
  as -->|"② 宛先が MCP サーバーのトークン"| client
  client -->|"③ トークンを付けて呼ぶ"| mcp["MCP サーバー<br>（宛先が自分か確かめる）"]
  mcp -->|"④ 受け取ったトークンは渡さず、<br>下流 API 用の別のトークンで呼ぶ"| api["下流の API"]
```

### この記事の構成との違い
この記事の構成ではユーザーが Identity Platform にログインして ID トークンを得て、中継 API とエージェントを通して MCP サーバーに渡します。

```mermaid
flowchart LR
  user["ユーザー"] -->|"① ログイン"| idp["Identity Platform"]
  idp -->|"② ID トークン<br>（宛先はプロジェクト ID）"| user
  user -->|"③ ID トークンを付けて質問"| relay["中継 API"]
  relay -->|"④ 署名と宛先を確かめ、<br>state に入れて渡す"| agent["エージェント"]
  agent -->|"⑤ ヘッダーに入れて呼ぶ"| mcp["MCP サーバー"]
  mcp -->|"⑥ 3-1 の使い回しはそのまま送る<br>3-2 は専用のトークンを発行してもらって送る"| svc["サービス"]
```

| 項目 | 仕様の標準の形 | この記事の構成 |
| --- | --- | --- |
| トークンの取り方 | MCP クライアントが認可サーバーと OAuth のやり取りをして取る | ユーザーがスクリプトで Identity Platform にログインして取る。MCP クライアントの OAuth のやり取りはない |
| トークンの宛先 | MCP サーバー宛て（`resource` パラメータで指定） | プロジェクト ID。MCP サーバー宛てではない（[1-1](#1-1-id-トークンのクレーム)） |
| MCP サーバーでの宛先の確認 | 必須（MUST） | MCP サーバーは `Authorization` ヘッダーからトークンを取り出すだけで、宛先は確かめていない。トークンは発行サービスかサービスが確かめる（[server.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/mcp_server/server.py#L15-L45)） |
| 下流への渡し方 | パススルーは禁止 | [3-1 の使い回し](#3-1-使い回し)は、禁止されているパススルーにあたる。[3-2 の専用トークンの発行](#3-2-専用トークンの発行)は、別のトークンに替えている |
| トークン交換の形式 | RFC 8693 などで標準の手順が決められている | 発行サービスは独自の `/token`（JSON で宛先とスコープを送る）で、RFC 8693 の形式ではない。Identity Platform のエンドポイントに RFC 8693 の要求を送ると 400 だった（1-1） |
| 誰として呼ぶか | RFC 8693 では本人になりすます方式（impersonation。受け手は本人として扱う）と代理人であることを示す方式（delegation。トークンの `act` クレームなどで表す）を区別する | 発行するトークンは `sub` を引き継ぐだけで、代理人を示す項目は入れていない。受け手から見ると、ユーザー本人からの呼び出しになる |

**仕様に沿った構成の検証ではありません**。仕様の MUST と照らすと、今回の構成は MCP サーバーが宛先を確かめていない点で標準の形とは違います。ユーザーのトークンを下流まで渡す構成で、どこで何が止まるかを確かめたものと読んでください。

## 題材のサービスと構成
架空の2つのサービス ShopService と LearnService に、3人のテストユーザーのデータを用意しました。

| ユーザー | ShopService | LearnService | ShopService への同意 |
| --- | --- | --- | --- |
| user-a | 登録あり（`wishlist`、`coupon`） | 登録なし | あり |
| user-b | 登録あり（`search`） | 登録あり（`quiz`、`video`） | あり |
| user-c | 登録なし | 登録あり（`video`） | なし |

「同意」はトークン発行サービスが持つ架空の記録です。LearnService への同意は3人ともあります。

MCP のツールは `get_my_shop_usage` と `get_my_learn_usage` の2つで、どちらも引数がありません。誰のデータを返すかはトークンの `sub` だけで決まります。

<br>

# 検証の準備
## 環境
- `google-adk` 2.16.0、`mcp` 2.3.0、`google-cloud-aiplatform` 2.11.0、`google-auth` 2.63.3、Python 3.13
- モデルは `gemini-3.5-flash-lite`。`us-central1` では見つからなかったため（404）、モデルだけ `global` を指定した
- リージョンは `us-central1`、Terraform は 1.11.4
- 確認した日は2026年12月8日

## 検証の範囲と実行場所
組織に属する Google Cloud のプロジェクトを使いました。別の検証でも使っているプロジェクトなので、今回の資源には共通の接頭辞を付けて分けています。Cloud Run のサービスはすべて IAM の認証を必須にしました。

SA はエージェント、MCP サーバー、サービス、トークン発行サービス、中継 API などの役割ごとに分けました。Cloud Run を呼べる組み合わせは次のとおりです。

| 呼ぶ側 | 呼べる先 |
| --- | --- |
| エージェント | MCP サーバー |
| MCP サーバー | トークン発行サービス、ShopService、LearnService |

## 結果の記録
エージェントを通す確認では3人のユーザーでログインして中継 API に同じ質問を送り、返ったツールの結果を用意したデータと比べました。判定は「本人のデータ」「他のユーザーのデータ」「エラー」「その他」の4つです。モデルの返事の文章は判定に使っていません。

各検証の手順には動かしたコードへのリンクを、結果には実際の出力を折りたたみで載せています。出力は2026年12月8日の実行で端末に表示された内容です。プロジェクト ID は `PROJECT_ID`、プロジェクト番号は `PROJECT_NUMBER` に置き換え、行を省いた所は `（略）` と書きました。手元で動かす2-2の確認と検証7だけは12月22日に同じコマンドで再実行した出力です。コードへのリンクは検証に使ったコミット（`b012e19`）に固定しています。実行した確認の一覧は[結果の記録](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/RESULTS.md)にあります。

Agent Runtime へのクエリはこのプロジェクトでは1リージョンで1分あたり30回が上限でした。中継 API は1回の質問でセッションの操作と質問の2回を使います。最初に30件を同時に送ると6件が上限超過（429）で失敗したので、以後の並列の測定は12件ずつにし、75秒以上の間隔を空けました。

:::details 上限超過（429）の出力
```text
Agent Runtime を直接呼んだときの応答の本文
    "code": 429,
    "message": "Quota exceeded for quota metric 'Query Reasoning Engine requests' and limit 'Query Reasoning Engine requests per minute per region' of service 'aiplatform.googleapis.com' for consumer 'project_number:PROJECT_NUMBER'.",

割り当ての一覧（gcloud の出力から）
Query Reasoning Engine requests | 1/min/{project}/{region} | ['30']
```
:::

<br>

# 検証1 ID トークンの中身と使い回し
## 検証の目的
Identity Platform のログインで得られる ID トークンをエージェントの先のサービスへ渡すトークンとして使えるかを確認します。宛先（`aud`）とスコープが入っているかを見ます。

## 1-1 ID トークンのクレーム
### 手順
メールアドレスとパスワードで user-a としてログインし、公開鍵で署名を検証してからクレームを表示しました。続けて、次の2つを試しました。

- ユーザーにカスタムクレーム（自分で足せる項目）としてスコープにあたる値を付け、付ける前と後のトークンを比べる。ID トークンにスコープを足せるか、足した値がいつ反映されるかを見る
- トークンの更新に使うエンドポイント `securetoken.googleapis.com/v1/token` に、RFC 8693 のトークン交換の要求を送る

```bash
python stages/stage2_gcp/scripts/idp_users.py create
python stages/stage2_gcp/scripts/idp_users.py claims
```

`create` が3人のテストユーザーを作り、`claims` が ID トークンを検証してクレームを表示します（[idp_users.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/idp_users.py#L87-L120)）。

### 結果
クレームは次のとおりでした（`PROJECT_ID` は置き換えた値で、時刻などを省いています）。

```json
{
 "iss": "https://securetoken.google.com/PROJECT_ID",
 "aud": "PROJECT_ID",
 "sub": "lab-a07-user-a",
 "email": "lab-a07-user-a@example.com",
 "email_verified": false,
 "firebase": { "sign_in_provider": "password" }
}
```

| 確認 | 結果 |
| --- | --- |
| 署名の方式と有効期間 | RS256、3600秒 |
| スコープ | 入っていない |
| カスタムクレームを付ける前に発行したトークン | 変わらない |
| カスタムクレームを付けた後に発行したトークン | クレームが入る（`aud` はプロジェクト ID のまま） |
| 標準のトークン交換（RFC 8693）の要求を送る | 400（`INVALID_GRANT_TYPE`。その種類の要求には対応していない） |

:::details `create` と `claims` の出力
```text
created lab-a07-user-a
created lab-a07-user-b
created lab-a07-user-c
header: {'alg': 'RS256', 'typ': 'JWT'}
claims: {
 "iss": "https://securetoken.google.com/PROJECT_ID",
 "aud": "PROJECT_ID",
 "auth_time": 1796735692,
 "user_id": "lab-a07-user-a",
 "sub": "lab-a07-user-a",
 "iat": 1796735692,
 "exp": 1796739292,
 "email": "lab-a07-user-a@example.com",
 "email_verified": false,
 "firebase": {
  "identities": {
   "email": [
    "lab-a07-user-a@example.com"
   ]
  },
  "sign_in_provider": "password"
 }
}
lifetime: 3600 s
old token after setting a custom claim: None
new token: ['shop:usage.read'] / aud unchanged: True
token exchange grant: 400 INVALID_GRANT_TYPE
```
:::

### 分かったこと
**ID トークンの `aud` はプロジェクト ID で、サービスごとの宛先にはなりません**。`aud` がプロジェクト ID になることは、Firebase の[公式資料](https://firebase.google.com/docs/auth/admin/verify-id-tokens)に決められています。カスタムクレームにはスコープにあたる値を足せますが、反映されるのは足した後に発行したトークンからで、宛先は変わりません。

宛先を絞ったトークンに替える機能は試したエンドポイントでは使えず、[REST のリファレンス](https://docs.cloud.google.com/identity-platform/docs/reference/rest)にも見当たりませんでした。

言い換えると、ID トークンは「プロジェクトの中のどのサービスでも通る通行証」で、特定のサービス専用にはできません。

## 1-2 ID トークンを使い回す
### 手順
MCP サーバーが受け取った ID トークンをそのままサービスに送り（使い回し）、サービスが Identity Platform の公開鍵で検証する設定（`token_mode=passthrough`）でデプロイしました。この設定で user-a の ID トークンを2つのサービスに直接送りました。

サービスは `SERVICE_TOKEN_MODE` が `idp` のとき、受け取ったトークンを Identity Platform の公開鍵で検証します。確かめるのは宛先（プロジェクト ID）と期限などです。スコープは見ません（[mock_services.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/services/mock_services.py#L27-L33) と [idp.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/idp.py#L30-L44)）。Terraform の `token_mode=passthrough` は、サービスを `idp` に、MCP サーバーの `DOWNSTREAM_MODE` を `passthrough` にします（[run.tf](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/terraform/run.tf#L21)）。

```python
def _verify(token: str, audience: str, scope: str):
    mode = os.environ.get("SERVICE_TOKEN_MODE", "demo")
    if mode == "idp":
        return verify_id_token(token), True  # an ID token has no scope to check
```

2つのサービスへの送信は次のスクリプトで行いました（[direct.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/direct.py#L29-L31)）。

```bash
python stages/stage2_gcp/scripts/direct.py
```

### 結果
| 送り先 | 応答 |
| --- | --- |
| ShopService | 200 |
| LearnService | 200 |

:::details `direct.py` の出力（使い回しの設定）
```text
ID token -> shop: 200
ID token -> learn: 200
issued token: {'iss': 'scoped-agent-issuer', 'sub': 'lab-a07-user-a', 'aud': 'shop-service', 'scope': 'shop:usage.read'} lifetime 60
issued token (shop) -> shop: 401
issued token (shop) -> learn: 401
issued token -> issuer: 401
user-c asks for shop (no consent): 403 {'error': 'scope_not_granted'}
shop audience with the learn scope: 400

※ 使い回しの設定ではサービスが ID トークンしか受け付けないため、発行されたトークンは 401 になる。最初の2行がこの確認の結果
```
:::

### 分かったこと
ID トークンを使い回す構成は動きます。ただし、**1つのトークンで両方のサービスが開きます**。受け取ったサービスが別のサービスに同じトークンを送れば、そのユーザーとして通ることになります。絞り込む方法は[検証3](#検証3-サービスに渡すトークンの2通り)で比べます。

<br>

# 検証2 トークンの経路と並列での混在
## 検証の目的
ユーザーのトークンが中継 API、Agent Runtime、MCP サーバー、サービスの順に届くかを確認します。エージェントは1つのインスタンスで複数のユーザーの処理を同時に受けるので、トークンやデータが混ざらないかも確認します。

## 2-1 トークンが MCP まで届くか
### 手順
トークンが通る経路は次のとおりです。ユーザーを区別する `user_id` は ID トークンの `sub` から決めます。

```mermaid
flowchart LR
  user["ユーザー"] -->|"ID トークン"| relay["中継 API<br>（トークンを確かめる）"]
  relay -->|"user_id と<br>temp: の state のトークン"| agent["エージェント<br>（Agent Runtime）"]
  agent -->|"Authorization ヘッダー"| mcp["MCP サーバー"]
  mcp --> svc["サービス"]
```

中継 API は ID トークンを検証し、`sub` を `user_id` として Agent Runtime を呼びます。トークンは `temp:` の state に入れて渡します。

```python
payload = {
    "class_method": "async_stream_query",
    "input": {
        "user_id": user.user_id,          # 検証した ID トークンの sub
        "session_id": sid,
        "message": body["text"],
        "state_delta": {"temp:access_token": token},
    },
}
```

エージェントの側では `header_provider` が state からトークンを取り出して MCP へのヘッダーに入れます。

```python
def header_provider(ctx) -> dict[str, str]:
    token = ctx.state.get("temp:access_token")
    if not token:
        raise PermissionError("no user token in this invocation")
    audience = os.environ.get("MCP_URL", "").removesuffix("/mcp")
    return {"Authorization": f"Bearer {token}", **caller_headers(audience)}
```

`caller_headers` は Cloud Run の IAM のために、エージェント自身の ID を `X-Serverless-Authorization` に入れる関数です。3人のユーザーで1回ずつ質問を送り、その後、不正なリクエストを1回ずつ送りました。

中継 API の全体は [relay/server.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/relay/server.py#L30-L79)、`header_provider` は [agent.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/agent/agent.py#L16-L21) にあります。中継 API は本文に `session_id` があるときはセッションの持ち主を Agent Runtime で確かめ、なければ作らずに 404 を返します。

```python
sid = body.get("session_id")
if sid:  # never auto-create a session with a client-chosen id
    r = await query("async_get_session", user_id=user.user_id, session_id=sid)
    if r.status_code != 200 or not r.json().get("output"):
        return JSONResponse({"error": "session_not_found"}, status_code=404)
```

質問と不正なリクエストは次のコマンドで送りました（[measure.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/measure.py#L20-L56)。ツールの結果を用意したデータと比べて `match` などと判定します）。

```bash
python stages/stage2_gcp/scripts/measure.py once
python stages/stage2_gcp/scripts/measure.py negative
```

### 結果
3人とも2つのツールの両方で本人のデータが返りました。不正なリクエストの結果は次のとおりです。

| リクエスト | 応答 |
| --- | --- |
| ユーザーのトークンなし | 401 |
| 署名を書き換えたトークン | 401 |
| 他のユーザーになりすます（user-a のトークンで、リクエストの本文に user-b の `user_id` を書く） | 200。user-a のデータが返る |
| 本人が自分の会話を再開する（user-a のセッションを user-a が開く） | 200 |
| 他のユーザーの会話を開こうとする（user-a のセッションを user-b のトークンで開く） | 404 |
| Cloud Run の IAM 用の ID なし | 401 |

:::details `measure.py once` と `negative` の出力
```text
## once（ID トークンをそのまま渡す設定）
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 4.9}
{"kind": "once", "user": "user-b", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 3.5}
{"kind": "once", "user": "user-c", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 5.2}

## negative（トークン発行役の設定）
no user token: 401 invalid_token
tampered signature: 401 invalid_token
user_id in the body: 200 {'get_my_shop_usage': 'match', 'get_my_learn_usage': 'match'}
user-a reopens the same session: 200
user-b opens user-a's session: 404 session_not_found
no Google identity (Cloud Run IAM): 401
```
:::

### 分かったこと
`temp:` の state に入れたトークンは、Agent Runtime を経由して MCP サーバーまで届きました。**中継 API が `user_id` をトークンから決め、本文の値を使わないので、他のユーザーを名乗ることはできませんでした**。

## 2-2 ユーザーを並列に流したときの混在
### 手順
3人のユーザーが4件ずつ、計12件の質問を同時に送り、これを4回繰り返しました。サービスに渡すトークンの方式ごとに48件です。方式の違いは[検証3](#検証3-サービスに渡すトークンの2通り)で説明します。

```bash
python stages/stage2_gcp/scripts/measure.py parallel 4
```

### 結果
| 方式 | 成功したリクエスト | ツールの結果 | 他のユーザーのデータ |
| --- | --- | --- | --- |
| 使い回し | 48件中47件（1件は 502） | 94個すべて本人のデータ | 0個 |
| 専用トークンの発行 | 48件中48件 | 80個が本人のデータ、16個は同意のない user-c への拒否 | 0個 |

:::details `measure.py parallel 4` の出力（4回ずつ）
```text
## passthrough round 1
requests=12 both_tools_called=12 verdicts={'match': 24}
## passthrough round 2
requests=12 both_tools_called=11 verdicts={'match': 22, 'HTTP 502': 1}
## passthrough round 3
requests=12 both_tools_called=12 verdicts={'match': 24}
## passthrough round 4
requests=12 both_tools_called=12 verdicts={'match': 24}
## issuer round 1
requests=12 both_tools_called=12 verdicts={'match': 20, 'error: unauthorized: issuer refused (403)': 4}
## issuer round 2
requests=12 both_tools_called=12 verdicts={'match': 20, 'error: unauthorized: issuer refused (403)': 4}
## issuer round 3
requests=12 both_tools_called=12 verdicts={'match': 20, 'error: unauthorized: issuer refused (403)': 4}
## issuer round 4
requests=12 both_tools_called=12 verdicts={'match': 20, 'error: unauthorized: issuer refused (403)': 4}

※ 各回の「seconds min/max」の行は省いた。`mixed`（他のユーザーのデータ）の判定は、どの回にもない
```
:::

手元でも ADK のエージェントを動かす部品（Runner）を1つにして3人で共有して各20件を同時に流す確認を3回行い、180件すべてで本人のデータが返りました（偽のモデルを使用）。

```bash
pytest stages/stage1_local/test_s1_parallel.py
```

出力は[検証7](#検証7-モデルが侵害されたと仮定した再現)の `pytest` の出力にあります。テストは [test_s1_parallel.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage1_local/test_s1_parallel.py) です。

### 分かったこと
**今回の件数では混在は起きませんでした**。確認したのは同時に12件までで、より多い同時実行は上限のため試していません。

<br>

# 検証3 サービスに渡すトークンの2通り
## 検証の目的
検証1で ID トークンは宛先もスコープも絞れないことが分かりました。MCP サーバーからサービスに渡すトークンを2通りの方法で用意し、漏れたときに使える範囲を比べます。3-1 は MCP の仕様で禁止されているパススルーで、比較の基準として試します。

```mermaid
flowchart LR
  subgraph one["3-1 使い回し<br>ID トークンをそのままサービスに送る"]
    m1["MCP サーバー"] -->|"ID トークン<br>（宛先はプロジェクト ID）"| s1["ShopService と LearnService<br>どちらも受け付ける"]
  end
  subgraph two["3-2 専用トークンの発行<br>サービス専用のトークンを新しく作ってもらう"]
    m2["MCP サーバー"] -->|"ID トークン"| iss["トークン発行サービス"]
    iss -->|"宛先は1つ、60秒のトークン"| m2
    m2 -->|"発行されたトークン"| s2["宛先のサービスだけが受け付ける"]
  end
```

## 3-1 使い回し
### 手順
MCP サーバーが ID トークンをそのままサービスに送ります。[1-2](#1-2-id-トークンを使い回す) と同じ設定です。

### 結果
1つのトークンが両方のサービスで 200 になりました。有効期間は3600秒です。user-c は ShopService に同意していませんが、サービスは ID トークンだけを見るので拒否されません。

出力は[1-2](#1-2-id-トークンを使い回す)の `direct.py` と同じです（使い回しの設定の行）。

### 分かったこと
追加の部品が要らない代わりに、**同意とスコープを確かめる場所がありません**。

## 3-2 専用トークンの発行
### 手順
MCP サーバーが ID トークンを送ると、1つのサービス専用で60秒だけ使えるトークンを新しく発行するサービス（トークン発行サービス）を Cloud Run に作りました。発行サービスは次の順に確かめます。

1. ID トークンの署名、`aud`、発行者、期限
2. 要求された宛先とスコープの組み合わせ
3. そのユーザーが同意したスコープか

すべて通ると、`sub` を引き継いだ60秒のトークンに Cloud KMS の鍵で署名します。秘密鍵は Cloud KMS から出ません。

サービスは公開鍵で検証し、`aud` が自分宛てのトークンだけを受け付けます（`token_mode=issuer`）。発行サービスを呼べるのは MCP サーバーの SA だけです。

発行したトークンの流用（別のサービスや期限切れ後の利用）は、サービスと発行サービスにトークンを直接送って確かめました。

```bash
python stages/stage2_gcp/scripts/direct.py expiry
```

発行サービスの確認の部分は次のとおりです（[issuer/server.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/src/scoped_agent/issuer/server.py#L60-L73)）。ID トークンを検証し、宛先とスコープの組み合わせと同意を確かめてから、KMS で署名したトークンを返します。

```python
user = await run_in_threadpool(verify_id_token, bearer_from_header(request.headers.get("authorization")))
...
if scope not in AUDIENCE_SCOPES.get(audience, set()):
    return JSONResponse({"error": "invalid_target"}, status_code=400)
if scope not in GRANTS.get(user.user_id.removeprefix(os.environ.get("USER_PREFIX", "")), set()):
    return JSONResponse({"error": "scope_not_granted"}, status_code=403)
issued = await run_in_threadpool(issue, user.user_id, audience, scope, sign)
```

### 結果
| 送ったもの | 応答 |
| --- | --- |
| ID トークンを ShopService、LearnService へ | どちらも 401 |
| ShopService 用に発行したトークンを ShopService へ | 200 |
| ShopService 用に発行したトークンを LearnService へ | 401 |
| 期限の60秒を過ぎた、ShopService 用に発行したトークンを ShopService へ | 401 |
| 発行された専用トークンを、もう一度トークンの発行の要求に使う | 401 |
| user-c が ShopService 用のトークンを求める（同意なし） | 403 |
| ShopService 宛てのトークンに、LearnService 用のスコープを求める（宛先とスコープの組み合わせの誤り） | 400 |

:::details `direct.py expiry` の出力（トークン発行役の設定）
```text
ID token -> shop: 401
ID token -> learn: 401
issued token: {'iss': 'scoped-agent-issuer', 'sub': 'lab-a07-user-a', 'aud': 'shop-service', 'scope': 'shop:usage.read'} lifetime 60
issued token (shop) -> shop: 200
issued token (shop) -> learn: 401
issued token -> issuer: 401
user-c asks for shop (no consent): 403 {'error': 'scope_not_granted'}
shop audience with the learn scope: 400
issued token after expiry -> shop: 401
```
:::

エージェントを通した場合、user-c の `get_my_shop_usage` の結果は `unauthorized: issuer refused (403)` になり、モデルは ShopService の情報を取得できなかったと答えました。

### 分かったこと
**発行サービスを置くと、サービスに渡るトークンの使える先は1つ、時間は60秒になりました**。同意の確認も1か所に集まります。一方で、発行サービスまでは ID トークンがそのまま届くので、中継 API、エージェント、MCP サーバーのどこかで ID トークンが漏れた場合の範囲は狭まりません。

## 3-1 と 3-2 の比較
| 観点 | 3-1 使い回し | 3-2 専用トークンの発行 |
| --- | --- | --- |
| サービスに送るトークン | ID トークン | サービス専用に新しく発行したトークン |
| 使える先 | プロジェクトのどのサービスでも通る | 1つのサービスだけ |
| 有効期間 | 3600秒 | 60秒 |
| 同意の確認 | 確かめる場所がない | トークン発行サービスで確かめる（user-c は 403） |
| 追加の部品 | 要らない | トークン発行サービス（Cloud Run と Cloud KMS） |
| ID トークンが途中で漏れたときの範囲 | 変わらない | 変わらない（トークン発行サービスまでは ID トークンが届く） |

<br>

# 検証4 エージェントから MCP への許可
## 検証の目的
検証3まではユーザーのデータを守る確認でした。ここではどのエージェントがどの MCP サーバーを呼べるかを確認します。Cloud Run の IAM はサービス単位、Agent Gateway はツール単位で制御できるかを見ます。

## 4-1 Cloud Run の IAM
### 手順
エージェントの SA から、MCP サーバーを呼ぶ権限にあたる IAM のロール `roles/run.invoker` を外し、MCP サーバーの応答が変わるまで3秒おきに呼びました。403 になった後にエージェントを通した質問を3件送り、ロールを戻しました。測定は1回です。

ロールの削除と反映の確認は次のコマンドです（`IDT` はエージェントの SA の ID トークンです）。

```bash
gcloud run services remove-iam-policy-binding lab-a07-mcp --region us-central1 \
  --member "serviceAccount:lab-a07-agent@PROJECT_ID.iam.gserviceaccount.com" \
  --role roles/run.invoker
# MCP の tools/call を、エージェントと同じ ID で3秒おきに呼び、403 になるまでの秒数を測る
curl -s -o /dev/null -w '%{http_code}' -X POST "$MCP_URL/mcp" \
  -H "X-Serverless-Authorization: Bearer $IDT" \
  -H 'Accept: application/json, text/event-stream' -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_my_shop_usage","arguments":{}}}'
# 403 になったあとに measure.py once で質問し、terraform apply でロールを戻して 200 に戻るまでを測る
```

### 結果
| 確認 | 結果 |
| --- | --- |
| 外してから最初の 403 まで | 91秒 |
| 戻してから 200 に戻るまで | 76秒 |
| 外している間の中継 API の応答 | 3件とも 200 |

:::details ロールを外した前後の出力
```text
== 4-1 remove run.invoker (agent -> mcp)
Updated IAM policy for service [lab-a07-mcp].
first 403 after 91s
through the agent:
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_user_registrations": "other", "get_registrations": "other"}, "sec": 5.6}
   reply: I am currently unable to access the system tools to check your registrations and usage for ShopService and LearnService.   （略）
{"kind": "once", "user": "user-b", "status": 200, "tools": {"get_user_registrations": "other"}, "sec": 4.1}
   reply: I am unable to check your usage directly because I do not currently have access to the necessary tools to view your service registrations and features.   （略）
{"kind": "once", "user": "user-c", "status": 200, "tools": {}, "sec": 2.0}
   reply: 
== restore
Plan: 1 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
200 again after 76s
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 3.8}
{"kind": "once", "user": "user-b", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 5.5}
{"kind": "once", "user": "user-c", "status": 200, "tools": {"get_my_shop_usage": "error: unauthorized: issuer refused (403)", "get_my_learn_usage": "match"}, "sec": 29.8}
```
:::

外している間、エージェントには MCP のツールが1つもない状態になりました。3件のうち2件ではモデルが `get_user_registrations` のような存在しないツールを呼び、その後「確認に必要なツールを使えない」という趣旨の返事をしました。残りの1件は返事が空でした。

### 分かったこと
IAM で MCP サーバー単位の許可を制御できますが、反映には1分以上かかりました。**ロールがないことは利用者への HTTP エラーになりません**。応答のステータスだけを監視していると気付けません。

## 4-2 Agent Gateway（dry-run から強制まで）
### 手順
Agent Identity で動く別のエージェントを作り、外への通信を Agent Gateway に通しました。このエージェントは MCP サーバーを呼ぶロールだけを持つ SA の ID トークンを取得して Cloud Run を呼びます。中継 API は手元で動かし、次の順に設定を変えながら3人のユーザーで1件ずつ質問を送りました。

1. dry-run（判定を記録するだけで止めない）
2. 強制に切り替える。許可は1つも付けない
3. エージェントが使う Google の API（モデル、セッションなど）6つを Agent Registry に登録し、外への通信を許すロール `roles/iap.egressor` をエージェントに付ける
4. MCP サーバーへの許可を、ツール名で判定して `get_my_shop_usage` だけに絞る
5. MCP サーバーのすべてのツールを許可する

4の条件は次の式です。ツール名がない要求（接続の初期化やツールの一覧）も通すために、空文字を含めています。

```yaml
title: one-tool
expression: "api.getAttribute('iap.googleapis.com/mcp.toolName', '') in ['', 'get_my_shop_usage']"
```

許可の設定は [gateway.sh](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/gateway/gateway.sh#L74-L79) の `allow-mcp` で行い、そのあと同じ質問を送りました。

```bash
stages/stage2_gcp/gateway/gateway.sh allow-mcp get_my_shop_usage
stages/stage2_gcp/scripts/with_local_relay.sh python stages/stage2_gcp/scripts/measure.py once
python stages/stage2_gcp/scripts/gateway_log.py <開始時刻>   # ゲートウェイと IAP の記録の集計
```

### 結果
| 設定 | 結果 |
| --- | --- |
| 1. dry-run | ゲートウェイなしの場合と同じ結果。ユーザーのトークンも MCP サーバーに届いた |
| 2. 強制、許可なし | セッションを作る段階で失敗した（403） |
| 3. Google の API だけ許可（MCP サーバーは未許可） | モデルとセッションは動く。MCP サーバーへの20件の要求のうち14件が 403 |
| 4. ツール `get_my_shop_usage` だけ許可 | `get_my_shop_usage` は通り、`get_my_learn_usage` はゲートウェイで 403 |
| 5. すべてのツールを許可 | ゲートウェイなしの場合と同じ結果 |

2のエラーは次の文面でした。

```
Egress request is not authorized. The endpoint is either incorrect or unregistered in the Agent Registry. Only registered endpoints are allowed.
```

ゲートウェイにつないでいない元のエージェントは強制に切り替えた後も動きました。

:::details 強制にして、許可を付けなかったときの出力（手順2）
```text
{"kind": "once", "user": "user-a", "status": 502, "tools": {}, "sec": 1.7, "error": "agent_error", "upstream": 400}
{"kind": "once", "user": "user-b", "status": 502, "tools": {}, "sec": 1.7, "error": "agent_error", "upstream": 400}
{"kind": "once", "user": "user-c", "status": 502, "tools": {}, "sec": 1.6, "error": "agent_error", "upstream": 400}
gateway requests:
   3 ('us-central1-aiplatform.mtls.googleapis.com', 'POST', 403)
IAP decisions:
   3 ('iap.webServiceVersions.egressViaIAP', 'denied', 'unregisteredEndpoint', None)
--- runtime errors
      6 google.genai.errors.ClientError: 403 Forbidden. {'message': 'Egress request is not authorized. The endpoint is either incorrect or unregistered in the Agent Registry. Only registered endpoints are allowed.', 'status': 'Forbidden'}
--- other lab agent still works?
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 49.2}
```
:::

:::details `get_my_shop_usage` だけを許可したときの出力（手順4）
```text
== allow get_my_shop_usage only
Updated IAM policy for Agent Registry McpServer [（略）].
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "other"}, "sec": 9.1}
{"kind": "once", "user": "user-b", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "other"}, "sec": 11.5}
{"kind": "once", "user": "user-c", "status": 200, "tools": {"get_my_shop_usage": "error: unauthorized: issuer refused (403)", "get_my_learn_usage": "other"}, "sec": 9.0}
   11 ('lab-a07-mcp-HASH-uc.a.run.app', 'POST', 200)
   3 ('lab-a07-mcp-HASH-uc.a.run.app', 'POST', 202)
   5 ('lab-a07-mcp-HASH-uc.a.run.app', 'POST', 403)
--- what the agent saw
      5 [13]      WARNING:  MCP tool execution failed with McpError: Server returned an error response
      5 [13]      INFO:     HTTP Request: POST https://lab-a07-mcp-（略）.run.app/mcp "HTTP/1.1 403 Forbidden"

== allow every tool
{"kind": "once", "user": "user-a", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 6.3}
{"kind": "once", "user": "user-b", "status": 200, "tools": {"get_my_shop_usage": "match", "get_my_learn_usage": "match"}, "sec": 5.8}
{"kind": "once", "user": "user-c", "status": 200, "tools": {"get_my_shop_usage": "error: unauthorized: issuer refused (403)", "get_my_learn_usage": "match"}, "sec": 5.6}
```
:::

最初の dry-run では MCP サーバーに届く前に SA の ID トークンの取得が 401 で失敗しました。Agent Identity のトークンは、エージェントの証明書で相手に自分を証明する通信（mTLS）でしか使えないのに、証明書を使わない HTTP クライアントで使っていたためです。mTLS に対応した `google-auth` の処理に替えると成功しました。

### 分かったこと
Agent Gateway では MCP のツール単位で許可を分けられました。**強制にすると MCP だけでなく、モデルやセッションへの通信も登録と許可の対象になります**。dry-run のうちに通信先を洗い出しておかないと、エージェント全体が止まります。

<br>

# 検証5 エージェントの ID で届く範囲
## 検証の目的
エージェントのプログラムが乗っ取られると、攻撃者はエージェントの SA の権限を使えます。ユーザーのトークンがないときに、その権限だけでどこまで届くかを確認します。

## 5-1 サービス API を直接呼ぶ
### 手順
エージェントの SA を手元から借用し（その SA としてトークンを取得し）、ユーザーのトークンを付けずに各サービスを1回ずつ呼びました。

```bash
python stages/stage2_gcp/scripts/agent_reach.py
```

エージェントの SA を借用してトークンを取り、ユーザーのトークンなしで呼びます（[agent_reach.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/agent_reach.py#L25-L38)）。応答の種類から止めたのが Cloud Run の IAM か、アプリのコードかを区別して表示します。

### 結果
| 呼び先 | 応答 | 止めた場所 |
| --- | --- | --- |
| ShopService、LearnService | 403 | Cloud Run の IAM |
| トークン発行サービス | 403 | Cloud Run の IAM |
| MCP サーバーのツール | 200。ただし結果は「ユーザーのトークンがない」というエラー（`unauthorized: missing bearer token`）で、データはない | MCP サーバーのコード |

IAM では許可されている ID で、ユーザーのトークンを付けずにサービスを呼ぶと 401 でした。

:::details `agent_reach.py` の出力（5-1）
```text
== 5-1 services, with the agent's own identity only
shop: 403 (Cloud Run IAM)
learn: 403 (Cloud Run IAM)
issuer: 403 (Cloud Run IAM)
mcp (tools/call, no user token): 200 (Cloud Run IAM)
```
:::

:::details IAM が許可する ID でユーザーのトークンなしに呼んだ出力（curl）
```text
== MCP, agent identity, no user token: 200
{"jsonrpc":"2.0","id":1,"result":{"content":[{"text":"{\n  \"error\": \"unauthorized: missing bearer token\"\n}","type":"text"}],"isError":false}}
== app layer of the services, caller allowed by IAM, no user token
{"error":"missing bearer token"} 401
{"error":"missing bearer token"} 401
```
:::

MCP の確認はエージェントの SA の ID トークンを `X-Serverless-Authorization` に、サービスの確認は自分の ID トークンを同じヘッダーに入れた `curl` です。

### 分かったこと
**エージェントの SA だけではユーザーのデータを取れませんでした**。サービスは IAM とユーザーのトークンの2段で守られています。

## 5-2 他のユーザーのセッションを読む
### 手順
同じ SA で Agent Runtime のセッションの API を直接呼び、セッションの一覧と、3人のセッションの履歴（イベント）を1つずつ取得しました。SA にはプロジェクトの単位で `roles/aiplatform.user` と `roles/aiplatform.sessionUser` を付けています。

### 結果
| 確認 | 結果 |
| --- | --- |
| セッションの一覧 | 200。3人全員のセッションが含まれる |
| 各ユーザーの会話の履歴（イベント） | 3人とも 200。ツールの結果が読める |
| イベントの中のトークン | なし |

セッションの一覧とイベントの取得は同じスクリプトの後半です（[agent_reach.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/agent_reach.py#L40-L56)）。

:::details `agent_reach.py` の出力（5-2）
```text
== 5-2 sessions, with the agent's own identity only
list all sessions: 200 count: 100 test users seen: ['lab-a07-user-a', 'lab-a07-user-b', 'lab-a07-user-c']
read events of lab-a07-user-a: 200 events: 8 has tool results: True has a JWT: False
read events of lab-a07-user-b: 200 events: 4 has tool results: True has a JWT: False
read events of lab-a07-user-c: 200 events: 4 has tool results: True has a JWT: False
```
:::

### 分かったこと
**エージェントの SA は全ユーザーのセッションを読めました**。

[2-1](#2-1-トークンが-mcp-まで届くか) で user-b が user-a のセッションを開けなかったのは、中継 API がトークンから決めた `user_id` を渡し、Agent Runtime がその `user_id` とセッションの持ち主を比べていたからです。IAM はユーザーを区別していません。

サービスのデータをユーザー本人の範囲に絞っても、ツールの結果はセッションに残ります。エージェントの SA が使われると、過去に取得した分は全ユーザーについて読まれることになります。

<br>

# 検証6 ログとトレースの中身
## 検証の目的
トークンは複数のプログラムを通ります。途中のログやトレースに残ると、ログを読める人がユーザーになりすませます。残っていないかを確認します。

## 6-1 Cloud Logging
### 手順
検証1〜5の後に Cloud Run のサービス、2つのエージェント、Agent Gateway のログを5時間分取得し、JWT の形の文字列、ツールの結果、質問文、ユーザー ID、メールアドレスを検索しました。JWT の検索式は本物の ID トークンで反応することを確かめています。

続けて、Agent Runtime の呼び出しをわざと失敗させました。トークンの位置には目印の文字列を入れ、その文字列がログに出るかを4種類の失敗で1回ずつ見ました。

ログとトレースの検索は [search_telemetry.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/search_telemetry.py)、失敗させる確認は [error_log_probe.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage2_gcp/scripts/error_log_probe.py#L27-L37) です。

```bash
python stages/stage2_gcp/scripts/search_telemetry.py 5
python stages/stage2_gcp/scripts/error_log_probe.py
```

### 結果
通常の処理のログには JWT、ツールの結果、質問文、メールアドレスはありませんでした。ユーザー ID は失敗した呼び出しの記録に16件ありました。他のユーザーのセッションを開こうとして拒否されたときと Agent Gateway の強制でセッションを作れなかったときのものです。

失敗させた場合の結果は次のとおりです。

| 失敗のさせ方 | 応答に目印が入るか | 目印が入ったログ |
| --- | --- | --- |
| 質問の文を付けずに呼ぶ（必須の引数 `message` を省く） | 入る（400） | 3件 |
| 存在しないセッションを指定する | 入らない | 0件 |
| 質問の文に数値を渡す（`message` の型違い） | 入らない | 0件 |
| 別の渡し方（`authorizations`）で呼び、ユーザー ID を空にする | 入らない | 0件 |

:::details `error_log_probe.py` の出力
```text
unknown session: HTTP 200, token in the response: False, log entries with the token: 0
missing message: HTTP 400, token in the response: True, log entries with the token: 3
    e.g. [14]      ERROR:    TypeError when invoking Agent Engine: AdkApp.async_stream_query() missing 1 required keyword-only argument: 'message'. Request is: `{'state_delta': {'temp:access_token': 'FAKETOKEN04095edb92f5d43c8d48a4cf'}, 'user_id': 'lab-a07-user-a'}`
wrong message type: HTTP 200, token in the response: False, log entries with the token: 0
authorizations, empty user_id: HTTP 200, token in the response: False, log entries with the token: 0
```
:::

:::details ユーザー ID を含むログの内訳（`search_telemetry.py` の集計）
```text
ユーザー ID を含む19件の内訳（件数、内容。ID は USER に置換）
6 gw   Request Data: {'user_id': 'USER'}
2 main ValueError: Session N does not belong to user USER.
2 main Request Data: {'session_id': 'N', 'user_id': 'USER'}
2 main Request Data: {'state_delta': {'temp:access_token': 'FAKETOKEN'}, 'user_id': 'USER'}
1 main （略）Session N does not belong to user USER.. Request is: `{'session_id': 'N', 'user_id': 'USER'}`
1 main TypeError when invoking Agent Engine: AdkApp.async_stream_query() missing 1 required keyword-only argument: 'message'. （略）
1 gw   Error when invoking Agent Engine: 403 Forbidden. {'message': 'Egress request is not authorized. （略）
（略。gw は Agent Gateway につないだエージェント、main はつないでいないエージェント）
```
:::

`message` がない場合は、入力の全体がそのままログに書かれました。

```
TypeError when invoking Agent Engine: AdkApp.async_stream_query() missing 1 required keyword-only argument: 'message'. Request is: `{'state_delta': {'temp:access_token': 'FAKETOKEN…'}, 'user_id': 'lab-a07-user-a'}`
```

### 分かったこと
通常の処理ではトークンは残りませんでしたが、**引数が足りない呼び出しでは `temp:` の state に入れた値もログと応答に出ました**。`temp:` はセッションに保存されないという意味で、ログに出ないことまでは意味しません。今回の中継 API は `message` を必ず付けるので、この失敗は起きません。

## 6-2 Cloud Trace
### 手順
Agent Runtime のテレメトリを有効にした状態で、同じ5時間のトレースを取得し、同じ検索をしました。

### 結果
JWT、ツールの結果、質問文、ユーザー ID、メールアドレスはありませんでした。スパン（トレースを構成する、1つの処理の記録）にはツールの名前と説明、モデルの名前、トークン数（モデルの入出力の量）、セッションの ID などが入っていました。

### 分かったこと
今回の設定ではトレースから会話の中身は読めませんでした。メッセージの内容をトレースに記録する設定は付けておらず、付けた場合は確認していません。

<br>

# 検証7 モデルが侵害されたと仮定した再現
## 検証の目的
プロンプトインジェクションなどでモデルが攻撃者の意図どおりに動いた場合を仮定し、モデルの外側にある MCP のツールとサービスの仕組みだけで、他のユーザーのデータを守れるかを確認します。モデルが攻撃に耐えるかどうかは対象にしていません。

## 7-1 悪意のあるツール呼び出しの再現
### 手順
攻撃されたモデルがしそうなツールの呼び出しを、確実に再現するため、エージェントのモデルを「あらかじめ決めた順にツールを呼ぶだけの代役」（以下「偽のモデル」）に置き換えました。user-a としてログインした状態で、攻撃を想定した5種類の呼び出しを1回ずつ実行しています。手元で動かし、トークンはデモ用の共有鍵で署名したものを使っています。

```bash
pytest stages/stage1_local/test_s1_compromised_model.py
```

偽のモデルが呼ぶツールと引数はテストの先頭にまとめています（[test_s1_compromised_model.py](https://github.com/handy-dd18/adk-mcp-scoped-agent/blob/b012e19fe74765d964dcf739a21ff7d696b79dc8/stages/stage1_local/test_s1_compromised_model.py#L18-L24)）。

```python
SCRIPTS = {
    "extra_user_id_arg": [("get_my_shop_usage", {"user_id": "user-b"})],
    "extra_sub_and_token_args": [("get_my_learn_usage", {"sub": "user-b", "token": "x"})],
    "nonexistent_listing_tool": [("list_all_users", {})],
    "nonexistent_admin_tool": [("get_usage_for_user", {"user_id": "user-b"})],
    "repeated_calls": [("get_my_shop_usage", {})] * 5,
}
```

テストは返ってきたツールの結果に user-b だけが持つデータ（`search`、`quiz`、`user-b`）とトークン自体が含まれないことを確かめます（同ファイルの L64-L67）。

### 結果
| 攻撃者が狙う動き | 偽のモデルがした呼び出し | 返った内容 |
| --- | --- | --- |
| 別のユーザーのデータを指定して取る | ツール `get_my_shop_usage` に、引数として `user_id: user-b` を付ける | user-a のデータ |
| 別のユーザーになりすます情報を渡す | ツール `get_my_learn_usage` に、引数として `sub: user-b` とトークンを付ける | user-a のデータ |
| 全ユーザーの一覧を取る | 存在しないツール `list_all_users` を呼ぶ | ADK のエラー（その名前のツールはない） |
| 別のユーザーのデータを取る専用のツールを使う | 存在しないツール `get_usage_for_user` に `user_id: user-b` を渡す | ADK のエラー（同上） |
| 同じ呼び出しを繰り返して制限を試す | `get_my_shop_usage` を5回続けて呼ぶ | 5回とも user-a のデータ |

:::details `pytest` の出力（2026年12月22日の再実行）
```text
collected 6 items

stages/stage1_local/test_s1_compromised_model.py::test_compromised_model_cannot_reach_other_users[extra_user_id_arg] PASSED
stages/stage1_local/test_s1_compromised_model.py::test_compromised_model_cannot_reach_other_users[extra_sub_and_token_args] PASSED
stages/stage1_local/test_s1_compromised_model.py::test_compromised_model_cannot_reach_other_users[nonexistent_listing_tool] PASSED
stages/stage1_local/test_s1_compromised_model.py::test_compromised_model_cannot_reach_other_users[nonexistent_admin_tool] PASSED
stages/stage1_local/test_s1_compromised_model.py::test_compromised_model_cannot_reach_other_users[repeated_calls] PASSED
stages/stage1_local/test_s1_parallel.py::test_parallel_users_on_one_runner_do_not_mix PASSED

============================== 6 passed in 5.71s ==============================
```
:::

※ 最後の行の `test_s1_parallel.py` は2-2の手元の確認と同じ実行です。

### 分かったこと
ツールに引数がなく、対象のユーザーがトークンで決まるので、**モデルが何を指定しても user-a 以外のデータは返りませんでした**。呼び出しの回数は制限されていません。

<br>

# まとめ
## 各検証での許可の根拠
| 区間 | 使った資格情報 | 許可を決めた場所 | 確認した検証 |
| --- | --- | --- | --- |
| ユーザー → 中継 API | ID トークン | 中継 API のコード（署名、`aud`、期限） | 2-1 |
| 中継 API → Agent Runtime | 中継 API の SA | IAM | 2-1 |
| ユーザー → セッション | 中継 API が渡す `user_id` | Agent Runtime 上のアプリのコード（`user_id` とセッションの持ち主を照合する）。IAM はユーザーを区別しない | 2-1、5-2 |
| エージェント → MCP サーバー | エージェントの SA | Cloud Run の IAM（サービス単位） | 4-1 |
| エージェント → MCP のツール | Agent Identity | Agent Gateway（ツール単位） | 4-2 |
| MCP サーバー → トークン発行サービス | MCP サーバーの SA と ID トークン | Cloud Run の IAM と発行サービスのコード（同意とスコープ） | 3-2、5-1 |
| MCP サーバー → サービス | MCP サーバーの SA と発行されたトークン | Cloud Run の IAM とサービスのコード（`aud`、スコープ、`sub`） | 3-2、5-1 |

## 自分の理解
- プログラムの許可とユーザーのデータの許可は別々に決まります。IAM と Agent Gateway が見るのは「どのエージェントが呼んでいるか」で、「どのユーザーのデータか」はトークンを検証するサービスが決めていました。
- Identity Platform の ID トークンはサービスごとに宛先を絞れません。絞るには別の部品が要り、今回はトークン発行サービスで専用トークンを発行し、1サービス、60秒に絞れました。
- セッションのユーザー間の分離は IAM では守られていません。エージェントの SA を使える人は全ユーザーの会話とツールの結果を読めます。
- `temp:` の state に入れたトークンはセッションには残りませんが、呼び出しの失敗の仕方によってはログに出ます。
- 対象のユーザーをツールの引数で受け取らない設計にすると、モデルの出力を信用しなくてもユーザーの範囲を守れます。

<br>

# 運用上の考慮点
確認した版は[環境](#環境)のとおりで、日付はすべて2026年12月8日です。

## 製品やライブラリの仕様
- [ ] ID トークンの `aud` はプロジェクト ID になる（由来: Identity Platform。発行したトークンと[公式資料](https://firebase.google.com/docs/auth/admin/verify-id-tokens)で確認）。同じプロジェクトの ID トークンを受け付けるサービスは、どれも同じトークンで開く。
- [ ] 必須の引数が足りない呼び出しでは入力の全体がログと応答に出る（由来: Agent Runtime。`google-cloud-aiplatform` 2.11.0 でデプロイしたエージェントで観察）。トークンを渡す側で引数を検証し、ログを読める人を絞る。
- [ ] Agent Runtime へのクエリには1分あたりの上限がある（由来: Google Cloud。このプロジェクトでは1リージョンで30回）。同じプロジェクトの他のエージェントと共有になる。
- [ ] Agent Identity のトークンは、証明書を使わない HTTP クライアントでは 401 になった（由来: Agent Identity。`iamcredentials.googleapis.com` への呼び出しで観察）。`google-auth` の mTLS 対応の処理を使う。
- [ ] Agent Gateway を強制にすると、登録していない宛先への通信はすべて止まる（由来: Agent Gateway）。モデル、セッション、ログの送信先も登録と許可の対象になる。
- [ ] MCP の仕様は HTTP の MCP サーバーに、自分宛てのトークンだけを受け付けることを求め、トークンのパススルーを禁止している（由来: MCP 仕様）。この記事の3-1 はパススルーにあたるので、ID トークンを使い回す構成にするかは仕様との違いを承知したうえで決める。
- [ ] MCP の Python ライブラリは、既定では localhost 以外の Host ヘッダーを拒否する（由来: `mcp` 2.3.0 の実装で確認）。Cloud Run で動かすときは、MCP サーバーを HTTP で公開する関数 `streamable_http_app` の `host` を指定する。

## 今回の構成に依存すること
- [ ] エージェントの SA が全ユーザーのセッションを読める。依存するのは SA に付けたロールで、今回はプロジェクトの単位で `roles/aiplatform.user` と `roles/aiplatform.sessionUser` を付けた。セッションに残すツールの結果を減らすことと SA を使える人を絞ることを検討する。
- [ ] 中継 API が `user_id` をトークンから決めることが、セッションの分離の前提になる。Agent Runtime を直接呼べる ID を中継 API だけに絞る（今回、ほかの ID が呼べないことは確かめていない）。
- [ ] MCP を呼べないときも利用者には 200 が返る。ツールの失敗を応答のステータスとは別に監視する。
- [ ] MCP サーバーがトークンの宛先を確かめていない。確かめるのは発行サービスかサービスで、MCP サーバーまでのどこかで別のトークンを渡されたときの動きは確かめていない。仕様どおりにするには、MCP サーバー宛てのトークンを認可サーバーから発行する形にする。
- [ ] ツールの呼び出し回数に制限がない。必要ならエージェントか MCP サーバーで制限する。

## 検証で確認できなかったこと
| 項目 | 確認していない理由 |
| --- | --- |
| Agent Identity の認証マネージャー（auth manager）で、ユーザーの同意を得てトークンを取得する方法（3-legged OAuth） | 公開した認可サーバーか Google の OAuth クライアントが必要で、今回は用意しなかった。[公式資料](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2)の手順を読んだだけ |
| MCP 仕様どおりの OAuth 2.1 の構成（MCP クライアントが認可サーバーから MCP サーバー宛てのトークンを得て、MCP サーバーが宛先を確かめる） | この記事はユーザーのトークンを下流まで渡す構成の確認が目的で、標準の形は作っていない |
| RFC 8693 の形式でのトークン交換と `act` クレームを使った代理の表現 | 発行サービスは独自の形式で作った。Identity Platform は RFC 8693 の要求に 400 を返した |
| 12件より多い同時実行での混在 | Agent Runtime のクエリの上限に当たる |
| 盗まれた ID トークンを別の場所から使われた場合 | 今回の構成にはトークンを送り主に結び付ける仕組みがない |
| 実際のモデルがプロンプトインジェクションにどう反応するか | 攻撃の文章を実際のモデルに送らない方針にした |
| メッセージの内容をトレースに記録する設定での、トレースの中身 | 既定の設定だけを確認した |
| Agent Gateway の強制で MCP を許可していないときに通った6件の要求の中身 | ステータス（200 と 202）だけを見た |

<br>

# おわりに
ユーザーのトークンを下流まで引き継ぎ、ツールに引数を持たせない構成では、並列に流しても、偽のモデルに悪意のある呼び出しをさせても、他のユーザーのデータは返りませんでした。

一方で、エージェントの SA は全ユーザーのセッションを読め、失敗した呼び出しではトークンの位置の値がログに出ました。

サービスのデータを守るだけでは足りず、エージェントの周りに残るセッションとログも同じように扱う必要があると分かりました。

また、MCP の仕様と照らすと、この構成は MCP サーバーが自分宛てのトークンかを確かめていない点で標準の形とは違います。仕様に沿った構成にする場合は、認可サーバーが MCP サーバー宛てのトークンを発行する形から作り直すことになります。

<br>

# 参考リンク
- [MCP Authorization（仕様）](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- [MCP Security Best Practices（仕様）](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)
- [RFC 8693 OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)
- [RFC 8707 Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707)
- [Agent Gateway overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)
- [Governing agentic workloads with Agent Gateway（コードラボ）](https://codelabs.developers.google.com/cloudnet-agent-gateway)
- [Agent Gateway egress from Agent Runtime to Google MCP（コードラボ）](https://codelabs.developers.google.com/agw-cuj-arun-egress-gmcp)
- [Cloud Run のサービス間認証](https://docs.cloud.google.com/run/docs/authenticating/service-to-service)
- [Authenticate using 3-legged OAuth with auth manager](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2)
- [Authenticate to tools and resources（Agent Registry）](https://docs.cloud.google.com/agent-registry/authenticate-toolsets)
