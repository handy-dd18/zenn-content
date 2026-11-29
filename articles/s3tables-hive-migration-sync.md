---
title: "S3 TablesのHive→Iceberg移行：Syncはファイルの追加・削除・上書きをどう扱うか"
emoji: "🔄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
<!--
執筆メモ（公開前に削除）
- 「（検証後に記載）」を結果で置き換える
- 画像は /images/s3tables-hive-migration-sync/ に置く
- シリーズの他の記事のURLは公開後に差し込む
-->

# はじめに
Amazon S3 Tables の Hive テーブルのマネージド移行では、移行元への書き込みを止めずにデータをコピーし、その後の変更分は Sync で追従できます。

Hive テーブルを使うバッチには、ファイルを追記するだけでなく、パーティションを洗い替える（削除して書き直す、同じキーに上書きする）ものもあります。
本記事では、Sync がファイルの追加・削除・上書きをそれぞれどう扱うかと、失敗した場合の復旧方法を確認し、切り替え手順を整理します。

追記の Sync と、Complete 前後の書き込みは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でも確認されています。本記事では、削除と上書きの場合を中心に扱います。

本記事は、マネージド移行を検証するシリーズの2本目です（1本目：不整合ファイルの事前レビューと移行ポリシー）。

<br>

# Sync の仕様
ドキュメントの記述のうち、本記事で確認するものは次のとおりです。

- 前回の Start / Sync 以降に変わったオブジェクトとパーティションだけをコピーする
- 移行元で削除されたオブジェクトのデータは、移行先からも削除する
- 前回の Start / Sync 以降に上書きされたオブジェクトは、内容が同じでも失敗する（バージョニングを有効にしたバケットでも同じ）
- 失敗した移行でも、コミット済みのデータは移行先に残る。過去の移行に `hasValidPlan` が `true` のものがあれば、原因を直して Sync で再開できる

移行先は Complete まで読み取り専用です。Complete は取り消せず、実行後は Sync もできません。

料金は、初回の移行は無料です。Sync は、移行ごとに最初の500回（開始から3か月以内）が無料です。移行先のストレージとリクエストには、S3 Tables の料金がかかります。

<br>

# 前提条件
バケット、テーブルバケット、名前空間、移行用 IAM ロール、変数は、1本目の記事の「検証環境の準備」と同じものを使います。`gen_data.py` も1本目のものを再利用します。

<br>

# 検証環境の準備
3日分のパーティションに、500行のファイルを20個ずつ置きます（計60ファイル、30,000行）。

```python:gen_orders.py
from gen_data import make_rows, write

order_id = 1
for dt in ["2026-11-01", "2026-11-02", "2026-11-03"]:
    for i in range(20):
        write(f"out/orders/dt={dt}/part-{i:03d}.parquet", make_rows(order_id, 500, dt))
        order_id += 500

# Sync の追加の検証で使うファイル
write("out/add/part-000.parquet", make_rows(100001, 500, "2026-11-04"))
```

```bash
python3 gen_orders.py
aws s3 cp out/orders/ s3://${SRC_BUCKET}/hive/orders/ --recursive
```

```sql
CREATE EXTERNAL TABLE hive_mig_db.orders (
  order_id    bigint,
  customer_id int,
  amount      double,
  status      string,
  ordered_at  timestamp
)
PARTITIONED BY (dt string)
STORED AS PARQUET
LOCATION 's3://hive-mig-src-<アカウントID>/hive/orders/';

MSCK REPAIR TABLE hive_mig_db.orders;
```

移行を開始します。

```bash
export OUTPUT='{"bucket":"arn:aws:s3:::'${REPORT_BUCKET}'","prefixes":{"tableCompatibilityReport":"migration-reports/","objectCompatibilityReport":"migration-reports/","objectMigrationReport":"migration-reports/"}}'

export MIGRATION_ID=$(aws s3tables start-table-migration \
  --role-arn ${ROLE_ARN} \
  --destination-table '{"tableBucketARN":"'${TABLE_BUCKET_ARN}'","namespace":"'${NAMESPACE}'","name":"orders"}' \
  --source-type glueTable \
  --source '{"glueTable":{"catalogId":"'${ACCOUNT_ID}'","databaseName":"'${GLUE_DB}'","tableName":"orders"}}' \
  --migration-output "${OUTPUT}" \
  --query migrationId --output text)

aws s3tables get-table-migration --migration-id ${MIGRATION_ID}

export TABLE_ARN=$(aws s3tables get-table \
  --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders \
  --query tableARN --output text)
```

Sync は何度も実行するので、完了まで待つ関数を定義しておきます。

```bash
run_sync() {
  local id state
  id=$(aws s3tables sync-table-migration \
    --role-arn ${ROLE_ARN} --table-arn ${TABLE_ARN} \
    --migration-output "${OUTPUT}" --query migrationId --output text) || return 1
  while true; do
    state=$(aws s3tables get-table-migration --migration-id ${id} --query state --output text) || return 1
    echo "$(date +%T) ${state}"
    case ${state} in succeeded|failed|cancelled) break ;; esac
    sleep 15
  done
  aws s3tables get-table-migration --migration-id ${id}
}
```

