---
title: "S3 TablesのHive→Iceberg移行：Syncはファイルの追加・削除・上書きをどう扱うか"
emoji: "🔄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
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

1. [不整合ファイルの計画レビューと移行ポリシー](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)
2. Sync による差分の追従と切り替え（本記事）
3. 移行前後のクエリ性能とコンパクション

<br>

# 結論
## Sync はファイルの追加・削除・上書きをどう扱うか
**追加と削除は Sync で移行先に反映できます。同じキーへの上書きは内容が同じでも Sync が失敗します。**

ただし反映のしかたは追加と削除で違いました。追加では移行先の既存のデータファイルは書き換わりませんでした。削除では1ファイルを消しただけで、変更していないパーティションのデータファイルも書き直されました。上書きで失敗した場合は、オブジェクトを削除して別のキーに作り直すと復旧できました。

500行のファイル60個を3パーティションに置いたテーブルで、移行元を変更して Sync した結果は次のとおりです。

| 移行元の操作 | Sync の結果 | Start で作られた移行先の3ファイル | オブジェクト移行レポートの行数 |
| --- | --- | --- | --- |
| ファイルを1つ追加 | 成功 | 変化なし（追加分のファイルが1つ増えた） | 1 |
| ファイルを1つ削除 | 成功 | **3ファイルとも書き直された** | 59 |
| 同じキーに同じ内容で上書き | 失敗（再実行しても失敗） | 変化なし | 出力なし |
| 上書きしたファイルを削除し、別のキーに作り直す | 成功 | **3ファイルとも書き直された** | 59 |

オブジェクト移行レポートの行数は、書き込まれたファイルの数を表すとは限りません。別の構成で追加の Sync を繰り返したところ、レポートには過去に追加したファイルも載りましたが、移行先に書き込まれたのは毎回1ファイルでした。

## Complete の前後で何が変わるか
Complete の前は移行先への `INSERT` が失敗し、後は成功しました。Complete の後の Sync は拒否されました。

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

## Sync の結果の読み方
本記事では、Sync を実行するたびに、次の順で結果を確認します。

| 順 | 確認するもの | 分かること |
| --- | --- | --- |
| 1 | 状態 | `succeeded` なら成功、`failed` なら失敗。失敗した場合は、`failureReason` のコードで確認するレポートが分かる |
| 2 | 移行元と移行先の集計 | 移行元の変更が移行先に反映されたか |
| 3 | 移行先の `$files` | どのデータファイルが書き換わったか。ファイル名が変わったら、新しいファイルに置き換わっている |
| 4 | レポート | 移行ジョブがどのファイルを処理しようとしたか。失敗した場合は、その理由 |

3と4を分けて確認するのは、レポートに載ったファイルと、移行先で書き換わったファイルが同じとは限らないためです（検証1で確認します）。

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
| Start | 不整合ファイルの計画レビューでの検出と、移行ポリシーごとの移行結果 | 1本目 |
| Sync | ファイルの追加・削除・上書きの扱いと、失敗からの復旧 | 2本目（本記事） |
| Complete | 移行先への切り替え | 2本目（本記事） |
| 移行の前後と Complete の後 | クエリ性能と、自動コンパクション | 3本目 |

## 検証環境
検証環境は[1本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)と同じです。コードは GitHub で公開していて、環境の作成手順は README に記載しています。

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

スクリプトは AWS CLI を実行せず、Python の boto3 を使います。各検証では、実際に呼び出す内容を示します。呼び出しの例にある `s3` と `s3tables` は、次のクライアントです。

:::details 呼び出しの例で使うクライアント
```python
s3 = boto3.client("s3", region_name="ap-northeast-1")
s3tables = boto3.client("s3tables", region_name="ap-northeast-1")
```
:::

`sync` と `complete` の API には、移行先テーブルの ARN が必要です。引数では指定せず、スクリプトがテーブル名 `orders` を指定して `GetTable` API を呼び出し、レスポンスの `tableARN` を使います。

:::details 移行先テーブルの ARN の取得
```python
table_arn = s3tables.get_table(
    tableBucketARN="arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest",
    namespace="analytics",
    name="orders",
)["tableARN"]  # arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest/table/<テーブルID>
```
:::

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

