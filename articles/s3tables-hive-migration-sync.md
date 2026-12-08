---
title: "S3 TablesのHive移行でSyncはファイルの追加・削除・上書きを反映できるか"
emoji: "🔄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の2日目の記事です。

# はじめに
本記事は、Amazon S3 Tables で AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）の検証です。機能の概要や参考記事は、[1本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)で紹介しています。

移行は Start、Sync、Complete の順に進みます。Start でデータをコピーした後も移行元は読み書きできるので、移行元で増えたり変わったりしたデータを Sync で移行先に反映します。Complete は移行先を読み書きできる状態に切り替える操作で、取り消せません。

Hive テーブルを使うバッチには、ファイルを追加するだけでなく、削除して書き直したり同じキーに上書きしたりするものもあります。本記事では次の2点を確認します。

- 移行元でファイルを追加・削除・上書きした場合に、Sync の結果と移行先のデータファイルがどうなるか
- Complete の前後で、移行先への書き込みと Sync がドキュメントの説明どおりに変わるか

本記事はマネージド移行の検証を3つに分けたシリーズの2本目です。

1. [不整合ファイルの計画レビューと移行ポリシー](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)
2. Sync による差分の追従と切り替え（本記事）
3. 移行前後のクエリ性能とコンパクション

<br>

# 結論
## ファイルの追加・削除・上書きは反映できるか
**追加と削除は Sync で移行先に反映できます。同じキーへの上書きは内容が同じでも Sync が失敗します。**

ただし移行先のデータファイルの変わり方は、追加と削除で違いました。このうち Iceberg の仕様で説明できるのは一部です。

| 確認した動き | Iceberg の仕様との関係 |
| --- | --- |
| 追加では既存のデータファイルが変わらない | データファイルは書き換えない決まりで、追加のコミット（`append`）はファイルを増やすだけ。仕様に沿った動き |
| 削除は対象を含むデータファイルを作り直して反映された | 仕様はデータファイルの作り直しと、削除した行を記録する削除ファイルの追加の両方を認めている。作り直しはその一方 |
| 削除していないパーティションのデータファイルも書き直された | 仕様にこれを求める記述は見つからなかった。理由は分かっていない |

上書きで失敗した場合は、オブジェクトを削除して別のキーに作り直すと復旧できました。

500行のファイル60個を3パーティションに置いたテーブルで、移行元を変更して Sync した結果は次のとおりです。

| 移行元の操作 | Sync の結果 | Start で作られた移行先の3ファイル | オブジェクト移行レポートの行数 |
| --- | --- | --- | --- |
| ファイルを1つ追加 | 成功 | 変化なし（追加分のファイルが1つ増えた） | 1 |
| ファイルを1つ削除 | 成功 | 3ファイルとも書き直された | 59 |
| 同じキーに同じ内容で上書き | 失敗（再実行しても失敗） | 変化なし | 出力なし |
| 上書きしたファイルを削除し、別のキーに作り直す | 成功 | 3ファイルとも書き直された | 59 |

ドキュメントではオブジェクト移行レポートは移行ジョブが処理を試みたファイルの一覧とされていて、行数は書き込まれたファイルの数ではありません。別の構成で追加の Sync を繰り返したところ、レポートには過去に追加したファイルも載りましたが、移行先に書き込まれたのは毎回1ファイルでした。過去のファイルが載る条件はドキュメントで確認できず、追加の検証が必要です。

## Complete の前後はドキュメントどおりか
どちらもドキュメントで説明されている移行ジョブの動きと一致しました。

| 時点 | ドキュメントの説明 | 検証結果 |
| --- | --- | --- |
| Complete の前 | 移行先は読み取り専用 | 移行先への `INSERT` は失敗した |
| Complete の後 | 移行先に書き込める。移行の操作はできない | `INSERT` は成功し、Sync は拒否された |

<br>

# 前提知識
## Sync の仕様
ドキュメントでは Sync は次のように説明されています。

- 前回の Start / Sync 以降に変わったオブジェクトとパーティションだけをコピーする
- 移行元で削除されたオブジェクトのデータは移行先からも削除する
- 前回の Start / Sync 以降に上書きされたオブジェクトは内容が同じでも失敗する（バージョニングを有効にしたバケットでも同じ）

移行先は Complete まで読み取り専用です。Complete は取り消せず、実行後は Sync もできません。