各操作の後は、次のクエリで移行元と移行先を比較します。移行元は `hive_mig_db.orders` に置き換えて実行します。

```sql
SELECT dt, count(*) AS cnt, count(DISTINCT order_id) AS ids, sum(amount) AS total
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders"
GROUP BY dt
ORDER BY dt;
```

行の重複を見逃さないように、`order_id` の種類数も集計しています。

（検証後に記載：Start の所要時間と、移行直後の比較結果）

<br>

# 検証1：ファイルの追加
新しいパーティションにファイルを追加し、Glue にパーティションを登録してから Sync します。

```bash
aws s3 cp out/add/part-000.parquet \
  s3://${SRC_BUCKET}/hive/orders/dt=2026-11-04/part-000.parquet
```

```sql
MSCK REPAIR TABLE hive_mig_db.orders;
```

```bash
run_sync
```

（検証後に記載：所要時間、統計値のオブジェクト数が追加分だけになるか、比較結果）

DevelopersIO の記事では、追加が2オブジェクトの Sync でも、`objectsPlanned` と `objectsMigrated` が14と表示されています。統計値が何を数えているのかを、object migration report の行と照らし合わせて確認します。

<br>

# 検証2：ファイルの削除
1ファイルを削除して Sync します。移行先の行数が500行減るかを確認します。

```bash
aws s3 rm s3://${SRC_BUCKET}/hive/orders/dt=2026-11-01/part-000.parquet
run_sync
```

削除されたファイルの行は、移行先では別の行とまとめて1つのファイルになっている可能性があります。同じパーティションの他のファイルがコピーし直されるのかを、レポートと `$files` で確認します。

```sql
SELECT file_path, record_count, file_size_in_bytes
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders$files"
ORDER BY file_path;
```

（検証後に記載：Sync の前後の `$files`、object migration report、比較結果）

<br>

# 検証3：ファイルの上書き
## 同じ内容で上書きする
```bash
aws s3 cp out/orders/dt=2026-11-02/part-000.parquet \
  s3://${SRC_BUCKET}/hive/orders/dt=2026-11-02/part-000.parquet
run_sync
```

（検証後に記載：最終状態、`failureReason`、object migration report の該当行の `error_code` と `result_message`）

## 失敗から復旧する
移行の一覧で `hasValidPlan` を確認します。

```bash
aws s3tables list-table-migrations --table-bucket-arn ${TABLE_BUCKET_ARN}
```

次に、何もせずにもう一度 Sync して、同じ理由で失敗するかを確認します。

```bash
run_sync
```

そのうえで、上書きしたファイルを別のキーに置き直して Sync します。元のキーは「削除」、新しいキーは「追加」として扱われれば成功する、という想定です。この復旧方法はドキュメントに書かれていないため、実際に確かめます。

```bash
aws s3 mv s3://${SRC_BUCKET}/hive/orders/dt=2026-11-02/part-000.parquet \
  s3://${SRC_BUCKET}/hive/orders/dt=2026-11-02/part-000-v2.parquet
run_sync
```

（検証後に記載：各 Sync の結果、行の重複や欠落がないか）

<br>

# 検証4：Complete で切り替える
比較結果が一致する状態にしてから、Complete します。

```bash
aws s3tables complete-table-migration --table-arn ${TABLE_ARN}
```

Complete の前後で、次の `INSERT` を1回ずつ実行します。

```sql
INSERT INTO "s3tablescatalog/hive-mig-dest"."analytics"."orders"
VALUES (999999, 1, 100.0, 'created', TIMESTAMP '2026-11-04 00:00:00', '2026-11-04');
```

Complete の後には、`run_sync` も実行してエラーを確認します。

（検証後に記載：Complete 前後の `INSERT` の結果、Complete 後の Sync のエラー）

<br>

# 検証結果から考える切り替え手順
（検証後に記載）

| 移行元の操作 | Sync の結果 | 移行元側で必要な対応 |
| --- | --- | --- |
| 追加 | | |
| 削除 | | |
| 同じキーへの上書き | | |

切り替え手順は、次の案を検証結果に合わせて直します。

1. 移行元のバッチが、同じキーへの上書きをするかを確認する
2. Start を実行し、完了後に定期的に Sync する
3. 移行元への書き込みを止める
4. 最後の Sync を実行し、移行元と移行先を比較する
5. Complete し、読み書きするジョブの向き先を移行先に変える

<br>

# 後片付け
```bash
aws s3tables delete-table --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders
aws glue delete-table --database-name ${GLUE_DB} --name orders
aws s3 rm s3://${SRC_BUCKET}/hive/orders/ --recursive
```

共通のリソースを削除する手順は、1本目の記事の「後片付け」にあります。

<br>

# おわりに
（検証後に記載）

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Running a table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-running.html)