`start` は、移行元と移行先のテーブル名を `orders` にして、次の API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L35-L36)、[リクエストの内容](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L151-L172)）。

:::details 実行される呼び出し（start_table_migration）
```python
s3tables.start_table_migration(
    roleARN="arn:aws:iam::<アカウントID>:role/S3TablesMigrationRole",
    destinationTable={
        "tableBucketARN": "arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest",
        "namespace": "analytics",
        "name": "orders",
    },
    sourceType="glueTable",
    source={"glueTable": {
        "catalogId": "<アカウントID>",
        "databaseName": "hive_mig_db",
        "tableName": "orders",
    }},
    reviewMigrationPlan=False,  # 計画レビューで止めない
    migrationOutput={
        "bucket": "arn:aws:s3:::hive-mig-report-<アカウントID>",
        "prefixes": {
            "tableCompatibilityReport": "migration-reports/",
            "objectCompatibilityReport": "migration-reports/",
            "objectMigrationReport": "migration-reports/",
        },
    },
)
```
:::

移行ポリシーと移行先のスキーマは指定していません。レスポンスの `migrationId` を表示した後は、`get_table_migration(migrationId=...)` で10秒ごとに状態を[確認](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L190-L203)し、終了したらレポートを手元の `results/reports/<migrationId>/` に[ダウンロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L206-L216)します。実行時の表示は次のとおりです。

```text
migrationId: f91afcfb-c1a8-423a-925d-f9da099684e3
23:39:39 planning
23:40:32 migrating
23:41:24 succeeded
```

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

## 検証の流れ
`setup` と `start` の後、次の順で実行しました。同じ移行先テーブルに対して続けて操作しているので、各検証は前の検証の状態から始まります。

| 順 | 本記事の該当箇所 | 実行したコマンド（`python3 sync.py` は省略） |
| --- | --- | --- |
| 1 | 検証の準備 | `setup` → `start` → `compare` |
| 2 | 検証1 | `add` → `sync` → `compare` → `files` |
| 3 | 検証2 | `delete` → `sync` → `compare` → `files` |
| 4 | 検証3（上書き） | `overwrite` → `sync` → `compare` → `files` → `list` |
| 5 | 検証3（再実行） | `sync` |
| 6 | 検証3（復旧） | `rename` → `sync` → `compare` → `files` |
| 7 | 検証4（Complete 前） | `insert` |
| 8 | 検証4（Complete 後） | `complete` → `insert` → `compare` → `sync` |

検証1の「追加を繰り返した場合のレポート」は、この後に別の環境で確認した内容です。

<br>

# 検証1 ファイルを追加する
## 手順
新しいパーティション `dt=2026-11-04` に500行のファイルを1つ追加し、Glue にパーティションを登録してから Sync します。

```bash
python3 sync.py add
python3 sync.py sync
```

`add` は、次の処理を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L43-L46)）。

:::details 実行される呼び出し（upload_file）
```python
s3.upload_file(
    "data/orders_add/part-000.parquet",  # setup で作成したファイル
    "hive-mig-src-<アカウントID>",
    "hive/orders/dt=2026-11-04/part-000.parquet",
)
# この後、Athena で MSCK REPAIR TABLE orders を実行する
```
:::

`sync` は、次の API を呼び出し、終了まで待ちます（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L175-L182)）。`table_arn` は、「スクリプトと引数」で説明した値です。以降の検証の `sync` も同じ呼び出しです。

:::details 実行される呼び出し（sync_table_migration）
```python
s3tables.sync_table_migration(
    roleARN="arn:aws:iam::<アカウントID>:role/S3TablesMigrationRole",
    tableARN=table_arn,
    migrationOutput={...},  # Start と同じレポートの出力先
)
```
:::

移行元と移行ポリシーは指定せず、Start で指定した内容が使われます。計画レビューも指定していません。

## 結果
抜粋では、アカウント ID を伏せ、長い部分を `...` に置き換えています。レポートの CSV は引用符を省き、キーはパーティションとファイル名だけにしています。

### 状態
実行時の表示は次のとおりです。約3分で `succeeded` になりました。`migrationId` は Sync を呼び出すたびに新しく発行され、レポートはこの ID のフォルダに出力されます。

```text
migrationId: db2b20f6-2152-47c3-ac47-11cb83092eab
23:44:29 planning
23:46:55 migrating
23:47:26 succeeded
```

