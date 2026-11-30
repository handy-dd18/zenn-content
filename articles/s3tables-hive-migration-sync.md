---
title: "S3 TablesのHive→Iceberg移行：Syncはファイルの追加・削除・上書きをどう扱うか"
emoji: "🔄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
<!--
公開前の確認
- シリーズの他の記事のURLは公開後に差し込む
- 「追加を繰り返した場合のレポート」で使った benchmark.py は、3本目の公開時にリポジトリへ追加する
-->

# はじめに
Amazon S3 Tables で、AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）が提供されました。

https://aws.amazon.com/jp/blogs/news/amazon-s3-tables-now-offer-managed-migration-of-apache-hive-tables-to-apache-iceberg/

移行中も移行元のテーブルは読み書きできます。そのため、移行を始めた後に移行元で増えたり変わったりしたデータを、移行先に反映してから切り替える必要があります。この差分の反映に使うのが Sync です。

移行は、大まかに次の流れで実施します。

1. Start で移行先テーブルを作成し、データをコピーします。
2. Sync で前回以降の変更分をコピーします（任意で、何回でも実行できます）。
3. Complete で移行先を読み書きできる状態にします（取り消しはできません）。

追加の Sync と、Complete 前後の書き込みは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でも確認されています。

Hive テーブルを使うバッチには、ファイルを追加するだけでなく、削除して書き直したり、同じキーに上書きしたりするものもあります。本記事では、次の2点を確認します。

- 移行元でファイルを追加・削除・上書きした場合に、Sync の結果と移行先のデータファイルがどうなるか
- Complete の前後で、移行先への書き込みと Sync がどう変わるか

本記事は、マネージド移行の検証を3つに分けたシリーズの2本目です。

1. 不整合ファイルの計画レビューと移行ポリシー
2. Sync による差分の追従と切り替え（本記事）
3. 移行前後のクエリ性能とコンパクション

<br>

# 結論
500行のファイル60個を3パーティションに置いたテーブルで、移行元を変更して Sync した結果は次のとおりです。

| 移行元の操作 | Sync の結果 | Start で作られた移行先の3ファイル | オブジェクト移行レポートの行数 |
| --- | --- | --- | --- |
| ファイルを1つ追加 | 成功 | 変化なし（追加分のファイルが1つ増えた） | 1 |
| ファイルを1つ削除 | 成功 | **3ファイルとも書き直された** | 59 |
| 同じキーに同じ内容で上書き | 失敗（再実行しても失敗） | 変化なし | 出力なし |
| 上書きしたファイルを削除し、別のキーに作り直す | 成功 | **3ファイルとも書き直された** | 59 |

- 内容、サイズ、ETag が同じでも、同じキーへの上書きは Sync の失敗になりました
- 削除と作り直しでは、変更していないパーティションのデータファイルも書き直されました
- 別の構成で追加の Sync を繰り返したところ、レポートには過去に追加したファイルも載りましたが、移行先に書き込まれたのは毎回1ファイルでした
- Complete の前は移行先への `INSERT` が失敗し、後は成功しました。Complete の後の Sync は拒否されました

<br>

# 前提知識
## Sync の仕様
ドキュメントでは、Sync は次のように説明されています。

- 前回の Start / Sync 以降に変わったオブジェクトとパーティションだけをコピーする
- 移行元で削除されたオブジェクトのデータは、移行先からも削除する
- 前回の Start / Sync 以降に上書きされたオブジェクトは、内容が同じでも失敗する（バージョニングを有効にしたバケットでも同じ）

移行先は Complete まで読み取り専用です。Complete は取り消せず、実行後は Sync もできません。

料金は、初回の移行は無料です。Sync は、移行ごとに最初の500回（開始から3か月以内）が無料です。移行先のストレージとリクエストには、S3 Tables の料金がかかります。

