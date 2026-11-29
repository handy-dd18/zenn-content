---
title: "S3 TablesのHive→Iceberg移行でAthenaのクエリは速くなるのか計測する"
emoji: "📊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3tables", "iceberg", "athena", "performance"]
published: false
---
<!--
執筆メモ（公開前に削除）
- 「（検証後に記載）」を結果で置き換える。速くならなかったクエリも載せる
- データ量は ROWS_PER_FILE で調整する。変えたら本文の行数も直す
- 画像は /images/s3tables-hive-migration-benchmark/ に置く
- シリーズの他の記事のURLは公開後に差し込む
-->

# はじめに
Amazon S3 Tables のマネージド移行は、Hive テーブルを Iceberg テーブルに変換するときに、小さいファイルの統合と再圧縮も行います。また、Complete の後は S3 Tables の自動コンパクションが有効になります。

本記事では、次の2点を確認します。

- 移行の前後で、Athena のスキャン量と実行時間がどう変わるか
- Sync で増えた小さいファイルが、Complete 後の自動コンパクションでまとめられるか

移行直後のファイル数の変化は、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)で紹介されています。同記事では、Complete 後のコンパクションは検証時間内に実行されなかったとされています。本記事では、クエリの計測と、時間をおいた後のコンパクションを確認します。

本記事は、マネージド移行を検証するシリーズの3本目です（1本目：不整合ファイルの事前レビューと移行ポリシー、2本目：Sync による差分の追従と切り替え）。

<br>

# 検証の進め方
次の4つの時点で、ファイル数と合計サイズを記録し、クエリを計測します。時点3と4には、Sync で追加する1万行が含まれるため、時点1・2より行数がわずかに多くなります。

| 時点 | テーブルの状態 |
| --- | --- |
| 1 | 移行元の Hive テーブル（小さいファイル600個） |
| 2 | Start 直後の移行先 |
| 3 | 小さいファイルを追加する Sync を10回実行し、Complete した直後 |
| 4 | 自動コンパクションが実行された後 |

時点1と2の差には、ファイル数の違いのほかに、圧縮形式の違い（Snappy と zstd）と、テーブル形式の違いも含まれます。この検証では要因を分離せず、移行全体の前後の差として扱います。時点3と4の比較は、同じ移行先テーブルでコンパクションの前後を比べます。

移行時の圧縮形式はデフォルトの zstd、コンパクションの目標ファイルサイズは512MB、戦略は binpack です。ドキュメントによると、コンパクションは自動のスケジュールで実行されます。実行のタイミングは指定できず、追加の料金がかかります。

<br>

# 前提条件
バケット、テーブルバケット、名前空間、移行用 IAM ロール、変数は、1本目の記事の「検証環境の準備」と同じものを使います。`gen_data.py` も1本目のものを再利用します。

加えて、Athena のクエリ結果の出力先を変数にします。

```bash
export ATHENA_OUTPUT=s3://<Athenaの結果出力用バケット>/results/
```

<br>

# 検証環境の準備
## 計測用データ
3日分のパーティションに200ファイルずつ、1ファイル20,000行で、合計1,200万行を作ります。行を1件ずつ生成するため、時間がかかります。

```python:gen_large.py
from gen_data import make_rows, write

ROWS_PER_FILE = 20000

order_id = 1
for dt in ["2026-11-01", "2026-11-02", "2026-11-03"]:
    for i in range(200):
        write(f"out/orders_large/dt={dt}/part-{i:03d}.parquet",
              make_rows(order_id, ROWS_PER_FILE, dt))
        order_id += ROWS_PER_FILE

# 時点3で追加する小さいファイル（1,000行 x 10個）
for i in range(10):
    write(f"out/small/part-{i:03d}.parquet",
          make_rows(100000001 + i * 1000, 1000, "2026-11-04"))
```

```bash
python3 gen_large.py
aws s3 cp out/orders_large/ s3://${SRC_BUCKET}/hive/orders_large/ --recursive
aws s3 ls s3://${SRC_BUCKET}/hive/orders_large/ --recursive --summarize | tail -2
```

（検証後に記載：ファイル数と合計サイズ）

```sql
CREATE EXTERNAL TABLE hive_mig_db.orders_large (
  order_id    bigint,
  customer_id int,
  amount      double,
  status      string,
  ordered_at  timestamp
)
PARTITIONED BY (dt string)
STORED AS PARQUET
LOCATION 's3://hive-mig-src-<アカウントID>/hive/orders_large/';

MSCK REPAIR TABLE hive_mig_db.orders_large;
```

