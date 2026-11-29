---
title: "S3 TablesのHive→Iceberg移行：不整合ファイルは事前レビューで見つかるのか"
emoji: "🔍"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
<!--
執筆メモ（公開前に削除）
- 「（検証後に記載）」を結果で置き換える。想定と違った点は、そのまま違ったと書く
- 画像は /images/s3tables-hive-migration-policy/ に置く
- シリーズの他の記事のURLは公開後に差し込む
-->

# はじめに
Amazon S3 Tables で、AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）が提供されました。

https://aws.amazon.com/jp/blogs/news/amazon-s3-tables-now-offer-managed-migration-of-apache-hive-tables-to-apache-iceberg/

長く運用している Hive テーブルには、途中で列が増えたファイルや、型の違うファイルが混ざっていることがあります。
本記事では、そのようなファイルがある場合に、次の2点を確認します。

- 移行計画のレビュー（データのコピー前に止めてレポートを確認する機能）で、不整合のあるファイルを事前に見つけられるか
- 移行ポリシー（`fail` / `drop` / `setNull`）によって、移行結果がどう変わるか

基本的な移行の流れは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でコンソールを使って紹介されています。本記事では、同記事で扱われていない計画レビューと移行ポリシーを、AWS CLI で確認します。

本記事は、マネージド移行を検証するシリーズの1本目です。

1. 不整合ファイルの事前レビューと移行ポリシー（本記事）
2. Sync による差分の追従と切り替え
3. 移行前後のクエリ性能とコンパクション

<br>

# 移行の流れと移行ポリシー
移行は3段階で進みます。移行元のデータはコピーされるだけで、移行元テーブルは変更されません。

| 段階 | 内容 |
| --- | --- |
| Start | 移行先テーブルを作成し、データをコピーする |
| Sync | 前回以降の変更分をコピーする（任意、何回でも可） |
| Complete | 移行先を読み書き可能にする（取り消し不可） |

Start は `planning`（移行元の確認と互換性レポートの出力）、`migrating`（変換してコミット）の順に進みます。`reviewMigrationPlan` を指定すると、`planning` の後の `pendingReview` で止まります。

ここで注意したいのは、`planning` で型を確認する対象が、Glue のテーブル定義とサンプルのデータファイルだとドキュメントに書かれている点です。サンプル以外のファイルにある型の違いは、`pendingReview` の時点では分からない可能性があります。

移行ポリシーには2つの設定があります。どちらもデフォルトは `fail` で、Start の後には変更できません。

| 設定 | 対象 | 指定できる値 |
| --- | --- | --- |
| `unmatchedSourceFieldsPolicy` | 移行先のスキーマにない列 | `fail`：そのファイルを失敗にする / `drop`：列を除いて移行する |
| `incompatibleValuesPolicy` | 移行先の型に変換できない nullable の列 | `fail`：移行を失敗にする / `setNull`：null で書き込む |

型の変換ルールでは、`bigint` を `int` にするような型を狭める変換は非互換（Incompatible）に分類されます。ファイルの型が Glue の列の型と異なる場合にも、同じルールが適用されます。

<br>

# 前提条件
- 東京リージョン（ap-northeast-1）で検証します
- 移行元、テーブルバケット、レポート用バケットは、同じアカウント・同じリージョンに置く必要があります
- AWS CLI v2 は `aws s3tables start-table-migration help` が実行できるバージョンを使います
- Python 3 と `pyarrow` を使います
- Athena のクエリ結果の出力先は設定済みとします
- Lake Formation で権限を管理しているアカウントでは、移行先テーブルを参照するユーザーへの権限付与が別途必要です

<br>

# 検証環境の準備
## 構成
（検証後に構成図を記載）

| リソース | 名前 |
| --- | --- |
| 移行元バケット | `hive-mig-src-<アカウントID>` |
| レポート用バケット | `hive-mig-report-<アカウントID>` |
| Glue データベース / テーブル | `hive_mig_db` / `orders_dirty` |
| テーブルバケット / 名前空間 | `hive-mig-dest` / `analytics` |
| 移行用 IAM ロール | `S3TablesMigrationRole` |

<br>

## 変数とバケット
以降のコマンドで使う変数です。シリーズの2本目と3本目でも同じ値を使います。