## 移行レポートと統計値
Start と Sync は、移行元の確認を行う `planning` と、データを変換してコミットする `migrating` の順に進みます。結果は、指定したバケットにレポートとして出力されます。本記事では、次の2つを使います。

| レポート | 出力されるタイミング | ドキュメントの説明 |
| --- | --- | --- |
| オブジェクト互換性レポート | `planning` の終了時 | 確認した移行元のファイルと、移行を妨げる問題 |
| オブジェクト移行レポート（object migration report） | 移行の終了時（`planning` で失敗した場合は出力されない） | 移行ジョブが処理を試みたファイルと、その結果 |

移行の状態は `GetTableMigration` という API で取得します。レスポンスには、移行できたファイル数（`objectsMigrated`）などの統計値が含まれます。

## 移行先のデータファイルの確認
Iceberg テーブルには、テーブルの内部情報を参照できるメタデータテーブルがあります。本記事では、次の2つを Athena で参照します。

- `$files`：現在のテーブルを構成するデータファイルの一覧。ファイル名、件数、サイズが分かる
- `$snapshots`：コミットの履歴。各コミットで追加されたファイル数や件数が分かる

<br>

# 検証の準備
## 検証の全体像
このシリーズでは、移行の流れに沿って次の内容を確認します。本記事の範囲は、Sync と Complete です。

| 対象 | 確認する内容 | 記事 |
| --- | --- | --- |
| Start | 不整合ファイルの計画レビューでの検知と、移行ポリシーごとの移行結果 | 1本目 |
| Sync | ファイルの追加・削除・上書きの扱いと、失敗からの復旧 | 2本目（本記事） |
| Complete | 移行先への切り替え | 2本目（本記事） |
| 移行の前後と Complete の後 | クエリ性能と、自動コンパクション | 3本目 |

## 検証環境
検証環境は1本目の記事と同じです。コードは GitHub で公開していて、環境の作成手順は README に記載しています。

https://github.com/handy-dd18/s3tables-hive-iceberg-migration

## スクリプトと引数
検証は、リポジトリの [`sync.py`](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L101-L104) に操作名を指定して実行します。引数は操作名の1つだけで、移行先の ARN や移行 ID は指定しません。バケット名や IAM ロールは Terraform の出力から、移行先テーブルの ARN はテーブル名から、スクリプトが取得します。

```bash
python3 sync.py <操作>
```

| `<操作>` | 実行する内容 |
| --- | --- |
| `setup` | テストデータを作成して移行元に配置する |
| `start` | Start を実行する |
| `sync` | Sync を実行する |
| `add` | 移行元にファイルを1つ追加する |
| `delete` | 移行元のファイルを1つ削除する |
| `overwrite` | 移行元のファイルを、同じ内容で同じキーに上書きする |
| `rename` | 上書きしたファイルを別のキーに作り直す |
| `compare` | 移行元と移行先を同じ SQL で集計する |
| `files` | 移行先のデータファイルの一覧を表示する |
| `list` | 移行の一覧を表示する |
| `insert` | 移行先に1行を `INSERT` する |
| `complete` | Complete を実行する |

## テストデータ
移行元の `orders` テーブルは `dt` でパーティションを分けます。最初に、3日分のパーティションに500行の Parquet ファイルを20個ずつ置きます（計60ファイル、30,000行）。ファイルは Snappy で圧縮します。

| パーティション | ファイル名 | `order_id` |
| --- | --- | --- |
| `dt=2026-11-01` | `part-000.parquet`〜`part-019.parquet` | 1〜10000 |
| `dt=2026-11-02` | `part-000.parquet`〜`part-019.parquet` | 10001〜20000 |
| `dt=2026-11-03` | `part-000.parquet`〜`part-019.parquet` | 20001〜30000 |
| `dt=2026-11-04`（検証1で追加） | `part-000.parquet` | 100001〜100500 |

`order_id` はファイル名の番号順に500件ずつ割り当てます。置き場所は `s3://hive-mig-src-<アカウントID>/hive/orders/` の下の、パーティションごとのフォルダです。

