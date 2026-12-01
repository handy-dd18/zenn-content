---
title: "S3 TablesのHive移行でAthenaのクエリは速くなるのか"
emoji: "📊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3tables", "iceberg", "athena", "spark"]
published: false
---
# はじめに
本記事は Amazon S3 Tables で AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）の検証です。機能の概要は[1本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)で紹介しています。

移行ではデータのコピーと同時に、小さいファイルの統合（コンパクション）と再圧縮が行われます。移行を Complete した後は、S3 Tables の自動コンパクションも有効になります。小さいファイルが多い Hive テーブルでは、クエリが速くなることを期待するかもしれません。本記事では Amazon Athena のクエリを使って次の3点を確認します。

- 移行の前後で、ファイル数、スキャン量、クエリの実行時間がどう変わるか
- Sync で増えた小さいファイルが、Complete の後に自動コンパクションでまとめられるか
- 手動でコンパクションできるか。できた場合にクエリの実行時間がどう変わるか

移行直後のファイル数の変化は [DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でも紹介されています。同記事では Complete 後のコンパクションは検証時間内に実行されなかったとされています。

本記事はマネージド移行の検証を3つに分けたシリーズの3本目です。

1. [不整合ファイルの計画レビューと移行ポリシー](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)
2. [Sync による差分の追従と切り替え](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)
3. 移行前後のクエリ性能とコンパクション（本記事）

<br>

# 結論
## 移行すると Athena のクエリは速くなるのか
**今回の条件では速くなったとは言えません。スキャン量は減りましたが、実行時間が短くなる傾向が見られたのは件数を数えるクエリだけでした。**

2万行のファイルを600個持つ約289 MiB のテーブルを移行し、移行元と移行先を交互に15回ずつ計測した結果は次のとおりです。

| クエリ | 内容 | スキャン量 | 実行時間の傾向 |
| --- | --- | --- | --- |
| Q1 | 全件の件数 | どちらも0 | 移行先が短い |
| Q2 | 全体の合計 | 約37%減 | はっきりしない |
| Q3 | 1日分の集計 | 約36%減 | 移行先が長い |
| Q4 | 1件の検索 | 約22%減 | 移行先が長い |

差はどれも数百ミリ秒です。同じテーブルを別の時間に測っても数百ミリ秒変わることがあったので、差の大きさはほかの条件にそのまま当てはめられません。データ量やファイルの分かれ方が違えば、結果が変わる可能性があります。

## 小さいファイルは自動でまとめられるのか
**今回は Complete の約24時間後まで、追加した小さい10ファイルはまとめられませんでした。** この間に自動コンパクションは実行されて状態は `Successful` になっていました。状態の表示だけでは、ファイルがまとめられたかを判断できません。

## 手動でコンパクションできるのか
**Spark の `rewrite_data_files` でできました。Athena の `OPTIMIZE` は使えませんでした。** 手動コンパクションの前後で、実行時間の違いは確認できませんでした。

<br>

# 前提知識
## コンパクション
コンパクションは、テーブルの内容を変えずに小さいデータファイルをまとめて大きいファイルに書き直す処理です。小さいファイルが多いと、クエリのたびに多くのファイルを開くことになります。

[S3 Tables のメンテナンス](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)ではコンパクションはテーブルごとに設定し、デフォルトで有効です。移行で作られたテーブルの今回の設定は、目標ファイルサイズが512 MB、戦略が binpack（小さいファイルを詰め直す方式）でした。[移行の設定のドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)にある既定値と同じです。実行のタイミングについて、[メンテナンスの考慮事項](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)には次の説明があります。

> Compaction occurs on an automated schedule.
>
> 日本語訳：コンパクションは自動のスケジュールで実行されます。

確認した範囲のドキュメントでは、何ファイルあれば対象になるかといった実行条件の説明は見つかりませんでした。

## 確認に使うメタデータテーブル
Iceberg のテーブルには内部の情報を参照できるメタデータテーブルがあります。本記事では次の2つを Athena で参照します。

| メタデータテーブル | 分かること |
| --- | --- |
| `$partitions` | パーティションごとのファイル数、行数、サイズ |
| `$snapshots` | コミットの履歴。コミットの種類と、追加や削除されたファイル数 |

## クエリの指標
Athena が記録する値のうち、次の2つを使います。

| 指標 | 内容 |
| --- | --- |
| `DataScannedInBytes` | クエリが読んだデータの量。本記事ではスキャン量と呼びます |
| `EngineExecutionTimeInMillis` | エンジンがクエリの実行にかけた時間。本記事では実行時間と呼びます |

<br>

# 検証の準備
## 検証の全体像
このシリーズでは移行の流れに沿って次の内容を確認します。本記事の範囲は最後の行です。

| 対象 | 確認する内容 | 記事 |
| --- | --- | --- |
| Start | 不整合ファイルの計画レビューでの検出と、移行ポリシーごとの移行結果 | 1本目 |
| Sync と Complete | ファイルの追加・削除・上書きの扱いと、切り替え | 2本目 |
| 移行の前後と Complete の後 | クエリ性能とコンパクション | 3本目（本記事） |

## 検証環境
東京リージョンで検証しました。環境は1本目の記事と同じで、コードは GitHub で公開しています。

https://github.com/handy-dd18/s3tables-hive-iceberg-migration

環境は2回作りました。1回目は移行の前後の比較に使いました。2回目は小さいファイルの追加より後の確認に使いました。コードとテストデータは同じで、移行元と移行直後の移行先のサイズは2回とも1バイト単位で一致しました。

## スクリプトと引数
計測と操作には [`benchmark.py`](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L110-L129) を使います。

```bash
python3 benchmark.py <操作> [引数]
```

| `<操作>` | 実行する内容 | 引数 |
| --- | --- | --- |
| `setup` | テストデータを作成して移行元に配置する | なし |
| `bench` | 4つのクエリを片方のテーブルで計測する | `<ラベル>`、`--source hive` か `--source dest`、`--runs`（省略時は5） |
| `bench-pair` | 移行元と移行先を交互に計測する | `--runs`（省略時は15） |
| `bench-stats` | 計測済みのクエリの時間の内訳を表示する | なし |
| `start` | Start を実行する | なし |
| `files` | 移行先の `$partitions` とファイルの一覧を表示する | なし |
| `small-sync` | 小さいファイルを1つ追加して Sync する操作を10回行う | なし |
| `complete` | Complete を実行する | なし |
| `maintenance` | メンテナンスの設定と実行状況を表示する | なし |
| `snapshots` | 移行先の `$snapshots` を表示する | なし |

`<ラベル>` は計測結果を区別するための任意の名前です。本記事の `t3_before_compaction` のように指定し、結果は `results/bench.csv` にラベル付きで追記されます。`--source hive` は移行元、`--source dest` は移行先を指します。

## テストデータ
移行元の `orders_large` テーブルは `dt` でパーティションを分けます。3日分のパーティションに、2万行の Parquet ファイルを200個ずつ置きます（計600ファイル、1,200万行、302,533,950バイト）。ファイルは Snappy で圧縮します。

| パーティション | ファイル名 | 1ファイルの行数 | `order_id` |
| --- | --- | --- | --- |
| `dt=2026-11-01` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 1〜4,000,000 |
| `dt=2026-11-02` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 4,000,001〜8,000,000 |
| `dt=2026-11-03` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 8,000,001〜12,000,000 |
| `dt=2026-11-04`（検証2で追加） | `part-000.parquet`〜`part-009.parquet` | 1,000 | 100,000,001〜100,010,000 |

### 列構成
列はすべてのファイルで同じです。`dt` はパーティション列で、値は Parquet ファイルには含めずパスで表します。

| 列 | Glue テーブルの型 | Parquet ファイルの型 | 値 |
| --- | --- | --- | --- |
| `order_id` | `bigint` | INT64 | 上の表の範囲の連番 |
| `customer_id` | `int` | INT32 | 1〜10000 の乱数 |
| `amount` | `double` | DOUBLE | 100〜50000 の乱数（小数第2位まで） |
| `status` | `string` | STRING | `created`、`paid`、`shipped`、`cancelled` のいずれか |
| `ordered_at` | `timestamp` | TIMESTAMP（マイクロ秒、タイムゾーンなし） | `dt` の日の中の時刻 |
| `dt`（パーティション列） | `string` | なし | パーティションの日付 |

定義は[データの生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L19-L29)、[値の生成](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/datagen.py#L17-L25)、[Glue テーブル](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/terraform/glue.tf#L1-L51)を参照してください。次のコマンドでファイルを作成してアップロードし、`MSCK REPAIR TABLE orders_large` でパーティションを登録します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L32-L36)）。

```bash
python3 benchmark.py setup
```

## 計測するクエリ
性質の違う4つの[クエリ](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L11-L16)を使います。`<テーブル>` は `orders_large` です。

```sql
-- Q1 全件の件数
SELECT count(*) FROM <テーブル>;
-- Q2 全パーティションの1列の合計
SELECT sum(amount) FROM <テーブル>;
-- Q3 パーティションを1つに絞った集計
SELECT status, count(*), sum(amount) FROM <テーブル> WHERE dt = '2026-11-02' GROUP BY status;
-- Q4 1件の検索
SELECT * FROM <テーブル> WHERE order_id = 6000000;
```

Q4 の `6000000` は、`dt=2026-11-03` までの `order_id` の最大値を2で割った値です。スクリプトが[計算](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L43-L48)します。移行元への SQL はカタログ `AwsDataCatalog`、移行先への SQL はカタログ `s3tablescatalog/hive-mig-dest` で実行します。

クエリ結果の再利用は指定していません。すべての実行で、結果が再利用されていないことを記録で確認しました。

## 検証の流れ
次の順で実行しました。時刻は日本時間です。

| 順 | 本記事の該当箇所 | 実行したコマンド（`python3 benchmark.py` は省略） | 実行した時期 |
| --- | --- | --- | --- |
| 1 | 検証1 | `setup`、`bench t1_hive --source hive` | 1回目の環境（11/30 0時台） |
| 2 | 検証1 | `start`、`bench t2_migrated --source dest`、`bench-pair`、`files` | 同上 |
| 3 | 検証2 | `setup`、`start`、`small-sync`、`files` | 2回目の環境（11/30 21時台） |
| 4 | 検証2と4 | `complete`、`files`、`bench t3_before_compaction --source dest --runs 15` | 11/30 22:15 |
| 5 | 検証4 | `bench t4_morning_same_files --source dest --runs 15` | 12/1 7:38 |
| 6 | 検証2 | `maintenance`、`files`、`snapshots` | 11/30 22:23、12/1 7:31、12/1 21:58 |
| 7 | 検証3 | Athena の `OPTIMIZE`、`compact.py` | 12/1 22:07〜22:12 |
| 8 | 検証4 | `files`、`snapshots`、`bench t5_manual_compaction --source dest --runs 15` | 12/1 22:13〜22:15 |

<br>

# 検証1 移行の前後を比べる
## 手順
移行前の移行元を計測してから Start を実行し、移行元と移行先を交互に計測します。移行元は移行しても変更されないので、移行の後も同じ状態で計測できます。

```bash
python3 benchmark.py bench t1_hive --source hive
python3 benchmark.py start
python3 benchmark.py bench t2_migrated --source dest
python3 benchmark.py bench-pair
```

`start` は移行元と移行先のテーブル名を `orders_large` にして `StartTableMigration` API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L39-L40)）。呼び出しの内容は[2本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)の `start` と同じで、テーブル名だけが違います。移行ポリシーと移行先のスキーマは指定していません。

`bench-pair` は同じクエリを移行元、移行先の順に続けて実行し、これを15回繰り返します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L55-L58)）。時間帯による変動の影響を小さくするためです。`bench` と `bench-pair` の1回分は、Athena の `StartQueryExecution` を呼び出して完了を待ち、`GetQueryExecution` の統計値を記録する処理です（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/common.py#L112-L135)）。

