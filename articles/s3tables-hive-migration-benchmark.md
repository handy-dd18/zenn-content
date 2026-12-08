---
title: "S3 TablesのHive移行でAthenaのクエリは速くなるのか"
emoji: "📊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3tables", "iceberg", "athena", "spark"]
published: true
publication_name: "ariseanalytics"
---
この記事は[ARISE analytics Advent Calendar 2026](https://zenn.dev/ariseanalytics/articles/9f5ae8720fd714)の3日目の記事です。

# はじめに
本記事は Amazon S3 Tables で AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）の検証です。機能の概要は[1本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)で紹介しています。

移行ではデータのコピーと同時に小さいファイルの統合（コンパクション）と再圧縮が行われます。小さいファイルが多い Hive テーブルでは、移行するとクエリが速くなることを期待するかもしれません。  
本記事では Amazon Athena のクエリを使って次の2点を確認します。

- 移行の前後でクエリの実行時間とスキャン量がどう変わるか
- 移行の後に増えた小さいファイルをコンパクションすると、クエリの実行時間とスキャン量がどう変わるか

2点目を確認するまでの過程で自動コンパクションの結果と手動で実行する方法も記録しています。

移行直後のファイル数の変化は [DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でも確認されています。同記事の著者は Complete の直後にメンテナンスジョブの状態を確認していて、その時点で自動コンパクションは未実行でした。検証の時間内には実行を確認できていないと述べています。  
本記事では Complete の約24時間後まで確認します。

本記事はマネージド移行の検証を3つに分けたシリーズの3本目です。

1. [不整合ファイルの計画レビューと移行ポリシー](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-policy)
2. [Sync による差分の追従と切り替え](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)
3. 移行前後のクエリ性能とコンパクション（本記事）

<br>

# 結論
## 移行すると Athena のクエリは速くなるのか
**今回の条件では速くなったとは言えません。スキャン量は減りましたが、実行時間が短くなる傾向が見られたのは件数を数えるクエリだけでした。**

2万行のファイルを600個持つ約289 MiB のテーブルを移行し、移行元と移行先を交互に15回ずつ計測した結果は次のとおりです。

| クエリの内容 | スキャン量 | 実行時間の傾向 |
| --- | --- | --- |
| 全件の件数を数える | どちらも0 | 移行先が短い |
| 全期間の金額を合計する | 約37%減 | はっきりしない |
| 1日分を状態ごとに集計する | 約36%減 | 移行先が長い |
| 注文IDを指定して1件を検索する | 約22%減 | 移行先が長い |

差はどれも数百ミリ秒です。同じテーブルを別の時間に測っても数百ミリ秒変わることがあったので、差の大きさはほかの条件にそのまま当てはめられません。

## コンパクションすると速くなるのか
**今回の条件では速くなったことを確認できませんでした。**

移行の後に小さい10ファイルを追加しました。自動コンパクションは Complete の約24時間後までこの10ファイルをまとめなかったので、Spark で手動コンパクションして前後を比べました。

## 結果を読むときの前提
今回のデータは列が6つで1,200万行の1種類だけです。コンパクションの対象は約206 KB で、テーブル全体の約0.2%でした。移行やコンパクションの効果が出る条件がそろっていなかった可能性があります。この結果は「移行やコンパクションをしてもクエリは速くならない」ことを示すものではありません。また、Athena や S3 の内部のキャッシュのように、制御も確認もできていない要因があります（[計測で考慮したことと考慮できていないこと](#計測で考慮したことと考慮できていないこと)）。

手順の詳細や補足の情報は折りたたんでいます。

<br>

# 前提知識
## コンパクション
コンパクションはテーブルの内容を変えずに小さいデータファイルをまとめて大きいファイルに書き直す処理です。小さいファイルが多いとクエリのたびに多くのファイルを開くことになります。

[S3 Tables のメンテナンス](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)ではコンパクションはテーブルごとに設定し、デフォルトで有効です。移行で作られたテーブルの今回の設定は、目標ファイルサイズが512 MB、戦略が binpack（小さいファイルを詰め直す方式）でした。[移行の設定のドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)にある既定値と同じです。実行のタイミングについて、[メンテナンスの考慮事項](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)には次の説明があります。

> Compaction occurs on an automated schedule.
>
> 日本語訳：コンパクションは自動のスケジュールで実行されます。

確認した範囲のドキュメントでは、何ファイルあれば対象になるかといった実行条件の説明は見つかりませんでした。

小さいファイルとクエリ性能の関係について、[Athena のチューニングのドキュメント](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)には次の説明があります。

> Datasets that consist of many small files result in poor overall query performance.
>
> 日本語訳：多数の小さいファイルで構成されるデータセットは、クエリ全体の性能が低くなります。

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
| 移行の前後とコンパクションの前後 | クエリの実行時間とスキャン量 | 3本目（本記事） |

## 検証環境
東京リージョンで検証しました。環境は1本目の記事と同じで、コードは GitHub で公開しています。

https://github.com/handy-dd18/s3tables-hive-iceberg-migration

環境は2回作りました。1回目は移行の前後の比較（検証1）に使い、2回目はコンパクションの前後の比較（検証2）に使いました。コードとテストデータは同じで、移行元と移行直後の移行先のサイズは2回とも1バイト単位で一致しました。

## スクリプトと引数
移行の操作と計測には Python スクリプトの `benchmark.py` を使います。操作の一覧は必要に応じて参照してください。

:::details 操作と引数の一覧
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
:::

## テストデータ
移行元の `orders_large` テーブルは `dt` でパーティションを分けます。3日分のパーティションに2万行の Parquet ファイルを200個ずつ置きます（計600ファイル、1,200万行、302,533,950バイト）。ファイルは Snappy で圧縮します。

| パーティション | ファイル名 | 1ファイルの行数 | `order_id` |
| --- | --- | --- | --- |
| `dt=2026-11-01` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 1〜4,000,000 |
| `dt=2026-11-02` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 4,000,001〜8,000,000 |
| `dt=2026-11-03` | `part-000.parquet`〜`part-199.parquet` | 20,000 | 8,000,001〜12,000,000 |
| `dt=2026-11-04`（検証2で追加） | `part-000.parquet`〜`part-009.parquet` | 1,000 | 100,000,001〜100,010,000 |

### 列構成
列は `order_id`、`customer_id`、`amount`、`status`、`ordered_at` の5つと、パーティション列の `dt` です。

:::details 列の型と値、データを作成するコマンド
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
:::

## 計測するクエリ
性質の違う4つの[クエリ](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L11-L16)を使います。`<テーブル>` は `orders_large` です。

```sql
-- Q1（件数）全件の件数
SELECT count(*) FROM <テーブル>;
-- Q2（全体の合計）全パーティションの金額の合計
SELECT sum(amount) FROM <テーブル>;
-- Q3（1日分の集計）パーティションを1つに絞った集計
SELECT status, count(*), sum(amount) FROM <テーブル> WHERE dt = '2026-11-02' GROUP BY status;
-- Q4（1件の検索）注文IDを指定した検索
SELECT * FROM <テーブル> WHERE order_id = 6000000;
```

Q4（1件の検索）の `6000000` は、`dt=2026-11-03` までの `order_id` の最大値を2で割った値です。スクリプトが[計算](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L43-L48)します。移行元への SQL はカタログ `AwsDataCatalog`、移行先への SQL はカタログ `s3tablescatalog/hive-mig-dest` で実行します。

## 計測で考慮したことと考慮できていないこと
クエリの実行時間はテーブル以外の要因でも変わります。今回は次のように扱いました。

結果の再利用は使われておらず、1回目の実行だけが遅くなる傾向も見られませんでした。一方で、実行の順序の入れ替え、内部のキャッシュ、並列数などは考慮できていません。

:::details 要因ごとの扱い
| 要因 | 今回の扱い |
| --- | --- |
| クエリ結果の再利用 | 指定していない。全340回の記録で、結果が再利用されていないことを確認した |
| 1回目の実行だけが遅くなる影響（ウォームアップ） | 記録を確認した。1回目が2回目以降の中央値より長かったのは28組中14組で、1回目が遅い傾向は見られなかった |
| 時間帯や共有環境の変動 | 移行の前後は交互に実行した。コンパクションの前後は交互にできないので、テーブルを変えずに時間だけを置いた計測を加えた |
| 実行の順序 | 交互の計測は毎回、移行元、移行先の順で、順序は入れ替えていない |
| Athena や S3 の内部のキャッシュ | 利用者から制御や確認ができず、影響は分からない |
| Athena のエンジンのバージョン、Parquet の行グループの数、読み込みの並列数 | 記録や確認をしていない |

28組はラベル7種類と4つのクエリの組み合わせです。ここでのウォームアップの確認は傾向を見たもので、内部のキャッシュの影響がないことを示すものではありません。
:::

## 検証の流れ
:::details 実行したコマンドと時期の一覧
次の順で実行しました。1回目の環境では順1と2を続けて実行しました。2回目の環境で Complete した後の時期は、Complete からの経過で示します。

| 順 | 本記事の該当箇所 | 実行したコマンド（`python3 benchmark.py` は省略） | 時期 |
| --- | --- | --- | --- |
| 1 | 検証1 | `setup`、`bench t1_hive --source hive` | 移行の前（1回目の環境） |
| 2 | 検証1 | `start`、`bench t2_migrated --source dest`、`bench-pair`、`files` | Start の直後 |
| 3 | 検証2 | `setup`、`start`、`small-sync`、`files` | 2回目の環境 |
| 4 | 検証2 | `complete`、`files`、`bench t3_before_compaction --source dest --runs 15` | Complete の直後 |
| 5 | 検証2 | `bench t4_morning_same_files --source dest --runs 15` | Complete の約9時間後 |
| 6 | 検証2 | `maintenance`、`files`、`snapshots` | Complete の約8分後、約9時間後、約24時間後 |
| 7 | 検証2 | Athena の `OPTIMIZE`、`compact.py` | Complete の約24時間後 |
| 8 | 検証2 | `files`、`snapshots`、`bench t5_manual_compaction --source dest --runs 15` | 手動コンパクションの直後 |
:::

<br>

# 検証1 移行の前後でクエリは速くなるか
## 手順
移行前の移行元を計測してから Start を実行し、移行元と移行先を交互に計測します。移行元は移行しても変更されないので、移行の後も同じ状態で計測できます。

```bash
python3 benchmark.py bench t1_hive --source hive
python3 benchmark.py start
python3 benchmark.py bench t2_migrated --source dest
python3 benchmark.py bench-pair
```

:::details 各コマンドが実行する処理
`start` は移行元と移行先のテーブル名を `orders_large` にして `StartTableMigration` API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L39-L40)）。呼び出しの内容は[2本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)の `start` と同じで、テーブル名だけが違います。移行ポリシーと移行先のスキーマは指定していません。

`bench-pair` は同じクエリを移行元、移行先の順に続けて実行し、これを15回繰り返します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L55-L58)）。時間帯による変動の影響を小さくするためです。`bench` と `bench-pair` の1回分は、Athena の `StartQueryExecution` を呼び出して完了を待ち、`GetQueryExecution` の統計値を記録する処理です（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/common.py#L112-L135)）。
:::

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
| Q1（件数） | 0バイト | 0バイト | 変化なし |
| Q2（全体の合計） | 91,751,586バイト | 57,795,213バイト | 約37%減 |
| Q3（1日分の集計） | 31,616,021バイト | 20,282,815バイト | 約36%減 |
| Q4（1件の検索） | 197,768バイト | 153,864バイト | 約22%減 |

### 実行時間
次の表は `bench-pair` の15回の結果で、単位はミリ秒です。右の2列は、同じ回に続けて実行した2つの値を比べたものです。

| クエリ | 移行元の中央値（最小〜最大） | 移行先の中央値（最小〜最大） | 15回のうち移行先が長かった回数 | 回ごとの差の中央値 |
| --- | --- | --- | --- | --- |
| Q1（件数） | 1,110（820〜1,771） | 787（650〜1,930） | 2回 | -148 |
| Q2（全体の合計） | 1,190（875〜1,709） | 1,594（774〜2,833） | 9回 | +203 |
| Q3（1日分の集計） | 764（642〜1,713） | 1,125（795〜2,495） | 14回 | +431 |
| Q4（1件の検索） | 892（797〜1,324） | 1,069（912〜2,886） | 13回 | +188 |

1日分の集計（Q3）と1件の検索（Q4）は、多くの回で移行先の方が長くなりました。件数（Q1）は多くの回で移行先が短くなりました。全体の合計（Q2）は長い回と短い回が混ざっていて、傾向があるとは言いにくい結果です。各15回の1回目を除いて比べても、この向きは変わりませんでした。交互に計測する前の5回ずつの計測（`t1_hive` と `t2_migrated`）でも、中央値は件数だけ移行先が短く、ほかの3つは長くなりました。

### 時間の内訳
:::details 計画の時間と実行時間の内訳
`bench-stats` で、Athena が記録した計画の時間と実行時間の中央値を確認します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/common.py#L138-L156)）。単位はミリ秒で、それぞれ移行元から移行先への変化です。

| クエリ | 計画の時間 | 実行時間 |
| --- | --- | --- |
| Q1（件数） | 360 から 191 | 1,110 から 787 |
| Q2（全体の合計） | 326 から 216 | 1,190 から 1,594 |
| Q3（1日分の集計） | 143 から 178 | 764 から 1,125 |
| Q4（1件の検索） | 346 から 154 | 892 から 1,069 |
:::

1日分の集計（Q3）と1件の検索（Q4）で実行時間が長くなった分は、計画の時間の差では説明できません。1件の検索は移行先の方が計画の時間が短いのに、実行時間は長くなりました。

## ほかの検証との比較
Hive のテーブルと Iceberg のテーブルの性能を比べた検証が公開されています。どちらも本記事とはデータや条件が違います。

| 情報源 | 比較した条件 | 実行時間の結果 | スキャン量の結果 |
| --- | --- | --- | --- |
| [サーバーワークス（2025年11月）](https://blog.serverworks.co.jp/s3tablesvsparquet) | 4.32億件。Hive 形式の Parquet と S3 Tables。5種類のクエリを各5回の平均 | 5種類すべてで Hive 形式の方が短い | 5種類中4種類で S3 Tables が少ない |
| [Sansan（2025年9月）](https://buildersbox.corp-sansan.com/entry/2025/09/17/120000) | 約15.8億件。31日分で Hive 形式の Parquet は220,100ファイル、Iceberg は930ファイル（S3 Tables かは記載なし）。6種類のクエリを各10回の平均 | 6種類中5種類で Iceberg が短い。ID を指定した1件の取得は Parquet が短い | クエリによって分かれる |

サーバーワークスの記事は、データの構造、量、クエリの方法によって優位性が逆転する可能性があると述べています。2つの検証と今回の結果を合わせると、Iceberg にすれば実行時間が短くなるとは決まらず、ファイルの数やクエリの内容で結果が変わると考えられます。ただし条件の違う3つの結果を並べたもので、どの条件が結果を分けたかは分かりません。

## 結果から分かること
スキャン量は件数（Q1）を除いて減りました。しかし実行時間が短くなる傾向があったのは件数だけでした。

今回の移行元は1ファイルが約0.5 MB の600ファイルです。上の比較にある220,100ファイルのような規模ではなく、移行元でもクエリは1秒前後で終わりました。そのため、ファイルをまとめる効果が出る条件がそろっていなかった可能性があります。

実行時間が長くなったクエリがある理由は分かりません。仮説の1つは並列に読む単位の違いです。[Athena のチューニングのドキュメント](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)は、圧縮の節で、分割して読めないファイルを説明した後に次のように述べています。

> it's better to have neither too many files nor too few.
>
> 日本語訳：ファイルは多すぎても少なすぎてもよくありません。

これは主に圧縮ファイルを想定した説明です。Parquet は行グループの単位で分けて読めるため、今回に当てはまるかは分かりません。確かめるには、移行先の行グループの数と読み込みの並列数を確認するか、パーティションあたりのファイル数が多くなるデータ量で比べる必要があります。今回はどちらも確認していません。

Athena の[料金](https://aws.amazon.com/athena/pricing/)はスキャン量に応じて決まるので、スキャン量が減るクエリは料金を下げられる可能性があります。ただし今回のスキャン量は1回あたり100 MB 未満と小さく、料金の差は測っていません。

<br>

# 検証2 コンパクションの前後でクエリは速くなるか
## 検証の進め方
次の順で進めます。クエリの比較が目的で、1から3はその準備です。

1. 移行先に小さいファイルを複数作る
2. Complete して、自動コンパクションを待つ
3. まとめられなかったので、手動でコンパクションする
4. コンパクションの前後でクエリを比べる

## 小さいファイルを用意する
2回目の環境で移行を開始した後、移行元に1,000行のファイルを1つ追加して Sync する操作を10回繰り返します。移行先に小さいファイルを複数作るためです。10ファイルを1回の Sync で反映すると、移行ジョブの中で1つのファイルにまとめて書かれる可能性があります。

```bash
python3 benchmark.py small-sync
python3 benchmark.py files
python3 benchmark.py complete
```

:::details small-sync と complete が実行する処理
`small-sync` は次の処理を `part-000.parquet` から `part-009.parquet` まで繰り返します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L70-L86)）。

1. ファイルを `hive/orders_large/dt=2026-11-04/` にアップロードする
2. `MSCK REPAIR TABLE orders_large` でパーティションを登録する
3. `SyncTableMigration` API を呼び出して成功するまで待つ

`complete` は移行先テーブルの ARN を指定して `CompleteTableMigration` API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L89-L90)）。
:::

Sync はすべて成功しました。1回あたり約2分半〜4分で、10回で約33分でした。

Complete の直前の移行先は次の状態でした。`dt=2026-11-04` が10ファイルです。

```text
partition | record_count | file_count | total_size
{dt=2026-11-01} | 4000000 | 1 | 43025354
{dt=2026-11-02} | 4000000 | 1 | 43021737
{dt=2026-11-03} | 4000000 | 1 | 43031582
{dt=2026-11-04} | 10000 | 10 | 206029
```

この状態で Complete しました。

## 自動コンパクションを待った結果
`maintenance` は `GetTableMaintenanceConfiguration` と `GetTableMaintenanceJobStatus` の2つの API を呼び出します（[コード](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/benchmark.py#L93-L101)）。

```bash
python3 benchmark.py maintenance
```

Complete からの経過時間ごとの結果は次のとおりです。まとめられたかどうかは `$partitions` のファイル数と `$snapshots` で確認しました。

| Complete からの経過 | コンパクションの状態 | `dt=2026-11-04` のファイル数 | コンパクションのコミット |
| --- | --- | --- | --- |
| 約8分後 | `Not_Yet_Run` | 10 | なし |
| 約9時間後 | `Successful`（約2時間12分後の実行） | 10 | なし |
| 約24時間後 | `Successful`（約2時間12分後の実行のまま） | 10 | なし |

自動コンパクションは実行されて `Successful` になりましたが、追加した10ファイルはまとめられませんでした。

![S3 コンソールのコンパクションの状態。ジョブステータスは成功](/images/s3tables-hive-migration-benchmark/s3-table-compaction-status.png)
*S3 コンソールの表示。手動コンパクションの後に撮影したため、画面の最終実行日時は表の後にもう一度実行されたときのものです*

まとめられなかった理由は分かりませんでした。実行条件の公式な説明は見つからず、公開されている検証の内容もそれぞれ違います。

:::details 公開されているほかの検証と、理由として考えたこと
ほかの検証では次の結果が公開されています。どちらも公式の仕様ではありません。

| 情報源 | 公開されている内容 |
| --- | --- |
| [DevelopersIO（2025年5月）](https://dev.classmethod.jp/articles/s3-tables-file-compaction/) | データファイルが5つを超えると実行されているように見えた。著者は公式の記載ではないとしている |
| [サーバーワークス（2026年3月）](https://blog.serverworks.co.jp/2026/03/30/110305) | 1つのパーティションが596ファイル（約118 MB）まで増えた後、2〜3時間後に実行された |

今回の10ファイルは合計206,029バイトで、目標の512 MB に比べてごく小さい量です。これが関係している可能性はありますが検証していません。今回の結果は1つのテーブルで約24時間確認したもので、時間をさらに置いた場合や、ファイル数やサイズが違う場合は確認していません。
:::

## 手動でコンパクションする
### Athena の OPTIMIZE
Athena には Iceberg テーブルのファイルをまとめる `OPTIMIZE` があります。移行先のテーブルに対して、Athena のコンソールで次の SQL を実行します。

```sql
OPTIMIZE orders_large REWRITE DATA USING BIN_PACK WHERE dt = '2026-11-04';
```

次のエラーになりました。プログラムから実行した場合も、`InvalidRequestException` で同じメッセージでした。

![Athena の OPTIMIZE のエラー。Queries of this type are not supported for this catalog](/images/s3tables-hive-migration-benchmark/athena-optimize-error.png)

> Queries of this type are not supported for this catalog
>
> 日本語訳：この種類のクエリは、このカタログではサポートされていません。

これはドキュメントどおりの結果です。Athena のドキュメントでは、S3 Tables で `OPTIMIZE` と `VACUUM` は使えないとされています。

:::details Athena のドキュメントの記載
[Athena のドキュメント](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)の制約の節は、次の文で例外を挙げています。

> All DDL operations supported for Iceberg tables are supported for S3 Tables with the following exceptions:
>
> 日本語訳：Iceberg テーブルで使えるすべての DDL 操作は S3 Tables でも使えますが、次の例外があります。

その例外の1つが次の項目です。

> `OPTIMIZE` and `VACUUM` – You can manage compaction and snapshot management in S3.
>
> 日本語訳：`OPTIMIZE` と `VACUUM`。コンパクションとスナップショットの管理は S3 で行えます。

画像は手動コンパクションの後に撮影したものですが、手動コンパクションの前に実行した場合も同じエラーでした。
:::

### Spark の rewrite_data_files
次に Iceberg の `rewrite_data_files` を Spark で実行します。Spark は手元の PC で動かしたので、追加の AWS リソースは作っていません。接続には [S3 Tables Catalog for Apache Iceberg](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-open-source-spark.html) を使います。

:::details 使ったバージョンと依存パッケージ
使ったバージョンは Java 17、PySpark 3.5.10 で、依存パッケージは次の3つです（[指定](https://github.com/handy-dd18/s3tables-hive-iceberg-migration/blob/2106c951d742dcf65e144b91f3db5f8f1e43ec49/compact.py#L13-L17)）。

| パッケージ | 役割 |
| --- | --- |
| `iceberg-spark-runtime-3.5_2.12:1.10.1` | Spark で Iceberg を扱う |
| `s3-tables-catalog-for-iceberg-runtime:0.1.8` | S3 Tables のテーブルをカタログとして参照する |
| `iceberg-aws-bundle:1.10.1` | データファイルの読み書きに使う AWS SDK |
:::

:::message
最初は `iceberg-aws-bundle` を指定せずに実行し、`NoClassDefFoundError: software/amazon/awssdk/services/s3/model/S3Exception` で失敗しました。カタログのパッケージは内部に持つ SDK を使うため、データファイルの読み書きに使う S3 の SDK は別に指定する必要がありました。
:::

手元の PC で `compact.py` を実行し、`dt=2026-11-04` を対象に `rewrite_data_files` を呼び出します。

:::details 実行コマンドと SQL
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
:::

#### 結果
約8秒で終わりました（Spark の起動時間は含みません）。出力は次のとおりです。

```text
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
|rewritten_data_files_count|added_data_files_count|rewritten_bytes_count|failed_data_files_count|removed_delete_files_count|
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
|10                        |1                     |206029               |0                      |0                         |
+--------------------------+----------------------+---------------------+-----------------------+--------------------------+
```

10ファイルを1ファイルに書き直し、失敗したファイルはありません。書き直したデータの206,029バイトは、10ファイルの合計と一致します。

#### パーティション
移行先の `orders_large$partitions` を確認すると、`dt=2026-11-04` は1ファイルになり、サイズは131,083バイト（約36%減）になりました。ほかの3パーティションのファイルは名前もサイズも変わっていません。

![Athena で $partitions を参照した結果。dt=2026-11-04 は1ファイル10000行](/images/s3tables-hive-migration-benchmark/athena-partitions-result.png)

#### コミットの履歴
:::details 参照に使った SQL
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
:::

![Athena で $snapshots を参照した結果。11件の append の後に spark の replace が1件](/images/s3tables-hive-migration-benchmark/athena-snapshots-result.png)

1行目が Start、2〜11行目が10回の Sync で、どれも `append` です。12行目が手動コンパクションで、`engine` が `spark`、種類が `replace` です。10ファイルを削除して1ファイルを追加し、テーブル全体は4ファイルになりました。行数は変わっていません。

[Iceberg の仕様](https://iceberg.apache.org/spec/)では `replace` は次のように定義されています。

> `replace` -- Data and delete files were added and removed without changing table data; i.e., compaction, changing the data file format, or relocating data files.
>
> 日本語訳：テーブルのデータを変えずに、データファイルと削除ファイルを追加および削除します。つまりコンパクション、データファイルの形式の変更、データファイルの移動です。

今回のコミットは仕様どおりのコンパクションでした。自動コンパクションがまとめなかった10ファイルは、手動ではまとめられました。

## クエリを比べる
### 手順
同じテーブルを3回計測します。

| ラベル | 計測した時期 | テーブルの状態 |
| --- | --- | --- |
| `t3_before_compaction` | Complete の直後 | `dt=2026-11-04` が10ファイル |
| `t4_morning_same_files` | Complete の約9時間後 | 同じ（ファイルは変化なし） |
| `t5_manual_compaction` | 手動コンパクションの直後（Complete の約24時間後） | `dt=2026-11-04` が1ファイル |

2回目の計測はテーブルを何も変えずに時間だけを置いたもので、テーブル以外の要因による変動の目安にします。

### 結果
各15回の実行時間の中央値（最小〜最大）で、単位はミリ秒です。

| クエリ | コンパクション前（夜） | コンパクション前（翌朝） | 手動コンパクション後 |
| --- | --- | --- | --- |
| Q1（件数） | 891（782〜2,326） | 1,153（701〜2,069） | 863（727〜1,792） |
| Q2（全体の合計） | 1,401（881〜2,852） | 1,530（891〜1,814） | 1,144（815〜3,113） |
| Q3（1日分の集計） | 907（788〜2,913） | 984（785〜1,827） | 1,296（876〜2,869） |
| Q4（1件の検索） | 1,035（934〜1,977） | 1,086（937〜1,671） | 1,092（906〜2,530） |

スキャン量は次のとおりで単位はバイトです。

| クエリ | コンパクション前（夜） | コンパクション前（翌朝） | 手動コンパクション後 |
| --- | --- | --- | --- |
| Q1（件数） | 0 | 0 | 0 |
| Q2（全体の合計） | 57,852,280 | 57,852,280 | 57,838,081 |
| Q3（1日分の集計） | 20,282,815 | 20,282,815 | 20,282,815 |
| Q4（1件の検索） | 153,864 | 153,864 | 153,864 |

同じ状態を測った1回目と2回目でも中央値は51〜262ミリ秒変わりました。

1日分の集計（Q3）は `dt=2026-11-02` だけを読むので、コンパクションの対象のパーティションを読みません。スキャン量も3回とも同じです。それでも手動コンパクション後の中央値は、前の2回より312〜389ミリ秒長くなりました。読むデータが変わらなくても、この程度は変動するということです。

## 結果から分かること
手動コンパクションの前後で実行時間の違いは確認できませんでした。差は読むデータが変わらない場合にも見られた変動の範囲です。スキャン量は全体の合計（Q2）だけが約14 KB 減りました。対象のパーティションのデータが小さくなったためと考えられます。

今回は効果を確認できる条件がそろっていなかった可能性があります。対象は10ファイル、約206 KB で、テーブル全体の約0.2%です。データも1種類で、クエリは4つだけです。小さいファイルがもっと多いテーブルや、そのファイルを多く読むクエリでは、結果が変わる可能性があります。

<br>

# まとめ
2つの問いに対する結果は次のとおりです。

| 問い | 結果 |
| --- | --- |
| 移行するとクエリは速くなるのか | スキャン量は件数以外で減った。実行時間が短くなる傾向があったのは件数だけだった |
| コンパクションするとクエリは速くなるのか | 手動コンパクションの前後で実行時間の違いは確認できなかった |

コンパクションを実行する過程で分かったことをドキュメントの説明との関係で整理します。

| 確認したこと | 結果 | ドキュメントの説明との関係 |
| --- | --- | --- |
| 自動コンパクション | `Successful` になったが、小さい10ファイルは約24時間まとめられなかった | 自動のスケジュールで実行されるという説明はあるが、実行条件の説明は見つからなかった |
| Athena の `OPTIMIZE` | エラーになった | 説明どおり |
| Spark の `rewrite_data_files` | 10ファイルが1ファイルになった | コミットは Iceberg の仕様の `replace` |

今回の結果は列が6つの1,200万行（約289 MiB）のテーブル1種類と4つのクエリで確認したもので、差は数百ミリ秒でした。データの種類や量が限られていて、移行やコンパクションの効果が出る条件がそろっていなかった可能性があります。大きいデータ、列の多いテーブル、ファイルがもっと多いテーブル、結合を含むクエリ、ほかのクエリエンジンは確認していません。

<br>

# 運用上の考慮点
今回の結果から移行を運用する場合は次の点を考慮する必要があると考えます。

| 場面 | 考慮点 | 根拠 |
| --- | --- | --- |
| 移行の目的の整理 | クエリが速くなることを前提にしない。実際のクエリを移行の前後で計測する | 検証1 |
| 計測の方法 | 同じテーブルでも値が変わるので、結果の再利用を無効にして繰り返し計測し、可能なら比較する2つを交互に実行する | 検証1と検証2 |
| 料金 | Athena はスキャン量で課金されるので、実行時間と分けてスキャン量も比べる | 検証1のスキャン量。料金は測っていない |
| コンパクションの確認 | 状態が `Successful` でもファイル数が変わらないことがあったので、`$partitions` のファイル数や `$snapshots` のコミットを確認する | 検証2 |
| 手動コンパクション | Athena の `OPTIMIZE` は使えないので、Spark などの実行環境と認証や権限を用意する必要がある | 検証2 |
| 書き込みとの競合 | 利用者の書き込みとコンパクションが競合すると、トランザクションが失敗する場合がある。書き込む処理には再試行を入れる | [ドキュメント](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)。今回は確認していない |
| 保存するデータ量 | コンパクションは新しいファイルを書くので、古いファイルが削除されるまで保存するデータが増える可能性がある | [2本目の記事](https://zenn.dev/ariseanalytics/articles/s3tables-hive-migration-sync)の Appendix。今回は測定していない |

<br>

# おわりに
本記事ではマネージド移行の前後とコンパクションの前後のクエリ性能を確認しました。移行でファイルはまとまりスキャン量は減りましたが、今回の条件ではどちらも実行時間の短縮を確認できませんでした。シリーズはこの3本目で終わりです。

<br>

# 参考リンク
- [Maintenance for tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-maintenance.html)
- [Considerations and limitations for maintenance jobs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-considerations.html)
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
- [Register S3 table bucket catalogs and query Tables from Athena](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)
- [Accessing Amazon S3 tables with the Amazon S3 Tables Catalog for Apache Iceberg](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-open-source-spark.html)
- [Apache Iceberg Table Spec](https://iceberg.apache.org/spec/)
- [Optimize data（Athena のチューニング）](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
- [サーバーワークスの S3 Tables と Parquet の性能比較](https://blog.serverworks.co.jp/s3tablesvsparquet)
- [Sansan の json、Parquet、Iceberg の性能比較](https://buildersbox.corp-sansan.com/entry/2025/09/17/120000)
- [Amazon Athena の料金](https://aws.amazon.com/athena/pricing/)
- [DevelopersIO の移行の検証記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)
- [DevelopersIO のコンパクションの検証記事](https://dev.classmethod.jp/articles/s3-tables-file-compaction/)
- [サーバーワークスの移行の検証記事](https://blog.serverworks.co.jp/2026/03/30/110305)