### 列構成
列は次のとおりで、すべてのファイルで同じです。`dt` はパーティション列で、値は Parquet ファイルには含めず、パスで表します。

| 列 | Glue テーブルの型 | Parquet ファイルの型 | 値 |
| --- | --- | --- | --- |
| `order_id` | `bigint` | INT64 | 上の表の範囲の連番 |
| `customer_id` | `int` | INT32 | 1〜10000 の乱数 |
| `amount` | `double` | DOUBLE | 100〜50000 の乱数（小数第2位まで） |
| `status` | `string` | STRING | `created`、`paid`、`shipped`、`cancelled` のいずれか |
| `ordered_at` | `timestamp` | TIMESTAMP（マイクロ秒、タイムゾーンなし） | `dt` の日の中の時刻 |
| `dt`（パーティション列） | `string` | なし | パーティションの日付 |

定義は、[列の型](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L8-L14)、[値の生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L17-L25)、[ファイルの生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L14-L21)、[Glue テーブル](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/terraform/glue.tf#L1-L51)を参照してください。

### テストデータの配置と Start

```bash
python3 sync.py setup
python3 sync.py start
```

`setup` は、次の処理を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L28-L32)）。

1. 上の表の61ファイルを手元に作成する（検証1で追加するファイルは、別の場所に置く）
2. 3日分の60ファイルを移行元バケットに[アップロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L50-L56)する
3. Athena で `MSCK REPAIR TABLE orders` を実行し、パーティションを登録する

`start` は、移行元と移行先のテーブル名を `orders` にして、`StartTableMigration` API を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L35-L36)、[リクエストの内容](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L151-L172)）。計画レビューでは止めず、移行ポリシーと移行先のスキーマは指定しません。その後は10秒ごとに状態を[確認](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L190-L203)し、終了したらレポートを手元の `results/reports/<migrationId>/` に[ダウンロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L206-L216)します。

Start は約1分45秒で成功し、60ファイルが移行されました。移行先のデータファイルは、10,000件のファイルが3つになりました。パーティションごとに1ファイルにまとめられています。

## 確認方法
各操作の後に、次の3点を確認します。

1. 移行元と移行先の集計が一致するか
2. 移行先のデータファイルがどう変わったか（`$files`）
3. オブジェクト移行レポートに何が載っているか

集計は `compare` で実行します。移行元と移行先の順に、同じ次の SQL を Athena で実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L71-L75)）。行の重複に気づけるように、`order_id` の種類数も数えます。移行先への SQL は、カタログ `s3tablescatalog/hive-mig-dest`、データベース `analytics` で実行します。

```bash
python3 sync.py compare
```

```sql
SELECT dt, count(*) AS cnt, count(DISTINCT order_id) AS ids, sum(amount) AS total
FROM orders
GROUP BY dt
ORDER BY dt;
```

移行先のデータファイルは、`files` で確認します。移行先で次の SQL を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L105-L108)）。

```bash
python3 sync.py files
```

```sql
SELECT file_path, record_count, file_size_in_bytes FROM "orders$files" ORDER BY file_path;
```

件数と種類数は、完全に一致することを確認します。`amount` は `double` のため、合計の末尾の数桁は、同じテーブルでも実行するたびに変わりました。足す順序の違いによるものと考え、末尾の差は不一致としていません。この方法では、合計がほとんど変わらないような小さな値の違いは見つけられません。

<br>

# 検証1 ファイルを追加する
## 手順
新しいパーティション `dt=2026-11-04` に500行のファイルを1つ追加し、Glue にパーティションを登録してから Sync します。

```bash
python3 sync.py add
python3 sync.py sync
```

`add` は、手元に作成しておいたファイルを `dt=2026-11-04/part-000.parquet` としてアップロードし、`MSCK REPAIR TABLE orders` を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L43-L46)）。