```bash
export AWS_REGION=ap-northeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export SRC_BUCKET=hive-mig-src-${ACCOUNT_ID}
export REPORT_BUCKET=hive-mig-report-${ACCOUNT_ID}
export GLUE_DB=hive_mig_db
export TABLE_BUCKET=hive-mig-dest
export NAMESPACE=analytics
export ROLE_NAME=S3TablesMigrationRole

aws s3 mb s3://${SRC_BUCKET}
aws s3 mb s3://${REPORT_BUCKET}

export TABLE_BUCKET_ARN=$(aws s3tables create-table-bucket \
  --name ${TABLE_BUCKET} --query arn --output text)
aws s3tables create-namespace \
  --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE}
```

Athena から移行先をクエリするため、S3 コンソールのテーブルバケットの画面で、AWS 分析サービスとの統合を有効にします。

<br>

## 移行用 IAM ロール
移行ジョブは、`migration.s3tables.amazonaws.com` が IAM ロールを引き受けて実行します。ポリシーは[ドキュメントの例](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)から KMS 関連の権限を除き、今回のリソースに合わせました。

:::details IAM ロールを作成するコマンド
```bash
cat > trust-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "migration.s3tables.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {
        "aws:SourceAccount": "${ACCOUNT_ID}",
        "aws:SourceArn": "${TABLE_BUCKET_ARN}"
      }
    }
  }]
}
EOF

cat > permission-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadSourceTableMetadata",
      "Effect": "Allow",
      "Action": ["glue:GetTable", "glue:GetPartitions", "glue:GetColumnStatisticsForPartition"],
      "Resource": [
        "arn:aws:glue:${AWS_REGION}:${ACCOUNT_ID}:catalog",
        "arn:aws:glue:${AWS_REGION}:${ACCOUNT_ID}:database/${GLUE_DB}",
        "arn:aws:glue:${AWS_REGION}:${ACCOUNT_ID}:table/${GLUE_DB}/*"
      ]
    },
    {
      "Sid": "ListSourceBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::${SRC_BUCKET}"
    },
    {
      "Sid": "ReadSourceObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::${SRC_BUCKET}/hive/*"
    },
    {
      "Sid": "WriteReports",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${REPORT_BUCKET}/migration-reports/*"
    },
    {
      "Sid": "CreateDestinationTable",
      "Effect": "Allow",
      "Action": ["s3tables:CreateTable", "s3tables:TagResource", "s3tables:PutTableEncryption", "s3tables:PutTableStorageClass"],
      "Resource": "${TABLE_BUCKET_ARN}"
    },
    {
      "Sid": "WriteDestinationTable",
      "Effect": "Allow",
      "Action": [
        "s3tables:GetTable", "s3tables:GetTableMetadataLocation", "s3tables:UpdateTableMetadataLocation",
        "s3tables:GetTableData", "s3tables:PutTableData", "s3tables:PutTableMaintenanceConfiguration"
      ],
      "Resource": "${TABLE_BUCKET_ARN}/table/*"
    }
  ]
}
EOF

export ROLE_ARN=$(aws iam create-role --role-name ${ROLE_NAME} \
  --assume-role-policy-document file://trust-policy.json \
  --query Role.Arn --output text)
aws iam put-role-policy --role-name ${ROLE_NAME} \
  --policy-name S3TablesMigrationPolicy \
  --policy-document file://permission-policy.json
```
:::

移行を実行するユーザー側にも、`s3tables:StartTableMigration` などの移行 API の権限と、このロールに対する `iam:PassRole` が必要です。

<br>

## 不整合を含むテストデータ
500行の Parquet ファイルを7個作ります。

| ファイル | 内容 | order_id |
| --- | --- | --- |
| `part-000`〜`part-004` | Glue の定義どおり | 1〜2500 |
| `extra_column` | 定義にない `audit` 列がある | 2501〜3000 |
| `type_mismatch` | `int` の `customer_id` を int64 で持つ | 3001〜3500 |

