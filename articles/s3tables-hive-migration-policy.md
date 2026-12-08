---
title: "S3 TablesのHive移行は不整合ファイルを事前に検出できるか"
emoji: "🔍"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の1日目の記事です。

# はじめに
Amazon S3 Tables で、AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）が提供されました。

https://aws.amazon.com/jp/blogs/news/amazon-s3-tables-now-offer-managed-migration-of-apache-hive-tables-to-apache-iceberg/

この機能は、AWS Glue Data Catalog に登録した Parquet 形式の Hive 外部テーブルをS3 Tables の Iceberg テーブルへ移したい場合に使えます。データのコピーや型の変換は S3 Tables の移行ジョブとして実行されるため、利用者が変換用の計算リソースを用意する必要はありません。移行元のテーブルは変更されず、移行ジョブの実行中も読み書きできます。

移行は大まかに次の流れで実施します。

1. Start で移行元を確認してから、移行先テーブルを作成してデータをコピーします。データをコピーする前に止めて、計画をレビューすることもできます。
2. Sync で前回以降の変更分をコピーします（任意で、何回でも実行できます）。
3. Complete で移行先を読み書きできる状態にします（取り消しはできません）。

コンソールを使った基本的な移行の流れは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)で紹介されています。

長く運用している Hive テーブルには、途中で列が増えたファイルや型の違うファイルが混ざっていることがあります。  
本記事では、このようなファイルが同じパーティションに混ざっている場合を対象に、Start の手順で次の2点を確認します。

移行ポリシーは、移行元のファイルと移行先のスキーマが合わない場合に、移行を失敗にするか、列を除いたり null を書き込んだりして移行するかを指定する設定です。

- データをコピーする前の計画レビューで不整合のあるファイルを見つけられるか
- 移行ポリシー（`fail` / `drop` / `setNull`）によって移行結果がどう変わるか

本記事はマネージド移行の検証を3つに分けたシリーズの1本目です。

1. 不整合ファイルの計画レビューと移行ポリシー（本記事）
2. [Sync による差分の追従と切り替え](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)
3. 移行前後のクエリ性能とコンパクション

<br>

# 結論
## 不整合ファイルは事前に検出できるか
**不整合は、その不整合があるファイルがサンプルに選ばれれば検出できます。選ばれなければ検出できません。**

サンプルとは計画レビューで型や列の確認に使われる1つのデータファイルです。そのため計画レビューで指摘がなくても、すべてのファイルに不整合がないとは判断できません。また `StartTableMigration` API にはサンプルを指定する引数がなく、確認した範囲のドキュメントではサンプルの選び方の説明も見つかりませんでした。

正常な5ファイルに不整合のある2ファイルを加え（各500行、1パーティション）、サンプルを変えながら計画レビューを3回実行した結果は次のとおりです。

| 不整合 | その不整合があるファイルがサンプルに選ばれた場合 | 選ばれなかった場合 |
| --- | --- | --- |
| 型の違い（`int` の列を INT64 で保持） | 検出できた | 検出できなかった |
| 定義にない列の追加 | 検出できた | 検出できなかった |

指摘がなかった回の移行を承認すると、移行の実行中に2つの不整合が検出されて失敗しました。

## 移行ポリシーで移行結果はどう変わるか
- `fail` では不整合のある2ファイルだけでなく、正常な5ファイルも移行されませんでした
- `drop` と `setNull` を指定すると、7ファイルすべてが移行されました
- `drop` では定義にない列が除かれ、`setNull` では型が違うファイルの500件の値が null になりました。移行の状態は成功で、失敗は0件でした

<br>

# 前提知識
検証結果を読むために必要な計画レビュー、移行ポリシー、移行レポートを説明します。

## 計画レビューとサンプルファイル
Start は移行元の確認と互換性レポートの出力を行う `planning`、データを変換してコミットする `migrating` の順に進みます。

計画レビューはデータをコピーする前に移行を止めて、互換性レポートを確認する機能です。`reviewMigrationPlan` を `true` にすると、`planning` の後の `pendingReview` で止まります。内容を確認して、移行を続けるか取り消すかを選びます。

ドキュメントでは、`planning` で型を確認する対象はGlue のテーブル定義とサンプルのデータファイルだと書かれています。本記事では、型の確認に使われるデータファイルをサンプルファイル（サンプル）と呼びます。

## 計画レビューの結果の読み方
`reviewMigrationPlan` を `true` にした場合、今回の検証では、結果が次の2通りになりました。

| `planning` の後の状態 | 意味 |
| --- | --- |
| `pendingReview` | 承認待ち。レポートを確認してから、承認するか取り消すかを選べる |
| `failed` | `planning` で移行を妨げる指摘が見つかった。承認待ちにはならず、データはコピーされない |