`sync` は、`SyncTableMigration` API に移行用 IAM ロール、移行先テーブルの ARN、レポートの出力先を指定して実行し、終了まで待ちます（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L175-L182)）。計画レビューは指定しません。移行元や移行ポリシーは、Start で指定した内容が使われます。以降の検証の `sync` も同じ処理です。

## 結果
約3分で成功し、移行元と移行先の両方に500件が増えました。移行先の元の3ファイルは名前、件数、サイズが変わらず、500件のファイルが1つ増えました。オブジェクト移行レポートは、追加した1ファイルの1行だけでした。

一方、`GetTableMigration` の統計値は次のようになりました。

```json
"planningStats": { "objectsScanned": 61, "objectsPlanned": 61, "partitionCount": 4 },
"migrationStats": { "objectsMigrated": 61, "objectsFailedMigration": 0, "objectsPendingMigration": 0 }
```

`objectsMigrated` は61で、移行元の全ファイル数と同じです。以降の成功した Sync でも、この値は移行元の全ファイル数と一致しました。ドキュメントはこの値を「コピーされて、クエリできるオブジェクトの数」と説明する一方で、Sync の統計値は追加や再移行をしたオブジェクトを数えるとも書いています。今回の結果からは、この値で今回の Sync がコピーした件数は分かりませんでした。

## 追加を繰り返した場合のレポート
3本目の検証の準備では、別の環境で `orders_large` テーブルを移行しました。列構成は `orders` と同じです。移行元には、`dt=2026-11-01`〜`dt=2026-11-03` の各パーティションに2万行のファイル `part-000.parquet`〜`part-199.parquet` があり（計600ファイル、1,200万行）、移行先はパーティションごとに400万行の1ファイルになりました。

その後、新しいパーティション `dt=2026-11-04` に1,000行のファイルを1つ追加して `SyncTableMigration` を実行する操作を、`part-000.parquet` から `part-009.parquet` まで10回繰り返しました。各コミットの内容は、移行先で次の SQL を実行して確認しました。

```sql
SELECT committed_at, operation, summary FROM "orders_large$snapshots" ORDER BY committed_at;
```

| Sync | オブジェクト移行レポートの行数 | `$snapshots` で追加された内容 |
| --- | --- | --- |
| 1回目 | 1 | 1ファイル、1,000行 |
| 2回目 | 2 | 1ファイル、1,000行 |
| 3〜9回目 | 3〜9（回数と同じ） | 毎回1ファイル、1,000行 |
| 10回目 | 10 | 1ファイル、1,000行 |

k回目のレポートには、それまでに追加した k ファイルがすべて `succeeded` で載っていました。しかし、10回のコミットはどれも追加（`append`）で、書き込まれたのは毎回1ファイル、1,000行です。移行先の10ファイルは、それぞれ1,000行のままでした。

## 結果から分かること
追加の Sync では、移行先の既存のデータファイルは書き換わりませんでした。ただし、レポートに `succeeded` と載っていても、そのファイルのデータが今回書き込まれたとは限りません。過去に追加したファイルがレポートに載った理由は、分かりませんでした。移行先で何が書き換わったかは、`$files` や `$snapshots` で確認する必要があります。

<br>

# 検証2 ファイルを削除する
## 手順
`dt=2026-11-01` のファイルを1つ削除して Sync します。検証1の続きなので、移行元には追加したファイルを含む61ファイルがある状態から始めます。

```bash
python3 sync.py delete
python3 sync.py sync
```

`delete` は、移行元の `dt=2026-11-01/part-000.parquet`（`order_id` が1〜500のファイル）を削除します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L49-L53)）。

## 結果
約3分20秒で成功し、`dt=2026-11-01` は移行元と移行先の両方で9,500件になりました。ほかの日も一致しています。

移行先のデータファイルを `$files` で比べると、次のように変わっていました。