料金は初回の移行が無料で、Sync も移行ごとに最初の500回（開始から3か月以内）は無料です。移行先のストレージとリクエストには、S3 Tables の料金がかかります。

## Iceberg のデータファイルとコミット
Sync の結果を読むために[Iceberg の仕様](https://iceberg.apache.org/spec/)の次の点を確認しておきます。

Iceberg では、一度書いたデータファイルを書き換えません。

> Once written, data and metadata files are immutable until they are deleted.
>
> 日本語訳：データファイルとメタデータファイルは一度書き込まれると、削除されるまで変更されません。

テーブルの変更はコミットのたびに新しいスナップショットになります。仕様では、ファイルの追加だけを行うコミットを `append` と呼びます。

> `append` -- Only data files were added and no files were removed.
>
> 日本語訳：データファイルが追加されただけで、削除されたファイルはありません。

行の削除には2つの方法があります。残す行で新しいデータファイルを作って古いファイルを外す方法と、削除した行を記録する削除ファイルを追加する方法です。削除ファイルは仕様のバージョン2で追加されました。

> This version can be used to delete or replace individual rows in immutable data files without rewriting the files.
>
> 日本語訳：このバージョンでは、変更できないデータファイルを書き直さずに、個々の行を削除または置き換えることができます。

どちらを使うかは書き込む側の処理で決まります。また[移行の仕組みのドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)では、移行ジョブはデータの再圧縮と小さいファイルの統合（コンパクション）をしてコミットすると説明されています。そのため移行先の1つのデータファイルには、移行元の複数のファイルの行が入ります。

## 移行レポートと統計値
Start と Sync は、移行元の確認を行う `planning` とデータを変換してコミットする `migrating` の順に進みます。結果は指定したバケットにレポートとして出力され、今回の検証で確認するのは次の2つです。

| レポート | 出力されるタイミング | ドキュメントの説明 |
| --- | --- | --- |
| オブジェクト互換性レポート | `planning` の終了時 | 確認した移行元のファイルと、移行を妨げる問題 |
| オブジェクト移行レポート（object migration report） | 移行の終了時（`planning` で失敗した場合は出力されない） | 移行ジョブが処理を試みたファイルと、その結果 |

オブジェクト移行レポートの内容は、[レポートのドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)で次のように説明されています。

> Lists every source object that the migration job attempted, whether it migrated, how its data was transformed, and why it failed.
>
> 日本語訳：移行ジョブが処理を試みたすべての移行元オブジェクトについて、移行されたかどうか、データがどう変換されたか、失敗した理由を一覧にします。

同じページにはSync の統計値は追加または再移行（re-migrate）したオブジェクトを数えるという説明もあります。一方で、どの条件のオブジェクトが再び処理の対象になるかの説明は、移行のドキュメントで確認した範囲では見つかりませんでした。

移行の状態は `GetTableMigration` という API で取得します。レスポンスには、移行できたファイル数（`objectsMigrated`）などの統計値が含まれます。

## Sync の結果の読み方
Sync を実行するたびに次の順で結果を確認します。

| 順 | 確認するもの | 分かること |
| --- | --- | --- |
| 1 | 状態 | `succeeded` なら成功、`failed` なら失敗。失敗した場合は、`failureReason` のコードで確認するレポートが分かる |
| 2 | 移行元と移行先の集計 | 移行元の変更が移行先に反映されたか |
| 3 | 移行先の `$files` | どのデータファイルが書き換わったか。ファイル名が変わったら、新しいファイルに置き換わっている |
| 4 | レポート | 移行ジョブがどのファイルの処理を試みたか。失敗した場合は、その理由 |

3と4を分けて確認するのは、レポートに載ったファイルと、移行先で書き換わったファイルが同じとは限らないためです（検証1で確認します）。

## 移行先のデータファイルの確認
Iceberg テーブルにはテーブルの内部情報を参照できるメタデータテーブルがあります。移行先の確認には次の2つを Athena で参照します。

| メタデータテーブル | 内容 | 分かること |
| --- | --- | --- |
| `$files` | 現在のテーブルを構成するデータファイルの一覧 | ファイル名、件数、サイズ |
| `$snapshots` | コミットの履歴 | 各コミットで追加されたファイル数と件数 |

<br>

# 検証の準備
## 検証の全体像
このシリーズでは移行の流れに沿って次の内容を確認します。本記事の範囲は、Sync と Complete です。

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
検証はリポジトリの [`sync.py`](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L101-L104) に操作名を指定して実行します。引数は操作名の1つだけで、移行先の ARN や移行 ID は指定しません。バケット名や IAM ロールは Terraform の出力から、移行先テーブルの ARN はテーブル名から、スクリプトが取得します。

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

定義は[列の型](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L8-L14)、[値の生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L17-L25)、[ファイルの生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L14-L21)、[Glue テーブル](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/terraform/glue.tf#L1-L51)を参照してください。

### テストデータの配置と Start

```bash
python3 sync.py setup
python3 sync.py start
```

`setup` は次の処理を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L28-L32)）。

1. 上の表の61ファイルを手元に作成する（検証1で追加するファイルは、別の場所に置く）
2. 3日分の60ファイルを移行元バケットに[アップロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L50-L56)する
3. Athena で `MSCK REPAIR TABLE orders` を実行し、パーティションを登録する

`start` は移行元と移行先のテーブル名を `orders` にして、次の API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L35-L36)、[リクエストの内容](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L151-L172)）。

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