型の確認にはサンプルが使われるので、どのファイルがサンプルになったかで見つかる不整合が変わる可能性があります。そのため本記事では次の順で結果を確認します。

1. 状態：`pendingReview` と `failed` のどちらになったか
2. サンプル：テーブル互換性レポートの `schemaInference.sample` の行にあるファイルのキー
3. 指摘：同じレポートで、先頭の列（`finding_type`）が `invalid` の行があるか。ある場合は、どの列についてか

本記事で「検出できた」とはそのファイルの不整合が `invalid` の行としてレポートに出たことを指します。

## 移行ポリシーと移行先のスキーマ
移行ポリシーには次の2つの設定があります。どちらもデフォルトは `fail` で、後から変更できません。Sync でも同じ設定が使われます。

| 設定 | 対象 | `fail` の場合 | もう一方の値 |
| --- | --- | --- | --- |
| `unmatchedSourceFieldsPolicy` | 移行先のスキーマにない列 | 移行が失敗する | `drop` は列を除いて移行する |
| `incompatibleValuesPolicy` | 移行先の型で保持できない値 | 移行が失敗する | `setNull` は null を書き込む |

API の説明では`setNull` の場合、あるファイルの列の型が移行先の型と非互換だとそのファイルの列全体が null になります。この動作は検証3で確認します。

何が不整合になるかは、移行先のスキーマを基準に決まります。  
スキーマは、`StartTableMigration` API の `destinationTable.schema` で指定できます（指定方法は [API リファレンス](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_StartTableMigration.html)を参照してください）。  
指定しない場合は移行元から推定され、すべての列が null を許可する設定になります。本記事の検証では、スキーマを指定していません。

型の変換ルールでは`bigint` を `int` にするような型を狭める変換は非互換（Incompatible）に分類されます。ファイルの型が Glue の列の型と異なる場合にも、同じルールが適用されます。

## 移行レポート
移行の確認結果は指定したバケットに次の3種類のレポートとして出力されます。

| レポート | 出力されるタイミング | 主な内容 |
| --- | --- | --- |
| テーブル互換性レポート | `planning` の終了時 | テーブル定義とサンプルの確認結果、列ごとの型の変換 |
| オブジェクト互換性レポート | `planning` の終了時 | 移行元のファイルごとの、移行対象かどうか |
| オブジェクト移行レポート（object migration report） | Start や Sync の移行の終了時（`planning` で失敗した場合は出力されない） | ファイルごとの移行結果と、適用された変換 |

移行の状態を取得すると、互換性レポートにある移行を妨げる指摘の件数も `invalidFindings` で確認できます。

<br>

# 検証の準備
## 検証の全体像
このシリーズでは、移行の流れに沿って次の内容を確認します。本記事の範囲は、Start です。

| 対象 | 確認する内容 | 記事 |
| --- | --- | --- |
| Start | 不整合ファイルの計画レビューでの検出と移行ポリシーごとの移行結果 | 1本目（本記事） |
| Sync | ファイルの追加・削除・上書きの扱いと失敗からの復旧 | 2本目 |
| Complete | 移行先への切り替え | 2本目 |
| 移行の前後と Complete の後 | クエリ性能と自動コンパクション | 3本目 |

## 検証環境
検証コードは GitHub で公開しています。インフラは Terraform で作成し、移行の API は Python（boto3）から呼び出します。

https://github.com/handy-dd18/s3tables-hive-iceberg-migration

東京リージョン（ap-northeast-1）で、次のリソースを使います。

| リソース | 名前 |
| --- | --- |
| 移行元バケット | `hive-mig-src-<アカウントID>` |
| レポート用バケット | `hive-mig-report-<アカウントID>` |
| Glue データベース / テーブル | `hive_mig_db` / `orders_dirty` |
| テーブルバケット / 名前空間 | `hive-mig-dest` / `analytics` |
| 移行用 IAM ロール | `S3TablesMigrationRole` |

環境の作成手順はリポジトリの README を参照してください。Terraform は、2本目と3本目の記事で使うリソースもまとめて作成します。