| Sync の前 | Sync の後 |
| --- | --- |
| 10,000件のファイル（Start で作成） | 9,500件の新しいファイル |
| 10,000件のファイル（Start で作成） | 件数とサイズは同じで、名前が変わった |
| 10,000件のファイル（Start で作成） | 件数とサイズは同じで、名前が変わった |
| 500件のファイル（検証1で追加） | 変化なし |

`$files` の一覧に削除ファイル（削除した行を記録するファイル）はなく、データファイルの書き直しで削除が反映されていました。

オブジェクト移行レポートは59行でした。内訳は次のとおりです。

| パーティション | レポートに載ったファイル数 |
| --- | --- |
| `dt=2026-11-01` | 19（削除していない残りすべて） |
| `dt=2026-11-02` | 20 |
| `dt=2026-11-03` | 20 |
| `dt=2026-11-04` | 0 |

## 結果から分かること
削除したのは `dt=2026-11-01` の1ファイルですが、Start で作られた3つのデータファイルがすべて書き直されました。削除していない2日分も含まれます。ドキュメントには、変わったオブジェクトとパーティションだけをコピーすると書かれていますが、今回の結果はこの説明どおりではないように見えます。理由は分かりませんでした。ファイル数やデータ量が多いテーブルでも同じになるかは、確認していません。

<br>

# 検証3 ファイルを上書きする
## 同じ内容で上書きする
`dt=2026-11-02/part-000.parquet` を、同じ内容のまま同じキーにアップロードし直してから Sync します。

```bash
python3 sync.py overwrite
python3 sync.py sync
```

`overwrite` は、`setup` で手元に作成した `dt=2026-11-02/part-000.parquet`（`order_id` が10001〜10500のファイル）を、同じキーにアップロードします（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L56-L59)）。

約3分で `failed` になりました。`failureReason` のコードは `objectCompatibilityReport` です。オブジェクト互換性レポートでは、上書きした1ファイルが `invalid`（`data` / `objectModified`）になっていました。`result_message` には、前回の移行時と現在の情報が記録されています。

```json
{
  "previousMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "currentMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "message": "This object was overwritten after a previous migration copied it: it was created after that migration, even if its size and ETag are unchanged. To migrate the current version, start a new migration, or delete the object, create a new object with its current contents, and sync the table."
}
```

`message` の日本語訳は次のとおりです。

> このオブジェクトは、以前の移行でコピーされた後に上書きされました。サイズと ETag が変わっていなくても、その移行より後に作成されています。現在のバージョンを移行するには、新しい移行を開始するか、このオブジェクトを削除して、現在の内容で新しいオブジェクトを作成し、テーブルを Sync してください。

失敗は `planning` の段階で起きたため、オブジェクト移行レポートは出力されず、移行先のデータファイルも変わりませんでした。今回は同じ内容で上書きしたので、集計は一致します。次に移行の一覧を確認し、何も直さずにもう一度 Sync します。

```bash
python3 sync.py list
python3 sync.py sync
```

`list` は、`ListTableMigrations` API にテーブルバケットの ARN を指定して、移行の一覧を表示します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L219-L221)）。結果を見ると、失敗した Sync の `hasValidPlan`（計画の段階で、実行できる移行の計画が作られたかを示す値）は `false` でした。それより前の `orders` テーブルの移行は `true` のままです。再実行した Sync も、同じ指摘で失敗しました。

## 別のキーに作り直して復旧する
レポートのメッセージは、新しく移行を始めるか、オブジェクトを削除して同じ内容の新しいオブジェクトを作ってから Sync するように案内しています。今回は後者を、キーを変える方法で試しました。上書きしたファイルを別のキーに作り直してから Sync します。

```bash
python3 sync.py rename
python3 sync.py sync
```

`rename` は、S3 の `CopyObject` で `dt=2026-11-02/part-000.parquet` を `dt=2026-11-02/part-000-v2.parquet` にコピーしてから、`DeleteObject` で元のオブジェクトを削除します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L62-L68)）。