<br>

## 計測するクエリ
性質の違う4つのクエリを使います。

| ID | 内容 | 見たいこと |
| --- | --- | --- |
| Q1 | 全件の件数 | メタデータで処理できる範囲の違い |
| Q2 | 全パーティションの1列を集計 | 全体を読む場合の違い |
| Q3 | パーティションを1つに絞って集計 | パーティションで絞る場合の違い |
| Q4 | `order_id` を指定して1件を検索 | 列の統計情報で読み飛ばせる場合の違い |

各クエリを5回実行し、実行時間は中央値を使います。クエリ結果の再利用は指定せず、記録した値で再利用されていないことも確認します。

:::details bench.sh
```bash:bench.sh
#!/bin/bash
# 使い方: ./bench.sh <カタログ> <データベース> <テーブル> <ラベル>
CATALOG=$1; DB=$2; TABLE=$3; LABEL=$4

QUERIES=(
  "SELECT count(*) FROM ${TABLE}"
  "SELECT sum(amount) FROM ${TABLE}"
  "SELECT status, count(*), sum(amount) FROM ${TABLE} WHERE dt = '2026-11-02' GROUP BY status"
  "SELECT * FROM ${TABLE} WHERE order_id = 6000000"
)

for q in "${!QUERIES[@]}"; do
  for run in 1 2 3 4 5; do
    id=$(aws athena start-query-execution \
      --query-string "${QUERIES[$q]}" \
      --query-execution-context "Catalog=${CATALOG},Database=${DB}" \
      --result-configuration "OutputLocation=${ATHENA_OUTPUT}" \
      --query QueryExecutionId --output text) || exit 1
    while true; do
      state=$(aws athena get-query-execution --query-execution-id ${id} \
        --query QueryExecution.Status.State --output text) || exit 1
      case ${state} in
        SUCCEEDED) break ;;
        FAILED|CANCELLED) echo "Q$((q+1)) ${state}: ${id}" >&2; exit 1 ;;
      esac
      sleep 2
    done
    stats=$(aws athena get-query-execution --query-execution-id ${id} \
      --query 'QueryExecution.Statistics.[EngineExecutionTimeInMillis,DataScannedInBytes,ResultReuseInformation.ReusedPreviousResult]' \
      --output text)
    echo "${LABEL} Q$((q+1)) run${run} ${stats}" | tee -a bench_result.txt
  done
done
```
:::

<br>

# 時点1：移行前の Hive テーブル
```bash
chmod +x bench.sh
./bench.sh AwsDataCatalog ${GLUE_DB} orders_large t1_hive
```

（検証後に記載）

<br>

# 時点2：Start 直後
```bash
export OUTPUT='{"bucket":"arn:aws:s3:::'${REPORT_BUCKET}'","prefixes":{"tableCompatibilityReport":"migration-reports/","objectCompatibilityReport":"migration-reports/","objectMigrationReport":"migration-reports/"}}'

export MIGRATION_ID=$(aws s3tables start-table-migration \
  --role-arn ${ROLE_ARN} \
  --destination-table '{"tableBucketARN":"'${TABLE_BUCKET_ARN}'","namespace":"'${NAMESPACE}'","name":"orders_large"}' \
  --source-type glueTable \
  --source '{"glueTable":{"catalogId":"'${ACCOUNT_ID}'","databaseName":"'${GLUE_DB}'","tableName":"orders_large"}}' \
  --migration-output "${OUTPUT}" \
  --query migrationId --output text)

aws s3tables get-table-migration --migration-id ${MIGRATION_ID}
```

`succeeded` になったら、ファイル数とサイズを確認してから計測します。

```sql
SELECT partition, count(*) AS files, sum(file_size_in_bytes) AS bytes, sum(record_count) AS records
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders_large$files"
GROUP BY partition;
```

```bash
./bench.sh s3tablescatalog/${TABLE_BUCKET} ${NAMESPACE} orders_large t2_migrated
```

（検証後に記載：移行の所要時間、ファイル数、サイズ、計測結果）

<br>

# 時点3：小さいファイルを増やして Complete
Sync は1回の実行の中でもファイルをまとめます。移行先に小さいファイルを複数作るため、移行元に1ファイル追加するたびに Sync します。