## 集計とデータファイルの確認コマンド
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

移行先のデータファイルの一覧は `python3 sync.py files` で確認します。このコマンドは、移行先の `orders` テーブルのメタデータテーブル `orders$files` に次の SQL を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L105-L108)）。

```bash
python3 sync.py files
```

```sql
SELECT file_path, record_count, file_size_in_bytes FROM "orders$files" ORDER BY file_path;
```

件数と種類数は完全に一致することを確認します。`amount` は `double` のため、合計の末尾の数桁は同じテーブルでも実行するたびに変わりました。足す順序の違いによるものと考え、末尾の差は不一致としていません。この方法では合計がほとんど変わらないような小さな値の違いは見つけられません。

## 検証の流れ
`setup` と `start` の後、次の順で実行しました。同じ移行先テーブルに続けて操作しているので、各検証は前の検証の状態から始まります。

| 順 | 本記事の該当箇所 | 実行したコマンド（`python3 sync.py` は省略） |
| --- | --- | --- |
| 1 | 検証の準備 | `setup`、`start`、`compare` |
| 2 | 検証1 | `add`、`sync`、`compare`、`files` |
| 3 | 検証2 | `delete`、`sync`、`compare`、`files` |
| 4 | 検証3（上書き） | `overwrite`、`sync`、`compare`、`files`、`list` |
| 5 | 検証3（再実行） | `sync` |
| 6 | 検証3（復旧） | `rename`、`sync`、`compare`、`files` |
| 7 | 検証4（Complete 前） | `insert` |
| 8 | 検証4（Complete 後） | `complete`、`insert`、`compare`、`sync` |

検証1の「追加を繰り返した場合のレポート」は、この後に別の環境で確認した内容です。

<br>

# 検証1 ファイルを追加する
## 手順
新しいパーティション `dt=2026-11-04` に500行のファイルを1つ追加し、Glue にパーティションを登録してから Sync します。

```bash
python3 sync.py add
python3 sync.py sync
```