### 移行元と移行先の集計
`compare` の結果です。追加した `dt=2026-11-04` の500件が、移行先にも反映されています。件数と `order_id` の種類数は、4日分すべてが一致しました。

:::details 移行元と移行先の集計結果
```text
# 移行元
dt | cnt | ids | total
2026-11-01 | 10000 | 10000 | 2.5021580953999996E8
2026-11-02 | 10000 | 10000 | 2.4820574426000005E8
2026-11-03 | 10000 | 10000 | 2.520242632099999E8
2026-11-04 | 500 | 500 | 1.2250137140000004E7

# 移行先
dt | cnt | ids | total
2026-11-01 | 10000 | 10000 | 2.5021580953999987E8
2026-11-02 | 10000 | 10000 | 2.4820574425999993E8
2026-11-03 | 10000 | 10000 | 2.5202426320999974E8
2026-11-04 | 500 | 500 | 1.2250137140000004E7
```
:::

### 移行先のデータファイル
`files` の結果です。ファイル名の先頭の長い部分は省いています。`record_count` が500の行が、今回増えたファイルです。残りの3ファイルは、名前、件数、サイズが Start の直後から変わっていません。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795963224229.parquet | 10000 | 198176
...-000000000-4-00000-1795963224229.parquet | 10000 | 197734
...-000000000-8-00000-1795963224229.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
```

### オブジェクト移行レポート
ヘッダー行はなく、列は左から、バケット、キー、バージョン ID、状態、HTTP ステータスコード、エラーコード、結果のメッセージです。行は、追加した1ファイルの分だけでした。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-04/part-000.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

### 統計値
一方、`GetTableMigration` の統計値は次のようになりました。

```json
"planningStats": { "objectsScanned": 61, "objectsPlanned": 61, "partitionCount": 4 },
"migrationStats": { "objectsMigrated": 61, "objectsFailedMigration": 0, "objectsPendingMigration": 0 }
```

`objectsMigrated` は61で、移行元の全ファイル数と同じです。以降の成功した Sync でも、この値は移行元の全ファイル数と一致しました。ドキュメントはこの値を「コピーされて、クエリできるオブジェクトの数」と説明する一方で、Sync の統計値は追加や再移行をしたオブジェクトを数えるとも書いています。今回の結果からは、この値で今回の Sync がコピーした件数は分かりませんでした。

## 追加を繰り返した場合のレポート
3本目の検証の準備では、別の環境で `orders_large` テーブルを移行しました（この確認に使ったコードは3本目の記事で公開します）。列構成は `orders` と同じです。移行元には、`dt=2026-11-01`〜`dt=2026-11-03` の各パーティションに2万行のファイル `part-000.parquet`〜`part-199.parquet` があり（計600ファイル、1,200万行）、移行先はパーティションごとに400万行の1ファイルになりました。

その後、新しいパーティション `dt=2026-11-04` に1,000行のファイルを1つ追加して `SyncTableMigration` を実行する操作を、`part-000.parquet` から `part-009.parquet` まで10回繰り返しました。各コミットの内容は、移行先で次の SQL を実行して確認しました。

```sql
SELECT committed_at, operation, summary FROM "orders_large$snapshots" ORDER BY committed_at;
```

10回の Sync の後の結果です。時刻は UTC で、日付は省いています。1行目が Start、2行目以降が10回の Sync です。どの Sync も、追加（`append`）で1ファイル、1,000行です。

```text
committed_at | operation | summary
12:10:24 | append | {added-data-files=3, added-records=12000000, total-data-files=3, ...}
12:15:19 | append | {added-data-files=1, added-records=1000, total-data-files=4, ...}
12:18:33 | append | {added-data-files=1, added-records=1000, total-data-files=5, ...}
12:21:37 | append | {added-data-files=1, added-records=1000, total-data-files=6, ...}
12:24:27 | append | {added-data-files=1, added-records=1000, total-data-files=7, ...}
12:28:11 | append | {added-data-files=1, added-records=1000, total-data-files=8, ...}
12:31:47 | append | {added-data-files=1, added-records=1000, total-data-files=9, ...}
12:35:01 | append | {added-data-files=1, added-records=1000, total-data-files=10, ...}
12:38:27 | append | {added-data-files=1, added-records=1000, total-data-files=11, ...}
12:41:23 | append | {added-data-files=1, added-records=1000, total-data-files=12, ...}
12:45:03 | append | {added-data-files=1, added-records=1000, total-data-files=13, ...}
```

一方、3回目の Sync のオブジェクト移行レポートには、その回に追加した `part-002.parquet` だけでなく、前の回までに追加した2ファイルも `succeeded` で載っていました。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-04/part-000.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
hive-mig-src-<アカウントID>,.../dt=2026-11-04/part-001.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
hive-mig-src-<アカウントID>,.../dt=2026-11-04/part-002.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

回数ごとにまとめると、次のようになります。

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

`delete` は、移行元の `dt=2026-11-01/part-000.parquet`（`order_id` が1〜500のファイル）を削除します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L49-L53)）。呼び出しは次のとおりです。

:::details 実行される呼び出し（delete_object）
```python
s3.delete_object(
    Bucket="hive-mig-src-<アカウントID>",
    Key="hive/orders/dt=2026-11-01/part-000.parquet",
)
```
:::

## 結果
### 状態
約3分20秒で `succeeded` になりました。

```text
migrationId: 240c1a32-ab4d-4a1b-9c91-e7e3917527ce
00:00:08 planning
00:02:56 migrating
00:03:27 succeeded
```

### 移行元と移行先の集計
`dt=2026-11-01` が、移行元と移行先の両方で9,500件になりました。ほかの日も、件数と `order_id` の種類数が一致しています。

:::details 移行元と移行先の集計結果
```text
# 移行元
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.381693327299999E8
2026-11-02 | 10000 | 10000 | 2.482057442600001E8
2026-11-03 | 10000 | 10000 | 2.5202426320999983E8
2026-11-04 | 500 | 500 | 1.2250137140000006E7