```bash
export TABLE_ARN=$(aws s3tables get-table \
  --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders_large \
  --query tableARN --output text)
```

最初の1ファイルを置いたら、パーティションを登録します。

```bash
aws s3 cp out/small/part-000.parquet s3://${SRC_BUCKET}/hive/orders_large/dt=2026-11-04/
```

```sql
MSCK REPAIR TABLE hive_mig_db.orders_large;
```

次のコマンドで、1回目の Sync を実行し、残りの9ファイルも1つずつ追加して Sync します。

```bash
sync_and_wait() {
  local id state
  id=$(aws s3tables sync-table-migration \
    --role-arn ${ROLE_ARN} --table-arn ${TABLE_ARN} \
    --migration-output "${OUTPUT}" --query migrationId --output text) || return 1
  while true; do
    state=$(aws s3tables get-table-migration --migration-id ${id} --query state --output text) || return 1
    case ${state} in
      succeeded) echo "$(date +%T) ${id} succeeded"; return 0 ;;
      failed|cancelled) echo "${id} ${state}" >&2; return 1 ;;
    esac
    sleep 15
  done
}

sync_and_wait
for i in $(seq -f "%03g" 1 9); do
  aws s3 cp out/small/part-${i}.parquet s3://${SRC_BUCKET}/hive/orders_large/dt=2026-11-04/ \
    && sync_and_wait || break
done

aws s3tables complete-table-migration --table-arn ${TABLE_ARN}
date
```

Complete したら、すぐに `$files` を確認して計測します。

```bash
./bench.sh s3tablescatalog/${TABLE_BUCKET} ${NAMESPACE} orders_large t3_before_compaction
```

（検証後に記載：追加したパーティションのファイル数、計測結果）

<br>

# 時点4：自動コンパクションの後
メンテナンスの設定と実行状況を確認します。

```bash
aws s3tables get-table-maintenance-configuration \
  --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders_large

aws s3tables get-table-maintenance-job-status \
  --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders_large
```

コンパクションの状態が成功になったら、`$files` と `$snapshots` を確認してから、もう一度計測します。

```sql
SELECT committed_at, operation, summary
FROM "s3tablescatalog/hive-mig-dest"."analytics"."orders_large$snapshots"
ORDER BY committed_at;
```

```bash
./bench.sh s3tablescatalog/${TABLE_BUCKET} ${NAMESPACE} orders_large t4_after_compaction
```

状態が成功でも、ファイルがまとめられていない可能性があるため、`$files` のファイル数で判断します。一定の時間待っても実行されない場合は、待った時間とその時点の状態を記載します。

（検証後に記載：Complete から実行までの時間、ファイル数の変化、計測結果）

<br>

# 計測結果の比較
（検証後に記載）

## ファイル数と合計サイズ
| 時点 | ファイル数 | 合計サイズ |
| --- | --- | --- |
| 1：Hive | | |
| 2：Start 直後 | | |
| 3：コンパクション前 | | |
| 4：コンパクション後 | | |

## 実行時間（中央値）とスキャン量
| クエリ | 1：Hive | 2：Start 直後 | 3：コンパクション前 | 4：コンパクション後 |
| --- | --- | --- | --- | --- |
| Q1 | | | | |
| Q2 | | | | |
| Q3 | | | | |
| Q4 | | | | |

ここには、クエリごとの差の理由を、`$files` の内容や Athena の実行の詳細で確認できる範囲で書きます。確認できない理由は推測だと分かるように書きます。

この結果は、今回のデータ量、スキーマ、4つのクエリに限ったものです。各クエリの実行は5回で、別の日や時間帯での再計測はしていません。

<br>

# 後片付け
```bash
aws s3tables delete-table --table-bucket-arn ${TABLE_BUCKET_ARN} --namespace ${NAMESPACE} --name orders_large
aws glue delete-table --database-name ${GLUE_DB} --name orders_large
aws s3 rm s3://${SRC_BUCKET}/hive/orders_large/ --recursive
```

Athena の結果出力先に残ったファイルも、不要であれば削除します。共通のリソースを削除する手順は、1本目の記事の「後片付け」にあります。

<br>

# おわりに
（検証後に記載）

<br>

# 参考リンク
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
- [Maintenance for tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)
- [Considerations and limitations for maintenance jobs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)