## 結果
### ファイル数とサイズ
Start は約2分10秒で成功し、600ファイルがすべて移行されました。移行先の `orders_large$partitions` を確認した結果は次のとおりです。

```text
partition | record_count | file_count | total_size
{dt=2026-11-01} | 4000000 | 1 | 43025354
{dt=2026-11-02} | 4000000 | 1 | 43021737
{dt=2026-11-03} | 4000000 | 1 | 43031582
```

| 項目 | 移行元 | 移行直後の移行先 |
| --- | --- | --- |
| ファイル数 | 600（パーティションあたり200） | 3（パーティションあたり1） |
| サイズの合計 | 302,533,950バイト（約289 MiB） | 129,078,673バイト（約123 MiB） |

サイズは約57%減りました。移行元は Snappy 圧縮で、移行先は圧縮形式を指定していないのでデフォルトの zstd です。ファイルの統合と圧縮形式の変更の影響は分けて測っていません。各パーティションのファイルは約43 MB で、目標の512 MB より小さいため1ファイルになりました。

### スキャン量
`bench-pair` の15回は、クエリごとにすべて同じスキャン量でした。

| クエリ | 移行元 | 移行先 | 変化 |
| --- | --- | --- | --- |
| Q1 | 0バイト | 0バイト | 変化なし |
| Q2 | 91,751,586バイト | 57,795,213バイト | 約37%減 |
| Q3 | 31,616,021バイト | 20,282,815バイト | 約36%減 |
| Q4 | 197,768バイト | 153,864バイト | 約22%減 |