# 移行先
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.3816933272999993E8
2026-11-02 | 10000 | 10000 | 2.4820574425999993E8
2026-11-03 | 10000 | 10000 | 2.5202426320999974E8
2026-11-04 | 500 | 500 | 1.2250137140000004E7
```
:::

### 移行先のデータファイル
Sync の前（検証1の後）の `files` の結果は次のとおりです。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795963224229.parquet | 10000 | 198176
...-000000000-4-00000-1795963224229.parquet | 10000 | 197734
...-000000000-8-00000-1795963224229.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
```

Sync の後は次のとおりです。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795964553433.parquet | 9500 | 188372
...-000000000-4-00000-1795964553437.parquet | 10000 | 197734
...-000000000-8-00000-1795964553433.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
```

ファイル名の末尾の数値が `1795963224229` の3ファイルがなくなり、別の名前の3ファイルになりました。500件のファイルは変わっていません。件数とサイズで対応させると、次のようになります。

| Sync の前 | Sync の後 |
| --- | --- |
| 10,000件のファイル（Start で作成） | 9,500件の新しいファイル |
| 10,000件のファイル（Start で作成） | 件数とサイズは同じで、名前が変わった |
| 10,000件のファイル（Start で作成） | 件数とサイズは同じで、名前が変わった |
| 500件のファイル（検証1で追加） | 変化なし |

`$files` の一覧に削除ファイル（削除した行を記録するファイル）はなく、データファイルの書き直しで削除が反映されていました。

### オブジェクト移行レポート
59行ありました。次は、3つのパーティションから1行ずつの抜粋です。削除していないパーティションのファイルも載っています。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-01/part-001.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
hive-mig-src-<アカウントID>,.../dt=2026-11-02/part-001.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
hive-mig-src-<アカウントID>,.../dt=2026-11-03/part-001.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

59行の内訳は次のとおりです。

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

`overwrite` は、`setup` で手元に作成した `dt=2026-11-02/part-000.parquet`（`order_id` が10001〜10500のファイル）を、同じキーにアップロードします（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L56-L59)）。呼び出しは次のとおりです。

:::details 実行される呼び出し（upload_file）
```python
s3.upload_file(
    "data/orders/dt=2026-11-02/part-000.parquet",  # setup でアップロードしたものと同じファイル
    "hive-mig-src-<アカウントID>",
    "hive/orders/dt=2026-11-02/part-000.parquet",
)
```
:::

### 状態
約3分で `failed` になりました。`migrating` には進んでいません。

```text
migrationId: cccd2a45-289a-4062-95ea-4960eec13c0a
00:05:21 planning
00:08:19 failed
```

状態を取得した結果の `failureReason` は、次のとおりです。コードは、確認するレポートを示しています。

```json
"failureReason": {
  "code": "objectCompatibilityReport"
}
```

### オブジェクト互換性レポート
ヘッダー行はなく、列は左から、バケット、キー、バージョン ID、状態、指摘の種類、分類、細かい分類、結果のメッセージです。60行のうち、指摘があったのは次の1行だけでした。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-02/part-000.parquet,null,planned,invalid,data,objectModified,{...}
```