:::details gen_data.py
```python:gen_data.py
import os
import random
from datetime import datetime, timedelta

import pyarrow as pa
import pyarrow.parquet as pq

random.seed(0)
STATUSES = ["created", "paid", "shipped", "cancelled"]
SCHEMA = pa.schema([
    ("order_id", pa.int64()),
    ("customer_id", pa.int32()),
    ("amount", pa.float64()),
    ("status", pa.string()),
    ("ordered_at", pa.timestamp("us")),
])

def make_rows(start_id, n, dt):
    base = datetime.strptime(dt, "%Y-%m-%d")
    return {
        "order_id": list(range(start_id, start_id + n)),
        "customer_id": [random.randint(1, 10000) for _ in range(n)],
        "amount": [round(random.uniform(100, 50000), 2) for _ in range(n)],
        "status": [random.choice(STATUSES) for _ in range(n)],
        "ordered_at": [base + timedelta(seconds=random.randint(0, 86399)) for _ in range(n)],
    }

def write(path, rows, schema=SCHEMA):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    pq.write_table(pa.table(rows, schema=schema), path, compression="snappy")

if __name__ == "__main__":
    dt = "2026-11-01"
    d = f"out/orders_dirty/dt={dt}"
    for i in range(5):
        write(f"{d}/part-{i:03d}.parquet", make_rows(1 + i * 500, 500, dt))

    rows = make_rows(2501, 500, dt)
    rows["audit"] = ["batch-x"] * 500
    write(f"{d}/extra_column.parquet", rows, SCHEMA.append(pa.field("audit", pa.string())))

    write(f"{d}/type_mismatch.parquet", make_rows(3001, 500, dt),
          SCHEMA.set(1, pa.field("customer_id", pa.int64())))
```
:::

```bash
python3 gen_data.py
aws s3 cp out/orders_dirty/ s3://${SRC_BUCKET}/hive/orders_dirty/ --recursive
```

Athena で Hive テーブルを作成します。

```sql
CREATE DATABASE IF NOT EXISTS hive_mig_db;

CREATE EXTERNAL TABLE hive_mig_db.orders_dirty (
  order_id    bigint,
  customer_id int,
  amount      double,
  status      string,
  ordered_at  timestamp
)
PARTITIONED BY (dt string)
STORED AS PARQUET
LOCATION 's3://hive-mig-src-<アカウントID>/hive/orders_dirty/';

MSCK REPAIR TABLE hive_mig_db.orders_dirty;
```

移行元を Athena で読むとどうなるかも、比較のために確認します。

```sql
SELECT count(*), count(customer_id), sum(amount) FROM hive_mig_db.orders_dirty;
```

（検証後に記載：型の違うファイルを含んだ状態で、移行元のクエリが成功するか）

<br>

# 検証1：事前レビューで何が分かるか
## 計画レビュー付きで移行を開始する
移行ポリシーはデフォルトの `fail` のまま、`--review-migration-plan` を付けて開始します。

```bash
export OUTPUT='{"bucket":"arn:aws:s3:::'${REPORT_BUCKET}'","prefixes":{"tableCompatibilityReport":"migration-reports/","objectCompatibilityReport":"migration-reports/","objectMigrationReport":"migration-reports/"}}'
export SOURCE='{"glueTable":{"catalogId":"'${ACCOUNT_ID}'","databaseName":"'${GLUE_DB}'","tableName":"orders_dirty"}}'

export MIGRATION_ID=$(aws s3tables start-table-migration \
  --role-arn ${ROLE_ARN} \
  --destination-table '{"tableBucketARN":"'${TABLE_BUCKET_ARN}'","namespace":"'${NAMESPACE}'","name":"orders_dirty_fail"}' \
  --source-type glueTable --source "${SOURCE}" \
  --migration-output "${OUTPUT}" \
  --review-migration-plan \
  --query migrationId --output text)

aws s3tables get-table-migration --migration-id ${MIGRATION_ID}
```

（検証後に記載：`pendingReview` までの状態の変化と所要時間、`planningStatistics` に当たる統計値）

## 互換性レポートを確認する
レポートは、指定したプレフィックスの下の、移行 ID ごとのフォルダに出力されます。

```bash
aws s3 cp s3://${REPORT_BUCKET}/migration-reports/${MIGRATION_ID}/ \
  reports/${MIGRATION_ID}/ --recursive
find reports/${MIGRATION_ID} -type f
```