:::message
Athena から移行先テーブルを参照するには、AWS 分析サービスとの統合（`s3tablescatalog` カタログ）が必要です。今回は Terraform でテーブルバケットを作成しただけでは有効にならず、移行先へのクエリが `CATALOG_NOT_FOUND` になりました。[ドキュメントの AWS CLI の手順](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-aws.html#integrate-cli)でカタログを作成しています。
:::

## スクリプトと引数
検証はリポジトリの [`policy.py`](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L81-L92) に操作名を指定して実行します。操作は1つずつ実行する形にしています。

```bash
python3 policy.py <操作> [引数]
```

| 操作 | 実行する内容 | 引数 |
| --- | --- | --- |
| `setup` | テストデータを作成して移行元に配置する | なし |
| `review` | 計画レビューを指定して Start を実行する | `--table <移行先テーブル名>`（省略可） |
| `approve` | 計画レビューで止まった移行を承認する | `<migrationId>`（必須） |
| `relaxed` | `drop` と `setNull` を指定して Start を実行する | なし |
| `touch-normal` | 正常な5ファイルを再アップロードする | なし |
| `touch-extra` | `extra_column.parquet` を再アップロードする | なし |

引数に指定する値は次のとおりです。

| 引数 | 指定する値 |
| --- | --- |
| `--table` | 移行ジョブが作成する移行先テーブルの名前。まだ存在しない名前を指定します。省略すると `orders_dirty_fail` になります。本記事では、2回目に `orders_dirty_fail_2`、3回目に `orders_dirty_fail_extra` を指定しました |
| `<migrationId>` | 承認する移行の ID。`review` を実行すると、最初の行に表示されます。状態が `pendingReview` の移行を指定します |

`review` の表示は次のようになります。この場合は、`e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4` が `<migrationId>` です。

```text
migrationId: e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4
23:27:30 planning
23:28:43 pendingReview
```

`review` と `relaxed` は同じ [Start の処理](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L151-L172) を使います。スクリプトは AWS CLI を実行せず、Python の boto3 から S3 Tables の API を呼び出します。実際に呼び出す内容は、各検証のコマンドの下に示します。

Start や承認の後は[10秒ごとに状態を取得](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L190-L203)し、`succeeded`、`failed`、`cancelled` のいずれかになるまで待ちます。`review` は `pendingReview` でも止まります。その後、出力されたレポートを手元の `results/reports/<migrationId>/` に [ダウンロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L206-L216)します。

## テストデータ
同じパーティション（`dt=2026-11-01`）に500行の Parquet ファイルを7個置きます。Glue テーブルでは`customer_id` を `int` で定義しています。

| ファイル | 内容 | order_id |
| --- | --- | --- |
| `part-000.parquet`〜`part-004.parquet` | Glue の定義どおり | 1〜2500 |
| `extra_column.parquet` | 定義にない `audit` 列がある | 2501〜3000 |
| `type_mismatch.parquet` | `customer_id` を INT64 で持つ | 3001〜3500 |

ファイルは Snappy で圧縮し、`s3://hive-mig-src-<アカウントID>/hive/orders_dirty/dt=2026-11-01/` に置きます。

### 列構成
正常なファイルとGlue テーブルの列は次のとおりです。`dt` はパーティション列で値は Parquet ファイルには含めずパスで表します。

| 列 | Glue テーブルの型 | Parquet ファイルの型 | 値 |
| --- | --- | --- | --- |
| `order_id` | `bigint` | INT64 | 上の表の範囲の連番 |
| `customer_id` | `int` | INT32 | 1〜10000 の乱数 |
| `amount` | `double` | DOUBLE | 100〜50000 の乱数（小数第2位まで） |
| `status` | `string` | STRING | `created`、`paid`、`shipped`、`cancelled` のいずれか |
| `ordered_at` | `timestamp` | TIMESTAMP（マイクロ秒、タイムゾーンなし） | `dt` の日の中の時刻 |
| `dt`（パーティション列） | `string` | なし | `2026-11-01` |

不整合のある2ファイルは次の点だけが異なります。

| ファイル | 正常なファイルとの違い |
| --- | --- |
| `extra_column.parquet` | STRING の `audit` 列を追加（値はすべて `batch-x`） |
| `type_mismatch.parquet` | `customer_id` が INT32 ではなく INT64 |

`type_mismatch.parquet` の `customer_id` は 1〜10000 の値で、すべて `int` の範囲に収まります。定義は、[列の型](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L8-L14)、[値の生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/datagen.py#L17-L25)、[7ファイルの生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L15-L27)、[Glue テーブル](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/terraform/glue.tf#L1-L51)を参照してください。

### テストデータの配置

```bash
python3 policy.py setup
```

このコマンドは次の処理を順に実行します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L30-L35)）。

1. 7つのファイルを手元の `data/orders_dirty/` に作成する
2. 移行元バケットにキーの並び順で [アップロード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L50-L56)する（`extra_column.parquet` が最初、`type_mismatch.parquet` が最後）
3. Athena で `MSCK REPAIR TABLE orders_dirty` を実行し、パーティションを登録する
4. Athena で移行元を次の SQL で集計する

```sql
SELECT count(*), count(customer_id), sum(amount) FROM orders_dirty;
```

| `count(*)` | `count(customer_id)` | `sum(amount)` |
| --- | --- | --- |
| 3500 | 3500 | 8.536022414000005E7 |

`sum(amount)` はこの後の比較には使っていません。

型の違うファイルがあってもクエリは成功し、`customer_id` は3,500件すべて値がありました。

## 検証の流れ
本記事では次の3つを順に説明します。

| 検証 | 確認すること | 移行ポリシー | サンプルになったファイル |
| --- | --- | --- | --- |
| 検証1 | 計画レビューで不整合を検出できるか | `fail` | 1回目は `type_mismatch.parquet`、2回目は `part-004.parquet`、3回目は `extra_column.parquet` |
| 検証2 | 指摘がない状態から移行すると、どうなるか | `fail` | `part-004.parquet`（検証1の2回目の移行を承認） |
| 検証3 | 移行結果がどう変わり、何が失われるか | `drop` と `setNull` | `type_mismatch.parquet` |

実際には掲載順とは異なる次の順で実行しました。

| 順 | 本記事の該当箇所 | 実行したコマンド |
| --- | --- | --- |
| 1 | 検証1「型の違うファイルがサンプルの場合」 | `python3 policy.py review` |
| 2 | 検証3 | `python3 policy.py relaxed` |
| 3 | 検証1「正常なファイルがサンプルの場合」の準備 | `python3 policy.py touch-normal` |
| 4 | 検証1「正常なファイルがサンプルの場合」 | `python3 policy.py review --table orders_dirty_fail_2` |
| 5 | 検証2 | `python3 policy.py approve <migrationId>`（4で表示された ID を指定） |
| 6 | 検証1「列を追加したファイルがサンプルの場合」 | `python3 policy.py touch-extra` の後に `python3 policy.py review --table orders_dirty_fail_extra` |

検証3を先に実行したのは、3でファイルを再アップロードするとサンプルが変わる可能性があるためです。6は、1〜5の後に環境を削除し、同じコードとテストデータで作り直して、`setup` を実行してから行いました。

<br>

# 検証1 計画レビューで不整合を検出できるか
データをコピーする前の計画レビューで不整合のあるファイルを見つけられるかを確認します。型を確認する対象がサンプルなので、検証前はサンプル以外のファイルにある型の違いは `pendingReview` の時点で分からない可能性があると考えていました。

移行ポリシーはデフォルトの `fail` のまま、`reviewMigrationPlan` を `true` にして移行を開始します。

```bash
python3 policy.py review
```

このコマンドを実行すると、次の `StartTableMigration` API が呼び出されます。

```python
boto3.client("s3tables", region_name="ap-northeast-1").start_table_migration(
    roleARN="arn:aws:iam::<アカウントID>:role/S3TablesMigrationRole",
    destinationTable={
        "tableBucketARN": "arn:aws:s3tables:ap-northeast-1:<アカウントID>:bucket/hive-mig-dest",
        "namespace": "analytics",
        "name": "orders_dirty_fail",  # --table で指定した名前
    },
    sourceType="glueTable",
    source={"glueTable": {
        "catalogId": "<アカウントID>",
        "databaseName": "hive_mig_db",
        "tableName": "orders_dirty",
    }},
    reviewMigrationPlan=True,  # 計画レビューを指定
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

移行ポリシー（`dataMigration.migrationPolicies`）は指定していないので、デフォルトの `fail` になります。レスポンスの `migrationId` を表示した後は、`get_table_migration(migrationId=...)` で状態を確認します。状態が止まった後に、移行先を `SELECT count(*) FROM orders_dirty_fail` で確認します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L38-L40)）。移行先への SQL は、Athena のカタログ `s3tablescatalog/hive-mig-dest`、データベース `analytics` で実行します。2回目と3回目の `review` で変わるのは、`name` の値だけです。

## 型の違うファイルがサンプルの場合
### 状態
計画レビューを指定しましたが、承認待ち（`pendingReview`）にはならず、開始から約1分で `failed` になりました。状態を取得した結果には、失敗の理由が次のように入っていました。

```json
"failureReason": {
  "code": "sourceNotSupported",
  "detail": "UNSUPPORTED_COLUMNS"
}
```

この値だけでは、どのファイルのどの列が問題なのかは分かりません。そこで、レポートを確認します。取得できたのはテーブル互換性レポートだけで、手元の `results/reports/<migrationId>/table-compatibility-report/v1/report.csv` に保存されます。

### レポート
以降の抜粋では読みやすいように CSV の引用符を省き、長い部分を `...` に置き換えています。アカウント ID は伏せています。

```text
finding_type,finding_category,finding_subcategory,details
informational,metadata,schemaInference.sample,{"bucket":"hive-mig-src-<アカウントID>","key":"hive/orders_dirty/dt%3D2026-11-01/type_mismatch.parquet",...}
invalid,metadata,schemaValidation.sample,{"errorCode":"schemaIncompatible",...,"transformations":{"Incompatible:Int64ToInt32":[{"fId":2}]}}
invalid,metadata,schemaTransformation.incompatible,{"findingDescription":"...","fName":"customer_id","fId":2,"sourceType":"int","sampleFileType":"INT64",...}
```

| 行 | 分かること |
| --- | --- |
| 1つ目（`schemaInference.sample`） | サンプルは `type_mismatch.parquet`。型の違うファイルがサンプルになった場合の結果だと確認できる |
| 2つ目（`schemaValidation.sample`） | サンプルの確認で問題が見つかった（`invalid`） |
| 3つ目（`schemaTransformation.incompatible`） | 問題の列は `customer_id`。Glue の型は `int` で、サンプルの型は INT64 |

3つ目の行の `findingDescription` は、次の内容でした。

> Converting the sample file's type to the destination type can change or lose values, and incompatibleValuesPolicy is fail. Set incompatibleValuesPolicy to setNull, define a type in the request schema that keeps every value of the sample file's type, or rewrite the source objects.
>
> 日本語訳：サンプルファイルの型を移行先の型に変換すると、値が変わったり失われたりする可能性があり、`incompatibleValuesPolicy` は `fail` です。`incompatibleValuesPolicy` を `setNull` にするか、サンプルファイルの型のすべての値を保持できる型をリクエストのスキーマで定義するか、移行元のオブジェクトを書き直してください。

このように型の違うファイルがサンプルになった場合は、型の違いを検出できました。一方、`extra_column.parquet` の `audit` 列についての指摘はありませんでした。サンプルの `type_mismatch.parquet` には、`audit` 列がありません。

## 正常なファイルがサンプルの場合
1回目は7ファイルのうち `type_mismatch.parquet` を最後にアップロードしていました。そこで、サンプルに使われるファイルを変えて確認するために、ファイルの内容は変えずに正常な5ファイルを同じキーへ再アップロードし（最後は `part-004.parquet`）、別の移行先テーブル名でもう一度実行しました。

```bash
python3 policy.py touch-normal
python3 policy.py review --table orders_dirty_fail_2
```

`touch-normal` は、`setup` で手元に作成した `part-000.parquet`〜`part-004.parquet` を、この順に同じキーへアップロードします（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L49-L54)）。2行目は、移行先テーブル名を `orders_dirty_fail_2` にして、1回目と同じ処理を実行します。

### 状態
2行目の `review` を実行すると、次のように表示されました。今回は約1分で、承認待ちの `pendingReview` になりました。

```text
migrationId: e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4
23:27:30 planning
23:28:43 pendingReview
```

1行目の `migrationId` は、Start の API を呼び出すと発行される移行の ID です。検証2で、この移行を承認するときに指定します。

### テーブル互換性レポート
`results/reports/e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4/table-compatibility-report/v1/report.csv` の抜粋です。

```text
finding_type,finding_category,finding_subcategory,details
informational,metadata,schemaInference.sample,{"bucket":"hive-mig-src-<アカウントID>","key":"hive/orders_dirty/dt%3D2026-11-01/part-004.parquet",...}
informational,metadata,schemaValidation.sample,{"message":"Schema validation passed.","transformations":{}}
informational,metadata,schemaTransformation.lossless,{"findingDescription":"...","fName":"customer_id","fId":2,"sourceType":"int","sampleFileType":"INT32",...}
```

| 行 | 分かること |
| --- | --- |
| 1つ目（`schemaInference.sample`） | サンプルは `part-004.parquet`。1回目と違い、正常なファイルが使われた |
| 2つ目（`schemaValidation.sample`） | `Schema validation passed.`（スキーマの確認に合格した） |
| 3つ目（`schemaTransformation.lossless`） | `customer_id` はサンプルでは INT32 で、値を失わずに変換できる（`lossless`） |

抜粋していない列の行もすべて `lossless` で、`invalid` の行は1つもありませんでした。

### オブジェクト互換性レポート
こちらは移行元のファイルごとの結果でヘッダー行はありません。列は左から、バケット、キー、バージョン ID、状態、指摘の3項目、ファイルの情報です。7行のうち、サンプルと不整合のある2ファイルの行を抜粋します。キーは、ファイル名の部分だけにしています。

```text
hive-mig-src-<アカウントID>,.../part-004.parquet,null,planned,,,,{"size":14447,...}
hive-mig-src-<アカウントID>,.../extra_column.parquet,null,planned,,,,{"size":14684,...}
hive-mig-src-<アカウントID>,.../type_mismatch.parquet,null,planned,,,,{"size":14534,...}
```

不整合のある2ファイルも、正常なファイルと同じ `planned`（移行の対象）です。指摘の3項目は空です。残りの4行も同じでした。

### 指摘の件数と移行先
状態を取得した結果には、指摘がある場合に `invalidFindings` という項目が入ります。1回目と今回の、テーブル互換性レポートの部分は次のとおりです。

```text
1回目: "tableCompatibilityReport": { "prefix": "...", "key": "...", ..., "invalidFindings": { "metadata": 2 } }
今回 : "tableCompatibilityReport": { "prefix": "...", "key": "...", ... }
```

今回は `invalidFindings` の項目がありません。また、`review` が移行先で実行した `SELECT count(*)` の結果は0件でした。移行先テーブルは作成されていますが、データはまだコピーされていません。

`type_mismatch.parquet` と `extra_column.parquet` は移行元に残ったままですが、どのレポートにも指摘はありませんでした。つまり、サンプルが正常なファイルの場合は、2つの不整合を検出できませんでした。

## 列を追加したファイルがサンプルの場合
定義にない列があるファイルをサンプルにするため、環境を作り直してテストデータを用意した後、`extra_column.parquet` だけを同じキーへ再アップロードしました。

```bash
python3 policy.py setup
python3 policy.py touch-extra
python3 policy.py review --table orders_dirty_fail_extra
```

`touch-extra` は、`extra_column.parquet` だけを同じキーへアップロードします（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L57-L62)）。`review` では、移行先テーブル名を `orders_dirty_fail_extra` にします。

### 状態
承認待ち（`pendingReview`）にはならず、約50秒で `failed` になりました。`failureReason` は、型の違うファイルがサンプルの場合と同じです。

### レポート
取得できたのは今回もテーブル互換性レポートだけでした。

```text
finding_type,finding_category,finding_subcategory,details
informational,metadata,schemaInference.sample,{"bucket":"hive-mig-src-<アカウントID>","key":"hive/orders_dirty/dt%3D2026-11-01/extra_column.parquet",...}
informational,metadata,schemaTransformation.lossless,{"findingDescription":"...","fName":"customer_id","fId":2,"sourceType":"int","sampleFileType":"INT32",...}
invalid,metadata,schemaValidation.sample,{"findingDescription":"...","fName":"audit","fId":null,"sourceType":null,"sampleFileType":"STRING",...}
```

| 行 | 分かること |
| --- | --- |
| 1つ目（`schemaInference.sample`） | サンプルは `extra_column.parquet` |
| 2つ目（`customer_id`） | サンプルでは INT32 なので、型の指摘はない |
| 3つ目（`audit`） | `invalid`。サンプルにある `audit` 列は、Glue テーブルの定義にない |

3つ目の行の `findingDescription` は次の内容でした。

> The destination schema has no column for this column of the sample file, and unmatchedSourceFieldsPolicy is fail. Set unmatchedSourceFieldsPolicy to drop, add the column to the AWS Glue table, or rewrite the source objects without it.
>
> 日本語訳：移行先のスキーマには、サンプルファイルのこの列に対応する列がなく、`unmatchedSourceFieldsPolicy` は `fail` です。`unmatchedSourceFieldsPolicy` を `drop` にするか、AWS Glue テーブルに列を追加するか、この列を除いて移行元のオブジェクトを書き直してください。

列の追加は検出できましたが、サンプルではない `type_mismatch.parquet` の型の違いは検出されていません。また、移行先テーブルを参照すると `TABLE_NOT_FOUND` になりました。

## 結果から分かること
型の違いと定義にない列は、どちらもそのファイルがサンプルになった回では検出できました。サンプル以外だった回では検出できず、検証前に考えていたとおりでした。

| 回 | サンプル | 型の違い | 定義にない列 | 結果の状態 |
| --- | --- | --- | --- | --- |
| 1回目 | `type_mismatch.parquet` | 検出 | 指摘なし | `failed` |
| 2回目 | `part-004.parquet` | 指摘なし | 指摘なし | `pendingReview` |
| 3回目 | `extra_column.parquet` | 指摘なし | 検出 | `failed` |

3回とも最後にアップロードしたファイルがサンプルに選ばれています。ただし、確認は3回だけでサンプルの選び方が仕様として決まっているかは分かりません。3回目に選ばれた `extra_column.parquet` は、キーの並び順では7ファイルの先頭です。2回目の `part-004.parquet` も並び順の最後ではありません。そのため、単純に並び順の最後を選んでいるわけではなさそうです。

<br>

# 検証2 fail ポリシーで移行する
検証1の2回目は指摘がない状態で `pendingReview` になりました。この移行を、`fail` ポリシーのまま実行した場合の結果を確認します。

## 手順
指摘のない状態で移行を承認します。承認する移行は`migrationId` で指定します。この ID は検証1「正常なファイルがサンプルの場合」で `python3 policy.py review --table orders_dirty_fail_2` を実行したときに、1行目に表示されたものです。

```text
migrationId: e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4    ← この値を approve に指定する
23:27:30 planning
23:28:43 pendingReview
```

```bash
python3 policy.py approve e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4
```

ID は移行を開始するたびに変わるので、手元の `review` で表示された値を指定してください。このコマンドは、次の処理を実行します（[コマンド](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L43-L45)、[承認の処理](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/common.py#L185-L187)）。

1. 次の `UpdateTableMigration` API を呼び出し、移行を承認する
2. 移行が終わるまで待つ
3. 移行先を SQL で確認する

承認で呼び出す内容は次のとおりです。

```python
boto3.client("s3tables", region_name="ap-northeast-1").update_table_migration(
    migrationId="e0dfc222-4dfb-4f55-ada4-cde50bfe8ca4",  # approve の引数
    requestedState="queued",  # 承認。取り消す場合は "cancelled"
)
```

移行後の確認に使う SQL は次のとおりです。

```sql
SELECT count(*), min(order_id), max(order_id) FROM orders_dirty_fail_2;
```

## 結果
`queued`、`migrating` と進み、承認から約1分で `failed` になりました。`failureReason` のコードは `objectMigrationReport` です。移行できたファイルは0件、失敗は7件で、移行先も0件でした。失敗の7件には、`error_code` が `skipped` の5件も含まれます。

オブジェクト移行レポートの内容は次のとおりです。

| ファイル | `error_code` | 内容 |
| --- | --- | --- |
| `extra_column.parquet` | `schemaIncompatible` | `Fail:UnmatchedSourceFields`（`audit`） |
| `type_mismatch.parquet` | `schemaIncompatible` | `Incompatible:Int64ToInt32`（500件） |
| `part-000.parquet`〜`part-004.parquet` | `skipped` | 同じグループの別のファイルが失敗したため、移行されなかった |

正常なファイルのメッセージは次のとおりです。

> S3 Tables didn't migrate this object because another object in its group failed. Fix the failed object, and then run a sync. Cause: schemaIncompatible.
>
> 日本語訳：同じグループの別のオブジェクトが失敗したため、S3 Tables はこのオブジェクトを移行しませんでした。失敗したオブジェクトを修正してから、Sync を実行してください。原因：`schemaIncompatible`。

## 結果から分かること
計画レビューで指摘がなくても、移行は失敗しました。不整合のある2ファイルは、移行の実行時に検出されています。

ドキュメントには失敗した移行でもコミット済みのデータは移行先に残るとあります。今回はコミットされたデータがなく、正常なファイルの分も移行されませんでした。何を単位とした「グループ」なのかは、レポートからは分かりませんでした。今回の7ファイルは同じパーティションにあるため、複数のパーティションがある場合の挙動は未確認です。

なお、この移行の `hasValidPlan`（計画の段階で実行できる移行の計画が作られたかを示す値）は `true` でした。レポートのメッセージでは、失敗したファイルを直してから Sync を実行するように案内されています。本記事では、Sync での再開は試していません。

<br>

# 検証3 drop と setNull で移行する
不整合があっても移行を続ける設定にすると、移行結果がどう変わるかを確認します。

## 手順
検証1と同じ移行元をポリシーを変えて別のテーブルに移行します。実行したのは検証1の1回目の直後（正常なファイルを再アップロードする前）で、サンプルは `type_mismatch.parquet` です。計画レビューでは止めていません。

```bash
python3 policy.py relaxed
```

このコマンドは検証1の `review` と同じ `start_table_migration` を呼び出します。違うのは次の3点でほかの引数は同じです。

```python
    destinationTable={..., "name": "orders_dirty_relaxed"},
    reviewMigrationPlan=False,  # 計画レビューで止めない
    dataMigration={"migrationPolicies": {
        "unmatchedSourceFieldsPolicy": "drop",
        "incompatibleValuesPolicy": "setNull",
    }},
```

呼び出しのコードは次のリンクで確認できます（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/8b23a309b4a42cd49dbfb1b010858a9b170df60e/policy.py#L65-L78)）。移行後に、`DESCRIBE orders_dirty_relaxed` で列を確認し、次の SQL でファイルごとに割り当てた `order_id` の範囲を使って集計します。

```sql
SELECT CASE WHEN order_id <= 2500 THEN 'normal'
            WHEN order_id <= 3000 THEN 'extra_column'
            ELSE 'type_mismatch' END AS source_file,
       count(*) AS cnt,
       count(customer_id) AS non_null_customer_id
FROM orders_dirty_relaxed
GROUP BY 1 ORDER BY 1;
```

## 結果
約1分45秒で `succeeded` になり、7ファイルすべてが移行されました。ファイルごとに割り当てた `order_id` の範囲で、移行先を集計した結果は次のとおりです。

| ファイル | 件数 | `customer_id` が null でない件数 |
| --- | --- | --- |
| 正常（5個） | 2500 | 2500 |
| `extra_column.parquet` | 500 | 500 |
| `type_mismatch.parquet` | 500 | **0** |

移行先テーブルに `audit` 列はありません。オブジェクト移行レポートには、適用された変換がファイルごとに記録されていました。

| ファイル | `result_message` の `transformations` |
| --- | --- |
| `extra_column.parquet` | `{"Drop:UnmatchedSourceFields":["audit"]}` |
| `type_mismatch.parquet` | `{"Incompatible:Int64ToInt32":[{"fId":2,"n":500}]}` |
| 正常（5個） | なし |

移行元と移行先を比べると、次のようになります。

| Athena での読み取り先 | 件数 | `customer_id` が null でない件数 |
| --- | --- | --- |
| 移行元の Hive テーブル | 3500 | 3500 |
| 移行先の Iceberg テーブル | 3500 | 3000 |

## 結果から分かること
`type_mismatch.parquet` の値はすべて `int` の範囲内でしたが、500件すべてが null になりました。これは、列の型が非互換なファイルでは列全体が null になる、という API の説明と合う結果です。値が範囲内かどうかを確認しても、null になるかは判断できません。

テーブル互換性レポートには、サンプルと同じ形式でこの列を保存しているファイルには null を書き込む、という説明もありました。ただし、対象になるファイルと件数は、このレポートには示されていませんでした。

件数は一致していて、移行の状態は `succeeded`、`objectsFailedMigration` は0です。件数と状態だけを確認していると、値が失われたことに気づけません。

<br>

# まとめ
3つの検証の結果をファイルごとにまとめます。

## 計画レビューの結果（検証1）

| ファイル | そのファイルがサンプルに選ばれた場合 | 選ばれなかった場合 |
| --- | --- | --- |
| 正常（5個） | 指摘なし | 指摘なし |
| `extra_column.parquet` | 検出 | 指摘なし |
| `type_mismatch.parquet` | 検出 | 指摘なし |

## 移行の結果（検証2と検証3）
検証2と検証3では、2つの移行ポリシーを次のように指定しました。

| 移行ポリシー | 検証2（デフォルト） | 検証3 |
| --- | --- | --- |
| `unmatchedSourceFieldsPolicy`（移行先にない列の扱い） | `fail` | `drop` |
| `incompatibleValuesPolicy`（移行先の型で保持できない値の扱い） | `fail` | `setNull` |

ファイルごとの移行結果は次のとおりです。

| ファイル | 検証2：どちらも `fail` | 検証3：`drop` と `setNull` |
| --- | --- | --- |
| 正常（5個） | 移行されなかった（`skipped`） | すべて移行された |
| `extra_column.parquet` | 失敗し、移行されなかった | `audit` 列を除いて移行された |
| `type_mismatch.parquet` | 失敗し、移行されなかった | `customer_id` を null にして移行された |

検証2は、正常なファイルがサンプルになり指摘がなかった移行を承認した結果です。検証3では `type_mismatch.parquet` がサンプルでした。

この結果から移行する場合は次の点に注意が必要だと考えます。

- 計画レビューを通過しても移行できるとは限りません。今回は指摘がない状態で承認した移行が失敗しました。全ファイルのスキーマは別の方法で確認する必要があります
- 移行元のクエリが成功しても移行できるとは限りません。Athena で読めたファイルが移行では非互換と判定されました。
- `setNull` を使う場合はオブジェクト移行レポートと列ごとの値の確認が必要です。移行元と移行先で件数に加えて、列ごとの null でない件数や集計値を比べます。

いずれも、500行のファイル7個を1つのパーティションに置いた構成で確認した結果です。移行元の読み取りは Athena だけを確認しました。範囲外の値、ほかの型の組み合わせ、複数パーティションは確認していません。

<br>

# おわりに
本記事では、マネージド移行の Start を対象に不整合ファイルの計画レビューと移行ポリシーを確認しました。次の記事では、Sync でファイルの追加・削除・上書きがどう扱われるかと、Complete による切り替えを確認します。

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Data type mappings for table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-data-type-mappings.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
- [StartTableMigration（API リファレンス）](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_StartTableMigration.html)
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
- [Integrating Amazon S3 Tables with AWS analytics services](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-aws.html)