上書きしたファイルが `invalid` になり、理由は `objectModified`（オブジェクトが変更された）です。最後の列の `result_message` には、前回の移行時と現在の情報が記録されています。

```json
{
  "previousMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "currentMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "message": "This object was overwritten after a previous migration copied it: it was created after that migration, even if its size and ETag are unchanged. To migrate the current version, start a new migration, or delete the object, create a new object with its current contents, and sync the table."
}
```

`message` の日本語訳は次のとおりです。

> このオブジェクトは、以前の移行でコピーされた後に上書きされました。サイズと ETag が変わっていなくても、その移行より後に作成されています。現在のバージョンを移行するには、新しい移行を開始するか、このオブジェクトを削除して、現在の内容で新しいオブジェクトを作成し、テーブルを Sync してください。

### 移行先
失敗は `planning` の段階で起きたため、オブジェクト移行レポートは出力されませんでした。移行先の `files` の結果は、検証2の後と同じです。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795964553433.parquet | 9500 | 188372
...-000000000-4-00000-1795964553437.parquet | 10000 | 197734
...-000000000-8-00000-1795964553433.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
```

今回は同じ内容で上書きしたので、移行元と移行先の集計は一致したままです。

## 失敗した後の状態と再実行
次に移行の一覧を確認し、何も直さずにもう一度 Sync します。

```bash
python3 sync.py list
python3 sync.py sync
```

`list` は、次の API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L219-L221)）。

:::details 実行される呼び出し（list_table_migrations）
```python
s3tables.list_table_migrations(
    tableBucketARN="arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest",
)
```
:::

結果から、今回失敗した Sync と、その前の削除の Sync を抜き出すと次のとおりです。`migrationId` は、各 `sync` の1行目に表示された値です。

```text
{"migrationId": "cccd2a45-289a-4062-95ea-4960eec13c0a", "type": "sync", "state": "failed", "hasValidPlan": false}
{"migrationId": "240c1a32-ab4d-4a1b-9c91-e7e3917527ce", "type": "sync", "state": "succeeded", "hasValidPlan": true}
```

`hasValidPlan`（計画の段階で、実行できる移行の計画が作られたかを示す値）は、失敗した Sync が `false` でした。それより前の `orders` テーブルの移行は `true` です。

再実行した Sync の表示は次のとおりで、同じ指摘で失敗しました。

```text
migrationId: ee94c0a4-646d-46c8-a2e4-a780614fed8d
00:12:32 planning
00:14:57 failed
```

## 別のキーに作り直して復旧する
レポートのメッセージは、新しく移行を始めるか、オブジェクトを削除して同じ内容の新しいオブジェクトを作ってから Sync するように案内しています。今回は後者を、キーを変える方法で試しました。上書きしたファイルを別のキーに作り直してから Sync します。

```bash
python3 sync.py rename
python3 sync.py sync
```

`rename` は、S3 の `CopyObject` で `dt=2026-11-02/part-000.parquet` を `dt=2026-11-02/part-000-v2.parquet` にコピーしてから、`DeleteObject` で元のオブジェクトを削除します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L62-L68)）。呼び出しは次のとおりです。

:::details 実行される呼び出し（copy_object、delete_object）
```python
bucket = "hive-mig-src-<アカウントID>"
old_key = "hive/orders/dt=2026-11-02/part-000.parquet"
s3.copy_object(
    Bucket=bucket,
    Key="hive/orders/dt=2026-11-02/part-000-v2.parquet",
    CopySource={"Bucket": bucket, "Key": old_key},
)
s3.delete_object(Bucket=bucket, Key=old_key)
```
:::

### 状態
約4分で `succeeded` になりました。

```text
migrationId: 959ac3a3-23df-4b1d-85b0-1f29acd95f43
00:15:35 planning
00:18:43 migrating
00:19:35 succeeded
```

### 移行元と移行先の集計
件数と `order_id` の種類数が一致し、行の重複や欠落はありませんでした。

:::details 移行元と移行先の集計結果
```text
# 移行元
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.3816933272999975E8
2026-11-02 | 10000 | 10000 | 2.482057442600001E8
2026-11-03 | 10000 | 10000 | 2.5202426320999968E8
2026-11-04 | 500 | 500 | 1.2250137140000004E7