`add` は次の処理を実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L43-L46)）。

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
移行先の `orders$files` を `python3 sync.py files` で確認した結果です。1行が移行先のデータファイル1つで、左からファイルのパス、行数、サイズ（バイト）です。ファイル名の先頭の長い部分は省いています。`record_count` が500の行が、今回増えたファイルです。残りの3ファイルは、名前、件数、サイズが Start の直後から変わっていません。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795963224229.parquet | 10000 | 198176
...-000000000-4-00000-1795963224229.parquet | 10000 | 197734
...-000000000-8-00000-1795963224229.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
```

### オブジェクト移行レポート
ヘッダー行はなく、列は左からバケット、キー、バージョン ID、状態、HTTP ステータスコード、エラーコード、結果のメッセージです。行は、追加した1ファイルの分だけでした。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-04/part-000.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

### 統計値
一方、`GetTableMigration` の統計値は次のようになりました。

```json
"planningStats": { "objectsScanned": 61, "objectsPlanned": 61, "partitionCount": 4 },
"migrationStats": { "objectsMigrated": 61, "objectsFailedMigration": 0, "objectsPendingMigration": 0 }
```

`objectsMigrated` は61で、移行元の全ファイル数と同じです。以降の成功した Sync でもこの値は移行元の全ファイル数と一致しました。ドキュメントはこの値を「コピーされてクエリできるオブジェクトの数」と説明する一方で、Sync の統計値は追加や再移行をしたオブジェクトを数えるとも書いています。今回の結果からはこの値で今回の Sync がコピーした件数は分かりませんでした。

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

ほかの回も同じで、レポートの行数は1回目の1行から10回目の10行まで、実行した回数と一致しました。一方で10回のコミットはどれも追加（`append`）で、書き込まれたのは毎回1ファイル、1,000行です。移行先の10ファイルは、それぞれ1,000行のままでした。

## 結果から分かること
追加の Sync では、移行先の既存のデータファイルは書き換わりませんでした。データファイルを書き換えずにファイルを追加する Iceberg の `append` に沿った動きで、10回の追加ではコミットの種類が `append` であることも確認しました。

一方で、レポートに `succeeded` と載っていても、そのファイルのデータが今回書き込まれたとは限りません。レポートは処理を試みたファイルの一覧なので書き込みの記録ではありませんが、過去に追加したファイルがなぜ対象になったかは分かっていません。移行先で何が書き換わったかは、`$files` や `$snapshots` で確認する必要があります。

### 過去のファイルがレポートに載る条件の仮説（未検証）
10回の追加は、すべて同じパーティション `dt=2026-11-04` に対するものでした。そのため次の2つの仮説は、今回の結果では区別できません。

| 仮説 | 内容 |
| --- | --- |
| A | 変更があったパーティションについて、過去の Sync で追加したファイルも処理の対象になる |
| B | パーティションに関係なく、過去の Sync で追加したファイルがすべて処理の対象になる |

区別するには、2つの新しいパーティションに交互にファイルを追加し、Sync のたびにレポートの行と `$snapshots` を確認する検証が必要です。たとえば1回目と3回目を同じパーティション、2回目を別のパーティションにした場合、3回目のレポートが2行なら仮説A、3行なら仮説Bに合います。どちらでもない可能性もあります。なお、この仮説は追加の場合を対象にしたもので、検証2の削除で別のパーティションが書き直された理由は説明しません。

<br>

# 検証2 ファイルを削除する
## 手順
`dt=2026-11-01` のファイルを1つ削除して Sync します。検証1の続きなので、移行元には追加したファイルを含む61ファイルがある状態から始めます。

```bash
python3 sync.py delete
python3 sync.py sync
```

`delete` は移行元の `dt=2026-11-01/part-000.parquet`（`order_id` が1〜500のファイル）を削除します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L49-L53)）。呼び出しは次のとおりです。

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
`dt=2026-11-01` が移行元と移行先の両方で9,500件になりました。ほかの日も、件数と `order_id` の種類数が一致しています。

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
移行先の `orders$files`（移行先のデータファイルの一覧）を Sync の前後で比べます。Sync の前（検証1の後）は次のとおりです。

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

Sync の後の4ファイルの行数を合計すると30,000で移行先を集計した件数と一致します。削除ファイルで行を無効にしていれば、データファイルの行数の合計は集計した件数より多くなります。このため削除はデータファイルの作り直しで反映されたと判断できます。

### オブジェクト移行レポート
59行ありました。次は3つのパーティションから1行ずつの抜粋です。削除していないパーティションのファイルも載っています。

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
削除したのは `dt=2026-11-01` の1ファイルですが、Start で作られた3つのデータファイルがすべて書き直されました。この結果はIceberg の仕様と移行ジョブの動きから説明できる部分と、できない部分に分かれます。

| 結果 | 考えられる理由 |
| --- | --- |
| `dt=2026-11-01` のデータファイルが作り直された | 移行ジョブは削除ファイルではなく、データファイルの作り直しで削除を反映した。データファイルは書き換えられないため、行を除くには新しいファイルが必要になる |
| `dt=2026-11-01` の残り19ファイルがレポートに載った | 20ファイル分の行が移行先の1ファイルにまとめられていたので、作り直すには残り19ファイルの行が必要だったと考えられる |
| `dt=2026-11-02` と `dt=2026-11-03` も書き直された | 分からない。移行先のファイルはパーティションごとに分かれていて、この2日分のファイルに削除した行はない |

最後の点は、変わったオブジェクトとパーティションだけをコピーするというドキュメントの説明と一致しないように見えます。ファイル数やデータ量が多いテーブルでも同じになるかは確認していません。また削除の Sync では `$snapshots` を取得していないので、コミットの種類は確認していません。

<br>

# 検証3 ファイルを上書きする
## 同じ内容で上書きする
`dt=2026-11-02/part-000.parquet` を同じ内容のまま同じキーにアップロードし直してから Sync します。

```bash
python3 sync.py overwrite
python3 sync.py sync
```

`overwrite` は、`setup` で手元に作成した `dt=2026-11-02/part-000.parquet`（`order_id` が10001〜10500のファイル）を同じキーにアップロードします（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/sync.py#L56-L59)）。呼び出しは次のとおりです。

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

状態を取得した結果の `failureReason` は次のとおりです。`code` の値は、確認するレポートの名前です。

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
失敗は `planning` の段階で起きたため、オブジェクト移行レポートは出力されませんでした。移行先の `orders$files` で確認したデータファイルの一覧は、検証2の後と同じです。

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

`list` は次の API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L219-L221)）。

:::details 実行される呼び出し（list_table_migrations）
```python
s3tables.list_table_migrations(
    tableBucketARN="arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest",
)
```
:::

結果から、今回失敗した Sync とその前の削除の Sync を抜き出すと次のとおりです。`migrationId` は各 `sync` の1行目に表示された値です。

```text
{"migrationId": "cccd2a45-289a-4062-95ea-4960eec13c0a", "type": "sync", "state": "failed", "hasValidPlan": false}
{"migrationId": "240c1a32-ab4d-4a1b-9c91-e7e3917527ce", "type": "sync", "state": "succeeded", "hasValidPlan": true}
```

`hasValidPlan`（計画の段階で、実行できる移行の計画が作られたかを示す値）は失敗した Sync が `false` でした。それより前の `orders` テーブルの移行は `true` です。

再実行した Sync の表示は次のとおりで、同じ指摘で失敗しました。

```text
migrationId: ee94c0a4-646d-46c8-a2e4-a780614fed8d
00:12:32 planning
00:14:57 failed
```

## 別のキーに作り直して復旧する
レポートのメッセージは、新しく移行を始めるか、オブジェクトを削除して同じ内容の新しいオブジェクトを作ってから Sync するように案内しています。今回は後者を別のキーに作り直す方法で試しました。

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
復旧の Sync の後に移行先の `orders$files` を確認した結果です。

```text
file_path | record_count | file_size_in_bytes
...-000000000-0-00000-1795965509185.parquet | 9500 | 188372
...-000000000-4-00000-1795965509184.parquet | 9500 | 187958
...-000000000-8-00000-1795965509184.parquet | 10000 | 198273
...-000000001-0-00000-1795963600856.parquet | 500 | 11686
...-000000002-0-00000-1795965510835.parquet | 500 | 11687
```

失敗した後の `orders$files` の一覧と比べると、末尾の数値が `1795964553433` と `1795964553437` の3ファイルがなくなり、末尾が `1795965509184` と `1795965509185` の3ファイルになりました。検証2で書き直された3ファイル（Start で作られたファイルを置き換えたもの）が、今回もすべて書き直されています。末尾が `1795965510835` の500件のファイルは、作り直した `part-000-v2.parquet` の分です。このファイルがあるので、`dt=2026-11-02` は9,500件と500件の2ファイルになりました。

### オブジェクト移行レポート
59行で作り直したファイルの行は次のとおりです。

```text
hive-mig-src-<アカウントID>,.../dt=2026-11-02/part-000-v2.parquet,null,succeeded,200,,{"message":"The source object was migrated to the destination table."}
```

## 結果から分かること
サイズと ETag が同じでも、前回の移行より後に作られたオブジェクトは、上書きと判断されました。同じキーに同じ内容を書き直すバッチの再実行も、これに該当すると考えられます。復旧は、レポートの案内どおりにオブジェクトを削除して作り直せばできました。ただし、このときも変更していないパーティションのデータファイルが書き直されています。同じキーのまま削除して作り直す方法と、内容を変えて上書きする場合は、確認していません。

<br>

# 検証4 Complete で切り替える
## 手順
移行元と移行先の集計が一致していることを確認してから、Complete を実行します。その前後で移行先に `INSERT` します。最後に Sync も実行します。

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
次のように表示され完了しました。続けて表示されるテーブルの情報は省略します。

```text
00:22:16 completed: orders
```

### Complete 後の `INSERT` と集計
2回目の `INSERT` はエラーが表示されませんでした。直後の `compare` では移行先の `dt=2026-11-04` だけが501件になっています。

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
Complete の前後の結果はどちらも移行ジョブの想定どおりの動きでした。[移行の仕組みのドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)では、Complete の前の移行先について次のように説明されています。

> The table remains read-only until you complete the migration so that a later sync doesn't overwrite your changes.
>
> 日本語訳：後の Sync で利用者の変更が上書きされないように、移行を完了するまでテーブルは読み取り専用になります。

Complete の後については次の説明があります。

> After you complete a migration, no further migration operations are permitted.
>
> 日本語訳：移行を完了した後は、移行の操作はできません。

Complete 前の `INSERT` のエラーは権限不足のように見えますが、同じユーザーの同じ SQL が Complete 後は成功しました。読み取り専用の状態によるエラーと考えられます。Complete の後は Sync できないので、移行元に残った差分は Sync では反映できません。

<br>

# まとめ
検証の結果をドキュメントの説明との関係で整理します。

| 検証 | 結果 | ドキュメントの説明との関係 |
| --- | --- | --- |
| 追加 | 移行先に反映され、既存のデータファイルは変わらなかった | 説明どおり |
| 追加の繰り返し | レポートに過去に追加したファイルも載った | レポートは処理を試みたファイルの一覧。過去のファイルが対象になる条件の説明は見つからなかった |
| 削除 | 移行先に反映されたが、削除していないパーティションも書き直された | 反映は説明どおり。書き直しの範囲は説明と一致しないように見える |
| 上書き | 内容が同じでも Sync が失敗し、別のキーに作り直すと復旧した | 失敗は説明どおり。復旧方法はレポートのメッセージに沿ったもの |
| Complete | 前は書き込めず、後は書き込めて Sync はできなくなった | 説明どおり |

検証1〜4は、500行のファイル60個を3パーティションに置いた構成で確認した結果です。上書きの失敗は2回確認しましたが、そのほかの操作は1回ずつです。大きいデータでの挙動は確認していません。

<br>

# 運用上の考慮点
今回の結果から移行を運用する場合は次の点を考慮する必要があると考えます。根拠の欄の「ドキュメント」は、今回の検証では確認していない内容です。

| 場面 | 考慮点 | 根拠 |
| --- | --- | --- |
| 移行の計画 | 移行の間に同じキーへの上書きをする処理がないかを確認する。再実行で同じ内容を書き直す処理も対象になる | 検証3 |
| Sync の失敗 | `failureReason` が示すレポートで原因を確認する。上書きが原因の場合は、オブジェクトを削除して別のキーに作り直す。移行元を参照する処理に影響がないかも確認する | 復旧は検証3。ほかの処理への影響は確認していない |
| Sync の実行 | 1つの移行先テーブルで同時に実行できる Start または Sync は1つだけ。定期実行する場合は、前の実行の終了を確認してから次を始める | [ドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html) |
| 反映の確認 | 状態と統計値だけで判断せず、移行元と移行先の集計を比べる。書き換わったファイルは `$files` や `$snapshots` で確認する | 検証1、検証2 |
| 停止時間の見積もり | 今回の小さいデータでも Sync は1回約3〜4分かかり、多くは `planning` だった。削除や作り直しでは処理の範囲が広がることがあるので、実際のデータと変更の種類に近い条件で測る | 検証1〜3 |
| 切り替え | 移行元への書き込みを止めてから最後の Sync と確認をして、Complete する。Complete は取り消せず、後から Sync もできない | Complete 後の動きは検証4。書き込みの停止やジョブの切り替えを含む一連の手順は確認していない |
| 切り戻し | Complete の後に移行先へ書き込んだデータは、移行の操作では移行元に戻せない。切り戻しが必要になる場合の手順を先に決めておく | 移行の操作ができないことはドキュメントと検証4。書き戻しの方法は確認していない |
| 料金 | Sync が無料になるのは、移行ごとに最初の500回（開始から3か月以内）。定期実行の間隔と移行の期間から回数を見積もる | [料金ページ](https://aws.amazon.com/s3/pricing/)。実際の請求は確認していない |
| 保存するデータ量 | 削除や作り直しがあると書き直されたデータが残り、移行先が移行元より大きくなる可能性がある。移行の期間中に削除や上書きがある頻度を確認する | Appendix の実測。ストレージの使用量は測定していない |

<br>

# おわりに
本記事ではマネージド移行の Sync と Complete を確認しました。次の記事では、移行の前後のクエリ性能と、自動コンパクションを確認します。

<br>

# Appendix 移行前後のデータサイズ
検証で記録した値から移行元と移行先のデータサイズを比べます。どちらもデータファイルのサイズの合計で、次の方法で集計しました。

| 対象 | 集計に使った値 |
| --- | --- |
| 移行元 | オブジェクト互換性レポートの `result_message` にある、ファイルごとの `size` |
| 移行先 | メタデータテーブル `$files` の `file_size_in_bytes` |

移行先の値はその時点のテーブルを構成するデータファイルだけの合計です。Iceberg のメタデータファイルと、過去のスナップショットだけが参照するデータファイルは含みません。

## 移行直後
| テーブル | 移行元のファイル数とサイズ | 移行先のファイル数とサイズ | サイズの変化 |
| --- | --- | --- | --- |
| `orders`（30,000行） | 60個、865,951バイト（約846 KiB） | 3個、594,183バイト（約580 KiB） | 約31%減 |
| `orders_large`（1,200万行） | 600個、302,533,950バイト（約289 MiB） | 3個、129,078,673バイト（約123 MiB） | 約57%減 |

`orders_large` は検証1の「追加を繰り返した場合のレポート」で使ったテーブルで、値は Sync を実行する前のものです。環境を作り直して2回移行し、移行元と移行先のサイズは2回とも同じでした。

移行ではファイルの統合と再圧縮が同時に行われます。今回は移行元が Snappy 圧縮で、移行先の圧縮形式は指定していないのでデフォルトの zstd です。ファイル数が減った影響と圧縮形式が変わった影響は分けて測っていません。また2つのテーブルで減り方が違う理由も確認していません。この割合はデータの内容やファイルの分かれ方で変わると考えられるので、ほかのテーブルにそのまま当てはめることはできません。

## Sync の後
`orders` テーブルで、Sync のたびに記録した値は次のとおりです。

| 時点 | 移行元のファイル数とサイズ | 移行先のファイル数とサイズ | サイズの変化 |
| --- | --- | --- | --- |
| 移行直後 | 60個、865,951バイト | 3個、594,183バイト | 約31%減 |
| 検証1（追加） | 61個、880,416バイト | 4個、605,869バイト | 約31%減 |
| 検証2（削除） | 60個、866,028バイト | 4個、596,065バイト | 約31%減 |
| 検証3（作り直し） | 60個、866,028バイト | 5個、597,976バイト | 約31%減 |

テーブルを構成するデータの量は、移行元より小さいままでした。ただしこの値は、ストレージの使用量ではありません。

## 書き直しで移行元より大きくなるか
削除や作り直しの Sync では、データファイルが新しく書き込まれます。そこで `$files` に新しく現れたファイルのサイズを足していくと、次のようになります。

| 時点 | テーブルを構成するデータ | この間に新しく現れたデータ | 書き込まれたデータの累計 | 移行元に対する累計 |
| --- | --- | --- | --- | --- |
| 検証1（追加）の後 | 605,869バイト | 605,869バイト | 605,869バイト | 約0.69倍 |
| 検証2（削除）の後 | 596,065バイト | 584,379バイト | 1,190,248バイト | 約1.37倍 |
| 検証3（作り直し）の後 | 597,976バイト | 586,290バイト | 1,776,538バイト | 約2.05倍 |

1行目は、Start と追加の Sync で書き込まれた分です。削除の Sync を1回実行すると累計は移行元を超え、作り直しの Sync の後は約2倍になりました。1ファイルの削除や作り直しのたびに、テーブルのほぼ全体にあたるデータが書き込まれています。

古いファイルがいつ削除されるかについて、[テーブルのメンテナンスのドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)には次の説明があります。

> When a snapshot expires, Amazon S3 marks any objects referenced only by that snapshot as noncurrent. These noncurrent objects are deleted after the number of days specified by the `NoncurrentDays` property in your unreferenced file removal policy.
>
> 日本語訳：スナップショットが期限切れになると、Amazon S3 はそのスナップショットだけが参照するオブジェクトを非現行（noncurrent）にします。非現行のオブジェクトは、参照されないファイルの削除ポリシーの `NoncurrentDays` で指定した日数の後に削除されます。

移行で指定されるスナップショット管理の既定値は、最小保持数が3、最大保持期間が120時間（5日）です。非現行になってから削除されるまでの日数は[テーブルバケットの設定](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-table-buckets-maintenance.html)で、既定値は10日です。そのため既定値では、書き直しで使われなくなったファイルがすぐに削除されることはなく、15日程度は残る可能性があります。また[移行の仕組みのドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)には、移行中もスナップショット管理は有効で、参照されないファイルの削除は Complete まで無効だと書かれています。移行中に非現行のファイルが削除されるかは、確認した範囲では分かりませんでした。この場合はさらに長く残る可能性があります。

以上から、削除や作り直しを繰り返すと、移行先に残るデータが移行元より大きくなる可能性があります。今回はストレージの使用量と、古いファイルが削除される時期は測定していません。

## 保存料金の比較
データ量にかかる保存料金を、移行前の S3 と移行後の S3 Tables で比べます。2026年12月1日に確認した、東京リージョンの[料金](https://aws.amazon.com/s3/pricing/)は次のとおりです（最初の50TBの単価）。

| 保存先 | 1GB あたりの月額 |
| --- | --- |
| S3 Standard（移行元） | $0.025 |
| S3 Tables（移行先） | $0.0288 |

単価はリージョンで異なります。上の値は、AWS の公開料金表で確認した東京リージョン（ap-northeast-1）のものです。

S3 Tables の単価は S3 Standard より約15%高くなります。そのため保存料金が下がるのは、移行でデータサイズが約13%より多く減る場合です。

### 移行直後
今回の2つのテーブルに単価をかけると、どちらも単価の差を上回ってデータが減ったので、保存料金は下がる計算になりました。

| テーブル | データサイズの変化 | 保存料金の変化 | 移行元が1,024GBの場合の月額（S3 から S3 Tables） |
| --- | --- | --- | --- |
| `orders` | 約31%減 | 約21%減 | $25.60 から $20.24 |
| `orders_large` | 約57%減 | 約51%減 | $25.60 から $12.58 |

右端の列は、今回の減り方が1,024GBのデータでも同じだと仮定した計算です。

### 削除と作り直しの Sync の後
`orders` テーブルでは、書き直されたデータも含めると結果が変わります。次の表は、移行元のサイズと比べたものです。

| 数える範囲 | データサイズ | 保存料金 |
| --- | --- | --- |
| 現在のテーブルを構成するデータだけ | 約31%減 | 約21%減 |
| 削除の Sync の後までに書き込まれたデータすべて | 約37%増 | 約58%増 |
| 作り直しの Sync の後までに書き込まれたデータすべて | 約105%増（約2.05倍） | 約136%増（約2.36倍） |

2行目と3行目は、書き込まれたデータがすべて残り、S3 Tables の単価がかかると仮定した場合の値です。ストレージの使用量と請求額は測定していません。非現行のファイルに保存料金がかかるかも、料金ページとドキュメントで確認した範囲では記述が見つかりませんでした。

以上から、移行直後はデータが小さくなって保存料金が下がる計算でも、削除や作り直しを繰り返すと、書き直されたデータが残る間は移行元より高くなる可能性があります。移行先に残るデータの量は、移行の期間中に削除や上書きがある頻度に左右されると考えられます。

この比較は保存するデータ量にかかる料金だけを対象にしていて、リクエスト、オブジェクトの監視、移行の料金は含めていません。移行の期間中は移行元のデータも残るので、移行先の料金は移行元の料金に追加でかかります。

集計には次の SQL が使えます。移行先のテーブルで実行します。

```sql
SELECT count(*) AS files, sum(record_count) AS records, sum(file_size_in_bytes) AS bytes FROM "orders$files";
```

この SQL は集計の方法を示すもので、上の表の値は検証中に取得した `$files` の一覧を合計したものです。

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [DevelopersIO の検証記事（追加の Sync と Complete 前後の書き込みを確認しています）](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)
- [Maintenance for tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)
- [Maintenance for table buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-table-buckets-maintenance.html)
- [Amazon S3 の料金](https://aws.amazon.com/s3/pricing/)
- [Apache Iceberg Table Spec](https://iceberg.apache.org/spec/)
- [Running a table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-running.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