### 実行時間
次の表は `bench-pair` の15回の結果で、単位はミリ秒です。右の2列は、同じ回に続けて実行した2つの値を比べたものです。

| クエリ | 移行元の中央値（最小〜最大） | 移行先の中央値（最小〜最大） | 15回のうち移行先が長かった回数 | 回ごとの差の中央値 |
| --- | --- | --- | --- | --- |
| Q1 | 1,110（820〜1,771） | 787（650〜1,930） | 2回 | -148 |
| Q2 | 1,190（875〜1,709） | 1,594（774〜2,833） | 9回 | +203 |
| Q3 | 764（642〜1,713） | 1,125（795〜2,495） | 14回 | +431 |
| Q4 | 892（797〜1,324） | 1,069（912〜2,886） | 13回 | +188 |

Q3 と Q4 は多くの回で移行先の方が長くなりました。Q1 は多くの回で移行先が短くなりました。Q2 は長い回と短い回が混ざっていて、傾向があるとは言いにくい結果です。交互に計測する前の5回ずつの計測（`t1_hive` と `t2_migrated`）でも、中央値は Q1 だけ移行先が短く、ほかの3つは長くなりました。

### 時間の内訳
`bench-stats` で、Athena が記録した計画の時間と実行時間の中央値を確認します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/common.py#L138-L156)）。単位はミリ秒で、それぞれ移行元から移行先への変化です。

