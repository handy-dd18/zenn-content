---
title: "ADKのマルチエージェントの権限分離とトレースについて実行して確認する"
emoji: "🔐"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud", "adk", "iam", "cloudtrace", "ai"]
published: false
---
# はじめに
本記事は、Agent Development Kit（ADK）でマルチエージェントを作って学ぶ中で、権限をエージェント単位に分ける方法と、1つの問い合わせが複数のエージェントを通る様子を Cloud Trace で追う方法を、動かして確認する記録です。

ローカルで確認できる部分（トレースが A2A のプロセスをまたいでつながるか）は確認しました。クラウドでは、権限の剥奪（HTTP 403）と、1 つのエージェントが Cloud Trace に出ることを、API で確認しました。コンソールの画面の確認（Cloud Trace、Agent Gateway）は未完了です。複数のエージェントを通る 1 本のトレースと、権限の剥奪が利用者の応答にどう現れるかも未確認です。状況は下の「確認すること」の「状況」列に区別して書いています。検証に使ったコードと予測は [GitHub のリポジトリ](https://github.com/handy-dd18/gcp-multi-agent-lab) にあります。

本記事は ADK と Google Cloud でマルチエージェントを作りながら仕組みを理解していくシリーズの4本目です。

1. 状態の置き場所
2. 専門エージェントの分割単位
3. 障害注入
4. 権限の分離とトレース（本記事）
5. RAG と元の文書の更新

<br>

# 結論
ローカルの確認で分かったことだけを書きます。クラウドの確認が終わったら、ここに足します。

- ADK と a2a-sdk の既定の計装だけでは、orchestrator と専門エージェントのスパンは別々のトレースになりました。1 つの問い合わせを 1 本のトレースで追うには、呼び出し側の HTTP クライアントと受け側のサーバーに、トレースの文脈（`traceparent`）を渡す計装を足す必要がありました。
- 計装を足すと、3 つのプロセスにまたがる 1 本のトレースになり、orchestrator の `execute_tool` から専門エージェントの `invoke_agent` まで、親子の関係でつながりました。

<br>

# 前提知識
## 2本目の結果から引き継ぐこと
2本目でローカルで動かしたところ、利用者の `user_id` は既定では A2A を越えて専門エージェントに伝わらないことを確認しました。メタデータで伝える方法は呼び出し元の申告です。サーバーに届くのが認証済みのオーケストレーターだけという前提でのみ、安全です。

この前提を成り立たせる仕組みが本記事の対象です。具体的には呼び出し元の認証とエージェント単位の権限です。

<br>

# 検証の準備
## トレースの確認に使った構成
orchestrator、policy_agent、status_agent を、A2A でつないだ 3 つの別プロセスとして起動しました。モデルはスタブです。問い合わせは、規程と申請状況を組み合わせて尋ねるもの（本シリーズの UC-3）を 1 回送りました。各プロセスは、終わったスパンを自分のファイルに書き出します。実行後に、全プロセスのスパンを `trace_id` でまとめ、1 本のトレースに何個のサービスが入っているかを数えました。

トレースの文脈を渡す計装は、環境変数 `TRACE_PROPAGATION` で切り替えます。`true` のとき、呼び出し側の httpx（A2A クライアントが使う HTTP クライアント）に `traceparent` を付ける計装と、受け側の Starlette にそれを取り出す計装を有効にします。予測は、実行の前に [コミットしました](https://github.com/handy-dd18/gcp-multi-agent-lab/blob/4cbe8c2/articles/04-permissions-tracing/predictions/trace.yaml)。

<br>

# 検証：1 つの問い合わせは、1 本のトレースで追えるか（ローカル）
## 既定の計装では、プロセスごとに別のトレースになる
`TRACE_PROPAGATION` を付けずに実行すると、トレースは 6 本できました。orchestrator、policy_agent、status_agent の 3 つのサービスが、それぞれ自分のトレースを持っています。主な 3 本のスパン数は 102、76、76 で、どれもサービスは 1 つだけでした。残りの 3 本は 1 スパンずつで、これも別トレースです。

事前の予測は「別のトレースになる」で、確信度は低としていました。a2a-sdk や ADK がトレースの文脈を渡している可能性を排除できなかったためです。結果は予測のとおりでした。

## 計装を足すと、3 つのサービスにまたがる 1 本になる
`TRACE_PROPAGATION=true` で同じ問い合わせを送ると、orchestrator、policy_agent、status_agent の 3 つを含む 1 本のトレースができました。スパンは 305 個で、根は 1 つ、親が同じトレースの中に見つからないスパンはありませんでした。ほかに、各 4 スパンの小さなトレースが 4 本できています。何の呼び出しか（エージェントカードの取得など）は確認していません。

| 条件 | トレース数 | 3 サービスを含むトレース |
| --- | --- | --- |
| 計装なし | 6 | なし |
| `TRACE_PROPAGATION=true` | 5 | 1 本（305 スパン） |

## 親子の関係は、プロセスをまたいでつながる
1 本にまとまったトレースで、policy_agent 側の `invoke_agent policy_agent` から根までの親をたどりました。status_agent も同じ形です。

```text
orchestrator: invoke_agent orchestrator
  > execute_tool policy_agent
  > invoke_workflow policy_agent > invoke_agent policy_agent
  > POST（httpx のクライアントスパン）
  > policy_agent: POST /（Starlette のサーバースパン）
  > invoke_workflow policy_agent > invoke_agent policy_agent
```

orchestrator が専門エージェントを `AgentTool` で包んで呼ぶため、`execute_tool policy_agent` のスパンの下に呼び出し側の `invoke_agent` があります。その下の HTTP の POST を境に、サービスが policy_agent に変わります。サービスの区別は、各プロセスのリソース属性 `service.name` にエージェント名を入れて行いました。

## ここまでで確認していないこと
次の 2 点は、クラウドでしか確認できません。

- Agent Runtime 上でも、同じ計装で 1 本になるか。ADK のコードには、Agent Runtime が `Google-Agent-Engine-Traceparent` という独自のヘッダーでトレースの文脈を渡す記述があります。ローカルの結果が、そのまま当てはまるとは限りません。
- Cloud Trace の画面で、サービス名の区別とスパンの親子関係がどう見えるか。

<br>

# 検証：Agent Runtime 上のエージェントは Cloud Trace に出るか（クラウド、1 エージェント）
## デプロイ時に環境変数を付けるまで、トレースは出なかった
`sample_agent` を Agent Runtime にカスタムコンテナとしてデプロイし、専用のサービスアカウントで動かしました。最初のデプロイでは、問い合わせが成功（HTTP 200）しても、Cloud Trace にトレースは 0 本でした。公式ドキュメントに従い、デプロイ時の環境変数 `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true` を付けて更新すると、トレースが出ました。この変数は、予約された接頭辞（`GOOGLE_CLOUD_AGENT_ENGINE`）を持つため、このリポジトリのデプロイ用の設定は通常、拒否します。そこで、ドキュメントが指定するこの 1 つだけを、別の設定項目 `RUNTIME_ENABLE_TELEMETRY` から付けられるようにしました。

## 1 回の問い合わせが、1 本のトレースになる
同じ問い合わせを 2 回送ると、Cloud Trace API の一覧に、それぞれ 8 スパンのトレースが 1 本ずつ出ました。スパンには `POST /api/stream_reasoning_engine`、`invoke_workflow`、`invoke_agent`、`generate_content`、`execute_tool` が含まれます。セッション作成の呼び出し（`POST /api/reasoning_engine`）は、3 スパンの別のトレースでした。

ここで確認できたのは 1 つのエージェントの中だけです。複数のエージェントを Agent Runtime に出した場合に 1 本になるかは、未確認です。また、確認は Cloud Trace API の一覧で行い、コンソールの画面は見ていません。

<br>

# 検証：ロールを外すと、どう失敗するか（クラウド）
## 構成
エージェントごとにサービスアカウント（SA）を作り、必要最小限のロールだけを付けました。`roles/aiplatform.user` には、モデルの呼び出し（`aiplatform.endpoints.predict`）と、別のエージェントの呼び出し（`aiplatform.reasoningEngines.query`）の両方が入っています（`gcloud iam roles describe` で確認）。専門エージェントに付けると、他のエージェントを呼べてしまうので、この 2 つをカスタムロールに分けました。Terraform の plan は、SA 3、カスタムロール 3、ロールの付与 17 の、23 リソースの追加でした。

orchestrator をクラウドで動かす手順はまだないので、`sample_agent` を専門エージェント役としてデプロイし、orchestrator の SA を借用して手元から呼びました（SA の借用には `serviceAccountTokenCreator` が要ります）。そのため、ここで見たのは IAM の失敗の形です。ユーザーに返る応答がどう分類されるかは、見ていません。

## 外すと、HTTP 403 になる
orchestrator の SA から、別エージェントの呼び出しを許す `agent_invoker`（`aiplatform.reasoningEngines.query` を含む）を外しました。外す前の呼び出しは HTTP 200 で、外した後は HTTP 403（`PERMISSION_DENIED`）になりました。本文は「Permission 'aiplatform.reasoningEngines.query' denied on resource …（or it may not exist）」で、足りない権限の名前が示されます。末尾の「or it may not exist」から、権限がない場合と、エージェントが存在しない場合は、このメッセージだけでは区別できません。

## 反映には、1 分から 2 分かかる
外す `apply` が完了してから最初の 403 までは、1 回目が約 59 秒、2 回目が約 51 秒でした。それまでの呼び出しは成功し続けています。戻す `apply` の完了から最初の 200 までは、2 回目で約 106 秒でした（1 回目は確認の開始が遅れ、測れていません）。ロールを外した直後は、権限が残っているように見える時間があります。

## トレースのロールを外すと、応答は成功し、トレースだけが失われる
ランタイムの SA から `cloudtrace.agent` を外して 3 回呼ぶと、3 回とも HTTP 200 で応答し、その間のトレースは 0 本でした。ロールを戻して 3 回呼ぶと、6 本のトレースが出ました（問い合わせ 3 回分と、セッション作成 3 回分と推測しています）。トレースの送信に失敗しても、利用者に見えるエラーにはならないので、気付きにくい障害になります。

<br>

# 確認すること
| 確認すること | 方法 | 状況 |
| --- | --- | --- |
| エージェントごとに専用のサービスアカウントを持たせ、必要最小限のロールだけを付与できるか | Terraform でエージェント単位に分ける | SA とロールの作成、`aiplatform.user` の分割を実施（IAM のみ。orchestrator のクラウド上での動作は未確認） |
| ロールを外したとき、どう失敗するか（呼び出し権限の剥奪） | 予測を先に書いてから、ロールを外す | 実施（HTTP 403、反映に約 1〜2 分）。ユーザーへの応答の分類は未確認 |
| 1つの問い合わせが複数のエージェントを通っても、1本のトレースで追えるか | OpenTelemetry で Cloud Trace に送る | ローカルのスパンの確認は実施。Cloud Trace は 1 エージェントのみ実施（API の一覧。画面は未確認） |
| Agent Gateway が、このプロジェクトで使えるか | コンソールと公式ドキュメントで確認する | ドキュメントの一部のみ確認。コンソールは未実施 |

クラウドの確認は作成の前に料金を確認し、確認後に削除します。