約4分で成功し、行の重複や欠落はありませんでした。オブジェクト移行レポートは59行で、移行先では Start で作られた3ファイルがすべて書き直されました。作り直した `part-000-v2.parquet` の500行は、別の新しいデータファイルになりました。

## 結果から分かること
サイズと ETag が同じでも、前回の移行より後に作られたオブジェクトは、上書きと判断されました。同じキーに同じ内容を書き直すバッチの再実行も、これに該当すると考えられます。復旧は、レポートの案内どおりにオブジェクトを削除して作り直せばできました。ただし、このときも変更していないパーティションのデータファイルが書き直されています。同じキーのまま削除して作り直す方法と、内容を変えて上書きする場合は、確認していません。

<br>

# 検証4 Complete で切り替える
## 手順
移行元と移行先の集計が一致していることを確認してから、Complete を実行します。その前後で、移行先に `INSERT` します。最後に Sync も実行します。

```sql
INSERT INTO orders
VALUES (999999, 1, 100.0, 'created', TIMESTAMP '2026-11-04 00:00:00', '2026-11-04');
```

```bash
python3 sync.py insert    # Complete 前
python3 sync.py complete
python3 sync.py insert    # Complete 後
python3 sync.py sync      # Complete 後
```

`insert` は、上の `INSERT` を移行先で実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L82-L86)）。`complete` は、`CompleteTableMigration` API に移行先テーブルの ARN を指定して実行し、続けて `GetTable` API でテーブルの情報を表示します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L89-L91)、[API の呼び出し](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L224-L230)）。

## 結果

| 操作 | 結果 |
| --- | --- |
| Complete 前の `INSERT` | `PERMISSION_DENIED`（S3 の 403）で失敗 |
| Complete 後の `INSERT` | 同じユーザー、同じ SQL で成功。移行先の `dt=2026-11-04` が501件になった |
| Complete 後の Sync | `BadRequestException` で失敗 |

Complete 後の Sync のエラーメッセージは、次のとおりです。

> You can't sync this table, because it wasn't created by a migration or its migration is already complete.
>
> 日本語訳：このテーブルは Sync できません。移行で作成されたテーブルではないか、移行がすでに完了しているためです。

## 結果から分かること
Complete 前のエラーは、権限不足のように見えます。しかし、同じユーザーの同じ SQL が Complete 後は成功したため、移行中の読み取り専用の状態によるものと考えられます。Complete の後は Sync できないので、移行元に残った差分は Sync では反映できません。

<br>

# まとめ
今回の結果から、移行する場合は次の点に注意が必要だと考えます。

- 移行の間に、移行元で同じキーへの上書きが起きないかを確認する必要があります。上書きが起きると、内容が同じでも Sync が失敗します
- 削除や作り直しがあると、変更していないパーティションのデータファイルも書き直される場合があります。切り替え前の最後の Sync にかかる時間は、実際のデータと変更の種類に近い条件で測る必要があります
- Sync で何が書き換わったかは、統計値やレポートの行数だけでは判断できません。`$files` や `$snapshots` と、移行元と移行先の集計を確認します
- Complete は取り消せず、後から Sync もできません。移行元への書き込みを止め、最後の Sync と確認を終えてから実行します

最後の項目の、書き込みの停止やジョブの切り替えを含む一連の手順は、本記事では検証していません。

検証1〜4は、500行のファイル60個を3パーティションに置いた構成で確認した結果です。上書きの失敗は2回確認しましたが、そのほかの操作は1回ずつです。Sync は1回あたり約3〜4分で、多くの時間は `planning` でした。大きいデータでの挙動と、Sync の料金への影響は確認していません。

<br>

# おわりに
本記事では、マネージド移行の Sync と Complete を対象に、移行元のファイルの追加・削除・上書きの扱いと、切り替え前後の違いを確認しました。次の記事では、移行の前後のクエリ性能と、自動コンパクションを確認します。

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Running a table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-running.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