| クエリ | 計画の時間 | 実行時間 |
| --- | --- | --- |
| Q1 | 360 から 191 | 1,110 から 787 |
| Q2 | 326 から 216 | 1,190 から 1,594 |
| Q3 | 143 から 178 | 764 から 1,125 |
| Q4 | 346 から 154 | 892 から 1,069 |

Q3 と Q4 で実行時間が長くなった分は、計画の時間の差では説明できません。Q4 は移行先の方が計画の時間が短いのに、実行時間は長くなりました。

## 結果から分かること
スキャン量は Q1 を除いて減りました。しかし実行時間は短くなりませんでした。ファイルが600個から3個になって並列に読む単位が変わった可能性などが考えられますが、確認していないので理由は分かりません。

一方で Athena の[料金](https://aws.amazon.com/athena/pricing/)はスキャン量に応じて決まるので、スキャン量が減るクエリは料金を下げられる可能性があります。ただし今回のスキャン量は1回あたり100 MB 未満と小さく、料金の差は測っていません。

<br>

# 検証2 小さいファイルを増やして自動コンパクションを確認する
## 手順
2回目の環境で移行を開始した後、移行元に1,000行のファイルを1つ追加して Sync する操作を10回繰り返します。移行先に小さいファイルを複数作るためです。10ファイルを1回の Sync で反映すると、移行ジョブの中で1つのファイルにまとめて書かれる可能性があります。

```bash
python3 benchmark.py small-sync
python3 benchmark.py files
python3 benchmark.py complete
```

`small-sync` は次の処理を `part-000.parquet` から `part-009.parquet` まで繰り返します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L70-L86)）。