# 移行先
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.3816933272999993E8
2026-11-02 | 10000 | 10000 | 2.4820574425999993E8
2026-11-03 | 10000 | 10000 | 2.5202426320999974E8
2026-11-04 | 500 | 500 | 1.2250137140000006E7
```
:::

### 移行先のデータファイル

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795965509185.parquet | 9500 | 188372
...-000000000-4-00000-1795965509184.parquet | 9500 | 187958
...-000000000-8-00000-1795965509184.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
...-000000002-0-00000-1795965510835.parquet | 500 | 11687
```

失敗した後のファイル一覧と比べると、末尾の数値が `1795964553433` と `1795964553437` の3ファイルがなくなり、末尾が `1795965509184` と `1795965509185` の3ファイルになりました。検証2で書き直された3ファイル（Start で作られたファイルを置き換えたもの）が、今回もすべて書き直されています。末尾が `1795965510835` の500件のファイルは、作り直した `part-000-v2.parquet` の分です。このファイルがあるので、`dt=2026-11-02` は9,500件と500件の2ファイルになりました。

### オブジェクト移行レポート
59行で、作り直したファイルの行は次のとおりです。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-02/part-000-v2.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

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

`insert` は、上の `INSERT` を移行先で実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L82-L86)）。`complete` は、次の2つの API を順に呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L89-L91)、[API の呼び出し](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L224-L230)）。`table_arn` は、「スクリプトと引数」で説明した値です。

:::details 実行される呼び出し（complete_table_migration、get_table）
```python
s3tables.complete_table_migration(tableARN=table_arn)
s3tables.get_table(tableArn=table_arn)  # テーブルの情報を表示する
```
:::

## 結果

| 操作 | 結果 |
| --- | --- |
| Complete 前の `INSERT` | `PERMISSION_DENIED`（S3 の 403）で失敗 |
| Complete 後の `INSERT` | 同じユーザー、同じ SQL で成功。移行先の `dt=2026-11-04` が501件になった |
| Complete 後の Sync | `BadRequestException` で失敗 |

### Complete 前の `INSERT`
```text
FAILED: PERMISSION_DENIED: Access Denied (Service: S3, Status Code: 403, Request ID: ..., ...)
```

### Complete の実行
次のように表示され、完了しました。続けて表示されるテーブルの情報は省略します。

```text
00:22:16 completed: orders
```

### Complete 後の `INSERT` と集計
2回目の `INSERT` はエラーが表示されませんでした。直後の `compare` では、移行先の `dt=2026-11-04` だけが501件になっています。

:::details 移行元と移行先の集計結果
```text
# 移行元
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.3816933273E8
2026-11-02 | 10000 | 10000 | 2.4820574425999993E8
2026-11-03 | 10000 | 10000 | 2.5202426321000013E8
2026-11-04 | 500 | 500 | 1.2250137140000004E7

# 移行先
dt | cnt | ids | total
2026-11-01 | 9500 | 9500 | 2.3816933272999993E8
2026-11-02 | 10000 | 10000 | 2.4820574425999993E8
2026-11-03 | 10000 | 10000 | 2.5202426320999974E8
2026-11-04 | 501 | 501 | 1.2250237140000004E7
```
:::

### Complete 後の Sync
次のエラーになりました。

```text
BadRequestException: An error occurred (BadRequestException) when calling the SyncTableMigration operation: You can't sync this table, because it wasn't created by a migration or its migration is already complete.
```

メッセージの日本語訳は次のとおりです。

> このテーブルは Sync できません。移行で作成されたテーブルではないか、移行がすでに完了しているためです。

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