| レポート | 出力されるタイミング | 形式と内容 |
| --- | --- | --- |
| table compatibility report | `planning` の終了時 | ヘッダー付き CSV。列ごとの型の変換や、テーブル定義の問題 |
| object compatibility report | `planning` の終了時 | ヘッダーなし CSV。移行元オブジェクトごとの移行可否 |
| object migration report | 移行の終了時 | ヘッダーなし CSV。オブジェクトごとの結果と、適用された変換 |

確認する点は次の3つです。

- `audit` 列と、`customer_id` の型の違いが、この時点のレポートに出ているか
- サンプルに使われたファイル（`schemaInference.sample` の行）がどれか
- この時点の移行先テーブルにデータがないか

（検証後に記載：レポートの該当行、サンプルのファイル名、検出できた不整合とできなかった不整合）

<br>

## 承認して fail ポリシーの結果を見る
```bash
aws s3tables update-table-migration \
  --migration-id ${MIGRATION_ID} --requested-state queued

aws s3tables get-table-migration --migration-id ${MIGRATION_ID}
```

（検証後に記載：最終状態、`failureReason`、object migration report の2ファイルの行）

ドキュメントには、失敗した移行でも、コミット済みのデータは移行先に残るとあります。Athena で行数を確認します。

```sql
SELECT count(*), min(order_id), max(order_id)
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders_dirty_fail";
```

（検証後に記載：残った行数と、どのファイルの行か）

<br>

# 検証2：drop / setNull で移行する
同じ移行元を、ポリシーを変えて別のテーブルに移行します。

```bash
export RELAXED_ID=$(aws s3tables start-table-migration \
  --role-arn ${ROLE_ARN} \
  --destination-table '{"tableBucketARN":"'${TABLE_BUCKET_ARN}'","namespace":"'${NAMESPACE}'","name":"orders_dirty_relaxed"}' \
  --source-type glueTable --source "${SOURCE}" \
  --data-migration '{"migrationPolicies":{"unmatchedSourceFieldsPolicy":"drop","incompatibleValuesPolicy":"setNull"}}' \
  --migration-output "${OUTPUT}" \
  --query migrationId --output text)

aws s3tables get-table-migration --migration-id ${RELAXED_ID}
```

`type_mismatch` の `customer_id` は 1〜10000 の値で、どれも `int` の範囲に収まります。値が収まっていても null になるのかを、ファイルごとに割り当てた `order_id` の範囲で確認します。

```sql
SELECT
  CASE
    WHEN order_id <= 2500 THEN 'normal'
    WHEN order_id <= 3000 THEN 'extra_column'
    ELSE 'type_mismatch'
  END AS source_file,
  count(*) AS cnt,
  count(customer_id) AS non_null_customer_id
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders_dirty_relaxed"
GROUP BY 1;
```

（検証後に記載：結果、`audit` 列の有無、object migration report の `result_message`）

<br>

# 検証結果のまとめ
（検証後に記載）

| ファイル | 事前レビューでの検出 | fail / fail の結果 | drop / setNull の結果 |
| --- | --- | --- | --- |
| 正常（5個） | | | |
| `extra_column` | | | |
| `type_mismatch` | | | |

ここには、結果をもとに次の点を書きます。

- 事前レビューだけで移行可否を判断できるか。できない場合は、何を追加で確認すべきか
- `setNull` を使う場合の注意点（移行が成功しても値が失われていないかを、どう確認するか）

<br>

# 後片付け
2本目の記事を続けて検証する場合は、バケット、テーブルバケット、名前空間、IAM ロール、Glue データベースを残します。

```bash
for t in orders_dirty_fail orders_dirty_relaxed; do
  aws s3tables delete-table --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name ${t}
done
aws glue delete-table --database-name ${GLUE_DB} --name orders_dirty
```

:::details シリーズの検証をすべて終えた後の削除
```bash
aws s3tables delete-namespace --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE}
aws s3tables delete-table-bucket --table-bucket-arn ${TABLE_BUCKET_ARN}
aws glue delete-database --name ${GLUE_DB}
aws s3 rb s3://${SRC_BUCKET} --force
aws s3 rb s3://${REPORT_BUCKET} --force
aws iam delete-role-policy --role-name ${ROLE_NAME} --policy-name S3TablesMigrationPolicy
aws iam delete-role --role-name ${ROLE_NAME}
```
:::

<br>

# おわりに
（検証後に記載）

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Data type mappings for table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-data-type-mappings.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