1. ファイルを `hive/orders_large/dt=2026-11-04/` にアップロードする
2. `MSCK REPAIR TABLE orders_large` でパーティションを登録する
3. `SyncTableMigration` API を呼び出して成功するまで待つ

`complete` は移行先テーブルの ARN を指定して `CompleteTableMigration` API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L89-L90)）。

## 結果
### Sync と Complete
最初の Sync の表示は次のとおりです。10回の Sync はすべて成功し、全体で約33分かかりました。

```text
migrationId: 62e2397c-3235-448e-b689-377811e3a994
21:13:03 planning
21:15:40 migrating
21:16:11 succeeded
```

Complete の直前の移行先は次の状態でした。`dt=2026-11-04` が10ファイルです。

```text
partition | record_count | file_count | total_size
{dt=2026-11-01} | 4000000 | 1 | 43025354
{dt=2026-11-02} | 4000000 | 1 | 43021737
{dt=2026-11-03} | 4000000 | 1 | 43031582
{dt=2026-11-04} | 10000 | 10 | 206029
```

22時15分に Complete しました。

### 自動コンパクションの状態
`maintenance` は `GetTableMaintenanceConfiguration` と `GetTableMaintenanceJobStatus` の2つの API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L93-L101)）。

```bash
python3 benchmark.py maintenance
```

翌朝7時31分の実行状況のうち、コンパクションの部分は次のとおりです。時刻は UTC で、日本時間では12月1日の0時27分です。

```json
"icebergCompaction": {
  "status": "Successful",
  "lastRunTimestamp": "2026-11-30 15:27:18.697000+00:00"
}
```

状態は `Successful` で、Complete の約2時間12分後に実行されていました。しかし `dt=2026-11-04` は10ファイルのままでした。

| 確認した時刻（日本時間） | コンパクションの状態 | `dt=2026-11-04` のファイル数 | コミットの追加 |
| --- | --- | --- | --- |
| 11/30 22:23（Complete の約8分後） | `Not_Yet_Run` | 10 | なし |
| 12/1 7:31 | `Successful`（最後の実行は0:27） | 10 | なし |
| 12/1 21:58（約23時間44分後） | `Successful`（最後の実行は0:27のまま） | 10 | なし |

## 結果から分かること
自動コンパクションは実行されて `Successful` になりましたが、追加した10ファイルはまとめられませんでした。ファイル数、ファイル名、`$snapshots` のどれにも変化がありません。この後の22時25分にもコンパクションは実行されました。そのときは検証3で手動コンパクションを終えた後で、まとめる対象のない状態でも同じ `Successful` が表示されました。

![S3 コンソールのコンパクションの状態。ジョブステータスは成功](/images/s3tables-hive-migration-benchmark/s3-table-compaction-status.png)
*S3 コンソールの表示（手動コンパクションの後に撮影。最後の実行は22時25分）*

まとめられなかった理由は分かりませんでした。ほかの検証では次の結果が公開されています。どちらも公式の仕様ではありません。

| 情報源 | 公開されている内容 |
| --- | --- |
| [DevelopersIO（2025年5月）](https://dev.classmethod.jp/articles/s3-tables-file-compaction/) | データファイルが5つを超えると実行されているように見えた。著者は公式の記載ではないとしている |
| [サーバーワークス（2026年3月）](https://blog.serverworks.co.jp/2026/03/30/110305) | 1つのパーティションが596ファイル（約118 MB）まで増えた後、2〜3時間後に実行された |

今回の10ファイルは合計206,029バイトで、目標の512 MB に比べてごく小さい量です。これが関係している可能性はありますが検証していません。今回の結果は1つのテーブルで約24時間確認したもので、時間をさらに置いた場合や、ファイル数やサイズが違う場合は確認していません。

<br>

# 検証3 手動でコンパクションする
## Athena の OPTIMIZE
Athena には Iceberg テーブルのファイルをまとめる `OPTIMIZE` があります。移行先のテーブルに対して、Athena のコンソールで次の SQL を実行します。

```sql
OPTIMIZE orders_large REWRITE DATA USING BIN_PACK WHERE dt = '2026-11-04';
```

次のエラーになりました。プログラムから実行した場合も、`InvalidRequestException` で同じメッセージでした。

![Athena の OPTIMIZE のエラー。Queries of this type are not supported for this catalog](/images/s3tables-hive-migration-benchmark/athena-optimize-error.png)

> Queries of this type are not supported for this catalog
>
> 日本語訳：この種類のクエリは、このカタログではサポートされていません。

これはドキュメントどおりの結果です。[Athena のドキュメント](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)の制約の節は、次の文で例外を挙げています。

> All DDL operations supported for Iceberg tables are supported for S3 Tables with the following exceptions:
>
> 日本語訳：Iceberg テーブルで使えるすべての DDL 操作は S3 Tables でも使えますが、次の例外があります。

その例外の1つが次の項目です。

> `OPTIMIZE` and `VACUUM` – You can manage compaction and snapshot management in S3.
>
> 日本語訳：`OPTIMIZE` と `VACUUM`。コンパクションとスナップショットの管理は S3 で行えます。

この撮影は手動コンパクションの後ですが、手動コンパクションの前に実行した場合も同じエラーでした。

## Spark の rewrite_data_files
次に Iceberg の `rewrite_data_files` を Spark で実行します。Spark は手元の PC で動かしたので、追加の AWS リソースは作っていません。接続には [S3 Tables Catalog for Apache Iceberg](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-open-source-spark.html) を使います。

使ったバージョンは Java 17、PySpark 3.5.10 で、依存パッケージは次の3つです（[指定](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/compact.py#L13-L17)）。

| パッケージ | 役割 |
| --- | --- |
| `iceberg-spark-runtime-3.5_2.12:1.10.1` | Spark で Iceberg を扱う |
| `s3-tables-catalog-for-iceberg-runtime:0.1.8` | S3 Tables のテーブルをカタログとして参照する |
| `iceberg-aws-bundle:1.10.1` | データファイルの読み書きに使う AWS SDK |

:::message
最初は `iceberg-aws-bundle` を指定せずに実行し、`NoClassDefFoundError: software/amazon/awssdk/services/s3/model/S3Exception` で失敗しました。カタログのパッケージは内部に持つ SDK を使うため、データファイルの読み書きに使う S3 の SDK は別に指定する必要がありました。
:::

次のコマンドで実行します。仮想環境の作り方は README に記載しています。`aws login` の認証情報は、実行する間だけ環境変数に書き出します。

```bash
(eval "$(aws configure export-credentials --format env)" && AWS_REGION=ap-northeast-1 .venv-spark/bin/python -u compact.py)
```

引数は `--table`（省略時は `orders_large`）と `--partition`（省略時は `2026-11-04`）です。テーブルバケットの ARN は Terraform の出力から取得します。Spark のカタログ `s3t` を[設定](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/compact.py#L21-L33)してから、次の SQL を[実行](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/compact.py#L36-L42)します。

```sql
CALL s3t.system.rewrite_data_files(
    table => 'analytics.orders_large',
    strategy => 'binpack',
    where => "dt = '2026-11-04'"
)
```

## 結果
約8秒で終わりました（Spark の起動時間は含みません）。出力は次のとおりです。

```text
22:12:14 start: analytics.orders_large dt=2026-11-04
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
|rewritten_data_files_count|added_data_files_count|rewritten_bytes_count|failed_data_files_count|removed_delete_files_count|
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
|10                        |1                     |206029               |0                      |0                         |
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
22:12:22 done
```

10ファイルを1ファイルに書き直し、失敗したファイルはありません。書き直したデータの206,029バイトは、10ファイルの合計と一致します。

### パーティション
移行先の `orders_large$partitions` を確認すると、`dt=2026-11-04` は1ファイルになり、サイズは131,083バイト（約36%減）になりました。ほかの3パーティションのファイルは名前もサイズも変わっていません。

![Athena で $partitions を参照した結果。dt=2026-11-04 は1ファイル10000行](/images/s3tables-hive-migration-benchmark/athena-partitions-result.png)

### コミットの履歴
`orders_large$snapshots` は次の SQL で参照しました。

```sql
SELECT committed_at, operation,
       element_at(summary, 'engine-name') AS engine,
       element_at(summary, 'added-data-files') AS added_files,
       element_at(summary, 'deleted-data-files') AS deleted_files,
       element_at(summary, 'total-data-files') AS total_files
FROM "orders_large$snapshots"
ORDER BY committed_at;
```

![Athena で $snapshots を参照した結果。11件の append の後に spark の replace が1件](/images/s3tables-hive-migration-benchmark/athena-snapshots-result.png)

1行目が Start、2〜11行目が10回の Sync で、どれも `append` です。12行目が手動コンパクションで、`engine` が `spark`、種類が `replace` です。10ファイルを削除して1ファイルを追加し、テーブル全体は4ファイルになりました。行数は変わっていません。

## 結果から分かること
[Iceberg の仕様](https://iceberg.apache.org/spec/)では `replace` は次のように定義されています。

> `replace` -- Data and delete files were added and removed without changing table data; i.e., compaction, changing the data file format, or relocating data files.
>
> 日本語訳：テーブルのデータを変えずに、データファイルと削除ファイルを追加および削除します。つまりコンパクション、データファイルの形式の変更、データファイルの移動です。

今回のコミットは仕様どおりのコンパクションでした。自動コンパクションがまとめなかった10ファイルは、手動ではまとめられました。

<br>

# 検証4 コンパクションの前後を比べる
## 手順
同じテーブルを3回計測します。

| ラベル | 計測した時期 | テーブルの状態 |
| --- | --- | --- |
| `t3_before_compaction` | 11/30 Complete の直後 | `dt=2026-11-04` が10ファイル |
| `t4_morning_same_files` | 12/1 の朝 | 同じ（ファイルは変化なし） |
| `t5_manual_compaction` | 12/1 の手動コンパクションの直後 | `dt=2026-11-04` が1ファイル |

2回目の計測はテーブルを何も変えずに時間だけを置いたものです。時間帯による変動の目安にします。

## 結果
各15回の実行時間の中央値（最小〜最大）で、単位はミリ秒です。

| クエリ | コンパクション前（夜） | コンパクション前（翌朝） | 手動コンパクション後 |
| --- | --- | --- | --- |
| Q1 | 891（782〜2,326） | 1,153（701〜2,069） | 863（727〜1,792） |
| Q2 | 1,401（881〜2,852） | 1,530（891〜1,814） | 1,144（815〜3,113） |
| Q3 | 907（788〜2,913） | 984（785〜1,827） | 1,296（876〜2,869） |
| Q4 | 1,035（934〜1,977） | 1,086（937〜1,671） | 1,092（906〜2,530） |

スキャン量は次のとおりで、単位はバイトです。

| クエリ | コンパクション前（夜） | コンパクション前（翌朝） | 手動コンパクション後 |
| --- | --- | --- | --- |
| Q1 | 0 | 0 | 0 |
| Q2 | 57,852,280 | 57,852,280 | 57,838,081 |
| Q3 | 20,282,815 | 20,282,815 | 20,282,815 |
| Q4 | 153,864 | 153,864 | 153,864 |

同じ状態を測った1回目と2回目でも、中央値は51〜262ミリ秒変わりました。

Q3 は `dt=2026-11-02` だけを読むので、コンパクションの対象のパーティションを読みません。スキャン量も3回とも同じです。それでも手動コンパクション後の中央値は、前の2回より312〜389ミリ秒長くなりました。読むデータが変わらなくても、この程度は変動するということです。

## 結果から分かること
手動コンパクションの前後で、実行時間の違いは確認できませんでした。差は、読むデータが変わらない場合にも見られる変動の範囲です。

対象にした10ファイルは約206 KB で、テーブル全体の約0.2%です。この結果は「コンパクションをしても速くならない」ことを示すものではありません。小さいファイルがもっと多いテーブルでは、結果が変わる可能性があります。スキャン量は Q2 だけが約14 KB 減りました。対象のパーティションのデータが小さくなったためと考えられます。

<br>

# まとめ
検証の結果を、ドキュメントの説明との関係で整理します。

| 検証 | 結果 | ドキュメントの説明との関係 |
| --- | --- | --- |
| 移行の前後 | ファイル数、サイズ、スキャン量は減った。実行時間は Q1 以外では短くならなかった | ファイルの統合と再圧縮は説明どおり。実行時間を保証する説明ではない |
| 自動コンパクション | 状態は `Successful` だが、小さい10ファイルは約24時間まとめられなかった | 自動のスケジュールで実行されるという説明はあるが、実行条件の説明は見つからなかった |
| Athena の `OPTIMIZE` | エラーになった | 説明どおり |
| Spark の `rewrite_data_files` | 10ファイルが1ファイルになった | コミットは Iceberg の仕様の `replace` |
| コンパクションの前後 | 実行時間の違いは確認できなかった | 該当する説明はない |

今回の結果は、約289 MiB のテーブル、4つのクエリ、数百ミリ秒の差という条件で確認したものです。大きいデータ、ファイルがもっと多いテーブル、ほかのクエリエンジンは確認していません。

<br>

# 運用上の考慮点
今回の結果から、移行を運用する場合は次の点を考慮する必要があると考えます。

| 場面 | 考慮点 | 根拠 |
| --- | --- | --- |
| 移行の目的の整理 | クエリが速くなることを前提にしない。実際のクエリを移行の前後で計測する | 検証1 |
| 計測の方法 | 同じテーブルでも時間帯で値が変わるので、繰り返して計測し、可能なら比較する2つを交互に実行する | 検証1と検証4 |
| 料金 | Athena はスキャン量で課金されるので、実行時間と分けてスキャン量も比べる | 検証1のスキャン量。料金は測っていない |
| コンパクションの確認 | メンテナンスの状態だけで判断せず、`$partitions` のファイル数や `$snapshots` のコミットを確認する | 検証2 |
| 手動コンパクション | Athena の `OPTIMIZE` は使えないので、Spark などの実行環境と認証や権限を用意する必要がある | 検証3 |
| 書き込みとの競合 | 利用者の書き込みとコンパクションが競合すると、トランザクションが失敗する場合がある。書き込む処理には再試行を入れる | [ドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)。今回は確認していない |
| 保存するデータ量 | コンパクションは新しいファイルを書くので、古いファイルが削除されるまで保存するデータが増える可能性がある | [2本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)の Appendix。今回は測定していない |

<br>

# おわりに
本記事ではマネージド移行の前後のクエリ性能と、Complete の後のコンパクションを確認しました。移行でファイルはまとまりスキャン量は減りましたが、今回の条件では実行時間の短縮は確認できませんでした。シリーズはこの3本目で終わりです。

<br>

# 参考リンク
- [Maintenance for tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)
- [Considerations and limitations for maintenance jobs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
- [Register S3 table bucket catalogs and query Tables from Athena](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)
- [Accessing Amazon S3 tables with the Amazon S3 Tables Catalog for Apache Iceberg](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-open-source-spark.html)
- [Apache Iceberg Table Spec](https://iceberg.apache.org/spec/)
- [Amazon Athena の料金](https://aws.amazon.com/athena/pricing/)
- [DevelopersIO の移行の検証記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)
- [DevelopersIO のコンパクションの検証記事](https://dev.classmethod.jp/articles/s3-tables-file-compaction/)
- [サーバーワークスの移行の検証記事](https://blog.serverworks.co.jp/2026/03/30/110305)
