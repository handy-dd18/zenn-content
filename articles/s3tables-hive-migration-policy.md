---
title: "S3 TablesのHive移行は不整合ファイルを事前に検出できるか"
emoji: "🔍"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
<!--
公開前の確認
- スクリーンショットを入れる場合は /images/s3tables-hive-migration-policy/ に置く
- シリーズの他の記事のURLは公開後に差し込む
- 後片付け（cleanup.sh）は動作確認後に記述を見直す
- 定義にない列を追加したファイルがサンプルの場合を検証し、結論・まとめの表・おわりにの「未検証」を更新する
-->

# はじめに
Amazon S3 Tables で、AWS Glue Data Catalog の Apache Hive テーブルを Apache Iceberg テーブルへ移行する機能（マネージド移行）が提供されました。

https://aws.amazon.com/jp/blogs/news/amazon-s3-tables-now-offer-managed-migration-of-apache-hive-tables-to-apache-iceberg/

この機能は、AWS Glue Data Catalog に登録した Parquet 形式の Hive 外部テーブルを、S3 Tables の Iceberg テーブルへ移したい場合に使えます。データのコピーや型の変換は S3 Tables の移行ジョブとして実行されるため、利用者が変換用の計算リソースを用意する必要はありません。移行元のテーブルは変更されず、移行ジョブの実行中も読み書きできます。

移行は、大まかに次の流れで実施します。

1. Start で移行元を確認してから、移行先テーブルを作成してデータをコピーします。データをコピーする前に止めて、計画をレビューすることもできます。
2. Sync で前回以降の変更分をコピーします（任意で、何回でも実行できます）。
3. Complete で移行先を読み書きできる状態にします（取り消しはできません）。

コンソールを使った基本的な移行の流れは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)で紹介されています。

長く運用している Hive テーブルには、途中で列が増えたファイルや、型の違うファイルが混ざっていることがあります。本記事では、このようなファイルが同じパーティションに混ざっている場合を対象に、Start の手順で次の2点を確認します。

- データをコピーする前の計画レビューで、不整合のあるファイルを見つけられるか
- 移行ポリシー（`fail` / `drop` / `setNull`）によって、移行結果がどう変わるか

本記事は、マネージド移行の検証を3つに分けたシリーズの1本目です。

1. 不整合ファイルの事前レビューと移行ポリシー（本記事）
2. Sync による差分の追従と切り替え
3. 移行前後のクエリ性能とコンパクション

<br>

# 結論
今回の事前レビューで検知できた不整合は、サンプルに選ばれたファイルの型の違いだけでした。正常な5ファイルに不整合のある2ファイルを加え（各500行、1パーティション）、事前レビューを2回実行した結果は次のとおりです。

| 不整合 | そのファイルがサンプルの場合 | サンプル以外の場合 |
| --- | --- | --- |
| 型の違い（`int` の列を INT64 で保持） | 検知できた | 検知できなかった |
| 定義にない列の追加 | 未検証 | 検知できなかった |

事前レビューで指摘がなかった回の移行を承認すると、2つの不整合が検出されて失敗しました。移行ポリシーによる違いは次のとおりです。

- `fail` では、不整合のある2ファイルだけでなく、正常な5ファイルも移行されませんでした
- `drop` と `setNull` を指定すると、7ファイルすべてが移行されました
- `drop` では定義にない列が除かれ、`setNull` では型が違うファイルの500件の値が null になりました。移行の状態は成功で、失敗は0件でした

<br>

# 計画レビューと移行ポリシー
Start は `planning`（移行元の確認と互換性レポートの出力）、`migrating`（変換してコミット）の順に進みます。`reviewMigrationPlan` を `true` にすると、`planning` の後の `pendingReview` で止まります。

ドキュメントには、`planning` で型を確認する対象は、Glue のテーブル定義とサンプルのデータファイルだと書かれています。

移行ポリシーには2つの設定があります。どちらもデフォルトは `fail` で、Start の後には変更できません。

| 設定 | 対象 | 指定できる値 |
| --- | --- | --- |
| `unmatchedSourceFieldsPolicy` | 移行先のスキーマにない列 | `fail`：そのファイルを失敗にする / `drop`：列を除いて移行する |
| `incompatibleValuesPolicy` | 移行先の型に変換できない nullable の列 | `fail`：移行を失敗にする / `setNull`：null で書き込む |

型の変換ルールでは、`bigint` を `int` にするような型を狭める変換は非互換（Incompatible）に分類されます。ファイルの型が Glue の列の型と異なる場合にも、同じルールが適用されます。

<br>

# 検証環境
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

環境の作成手順は、リポジトリの README を参照してください。Terraform は、記事2と3で使うリソースもまとめて作成します。

:::message
Athena から移行先テーブルを参照するには、AWS 分析サービスとの統合（`s3tablescatalog` カタログ）が必要です。今回は Terraform でテーブルバケットを作成しただけでは有効にならず、移行先へのクエリが `CATALOG_NOT_FOUND` になりました。[ドキュメントの AWS CLI の手順](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-aws.html#integrate-cli)でカタログを作成しています。
:::

<br>

## テストデータ
同じパーティション（`dt=2026-11-01`）に、500行の Parquet ファイルを7個置きます。Glue テーブルでは、`customer_id` を `int` で定義しています。

| ファイル | 内容 | order_id |
| --- | --- | --- |
| `part-000`〜`part-004` | Glue の定義どおり | 1〜2500 |
| `extra_column` | 定義にない `audit` 列がある | 2501〜3000 |
| `type_mismatch` | `customer_id` を INT64 で持つ | 3001〜3500 |

`type_mismatch` の `customer_id` は 1〜10000 の値で、すべて `int` の範囲に収まります。

次のコマンドで、テストデータを用意します。

```bash
python3 policy.py setup
```

移行前に、移行元の Hive テーブルを Athena で集計しました。

```sql
SELECT count(*), count(customer_id) FROM orders_dirty;
```

| `count(*)` | `count(customer_id)` |
| --- | --- |
| 3500 | 3500 |

型の違うファイルがあってもクエリは成功し、`customer_id` は3,500件すべて値がありました。

<br>

# 事前レビューで分かること
移行ポリシーはデフォルトの `fail` のまま、`reviewMigrationPlan` を `true` にして移行を開始します。

```bash
python3 policy.py review
```

## 型の違うファイルがサンプルになった1回目
`pendingReview` では止まらず、開始から約1分で `failed` になりました。

```json
"failureReason": {
  "code": "sourceNotSupported",
  "detail": "UNSUPPORTED_COLUMNS"
}
```

取得できたレポートは、テーブル互換性レポートだけでした。`schemaInference.sample` の行から、サンプルに使われたのは `type_mismatch.parquet` だと分かります。`customer_id` には、次の指摘が出ていました。

> Converting the sample file's type to the destination type can change or lose values, and incompatibleValuesPolicy is fail. Set incompatibleValuesPolicy to setNull, define a type in the request schema that keeps every value of the sample file's type, or rewrite the source objects.

`failureReason` の `sourceNotSupported` よりも具体的な原因が、このレポートに示されていました。一方、`extra_column` の `audit` 列についての指摘はありませんでした。サンプルの `type_mismatch` には、`audit` 列がありません。

## 正常なファイルがサンプルになった2回目
1回目は、7ファイルのうち `type_mismatch` を最後にアップロードしていました。そこで、サンプルに使われるファイルを変えて確認するために、ファイルの内容は変えずに正常な5ファイルを同じキーへ再アップロードし（最後は `part-004`）、別の移行先テーブル名でもう一度実行しました。

```bash
python3 policy.py touch-normal
python3 policy.py review --table orders_dirty_fail_2
```

今回は約1分で `pendingReview` になりました。サンプルは `part-004.parquet` に変わっています。

| 確認した項目 | 結果 |
| --- | --- |
| テーブル互換性レポート | すべての列が `lossless`。`customer_id` のサンプルの型は INT32 |
| テーブル互換性レポートの `schemaValidation.sample` | `Schema validation passed.` |
| オブジェクト互換性レポート | 7件すべて `planned` で、指摘なし |
| `invalidFindings`（移行を妨げる指摘の件数） | なし |
| 移行先テーブル | 作成済みで0件 |

`type_mismatch` と `extra_column` は移行元に残ったままですが、レポートには指摘がありませんでした。

2回とも、最後にアップロードしたファイルがサンプルに選ばれています。ただし、確認は2回だけで、サンプルの選び方が仕様として決まっているかは分かりません。2回目に選ばれた `part-004` は、キーの並び順では `type_mismatch` より前です。そのため、単純に並び順の最後を選んでいるわけではなさそうです。

## 移行を承認した結果
指摘のない状態で、移行を承認します。

```bash
python3 policy.py approve <migrationId>
```

`queued`、`migrating` と進み、承認から約1分で `failed` になりました。`failureReason` のコードは `objectMigrationReport` です。移行できたファイルは0件、失敗は7件で、移行先も0件でした。失敗の7件には、`error_code` が `skipped` の5件も含まれます。

object migration report の内容は次のとおりです。

| ファイル | `error_code` | 内容 |
| --- | --- | --- |
| `extra_column` | `schemaIncompatible` | `Fail:UnmatchedSourceFields`（`audit`） |
| `type_mismatch` | `schemaIncompatible` | `Incompatible:Int64ToInt32`（500件） |
| `part-000`〜`part-004` | `skipped` | 同じグループの別のファイルが失敗したため、移行されなかった |

正常なファイルのメッセージは次のとおりです。

> S3 Tables didn't migrate this object because another object in its group failed. Fix the failed object, and then run a sync. Cause: schemaIncompatible.

ドキュメントには、失敗した移行でもコミット済みのデータは移行先に残るとあります。今回はコミットされたデータがなく、正常なファイルの分も移行されませんでした。何を単位とした「グループ」なのかは、レポートからは分かりませんでした。今回の7ファイルは同じパーティションにあるため、複数のパーティションがある場合の挙動は未確認です。

なお、この移行の `hasValidPlan` は `true` でした。ドキュメントによると、原因を直してから Sync で再開できます。本記事では再開までは試していません。

<br>

# drop / setNull での移行
この検証のサンプルは `type_mismatch` です。実行したのは、1回目の事前レビューの直後（正常なファイルを再アップロードする前）です。同じ移行元を、ポリシーを変えて別のテーブルに移行します。

```python
"dataMigration": {
    "migrationPolicies": {
        "unmatchedSourceFieldsPolicy": "drop",
        "incompatibleValuesPolicy": "setNull",
    }
}
```

```bash
python3 policy.py relaxed
```

約1分45秒で `succeeded` になり、7ファイルすべてが移行されました。ファイルごとに割り当てた `order_id` の範囲で、移行先を集計した結果は次のとおりです。

| ファイル | 件数 | `customer_id` が null でない件数 |
| --- | --- | --- |
| 正常（5個） | 2500 | 2500 |
| `extra_column` | 500 | 500 |
| `type_mismatch` | 500 | **0** |

移行先テーブルに `audit` 列はありません。object migration report には、適用された変換がファイルごとに記録されていました。

| ファイル | `result_message` の `transformations` |
| --- | --- |
| `extra_column` | `{"Drop:UnmatchedSourceFields":["audit"]}` |
| `type_mismatch` | `{"Incompatible:Int64ToInt32":[{"fId":2,"n":500}]}` |
| 正常（5個） | なし |

## int の範囲内にある値の扱い
`type_mismatch` の値はすべて `int` の範囲内でしたが、500件すべてが null になりました。この結果から、非互換かどうかは個々の値ではなく、ファイル上の型で判断されていると考えられます。

テーブル互換性レポートには、サンプルと同じ形式でこの列を保存しているファイルには null を書き込む、という説明もありました。ただし、対象になるファイルと件数は、このレポートには示されていませんでした。

移行元と移行先を比べると、次のようになります。

| Athena での読み取り先 | 件数 | `customer_id` が null でない件数 |
| --- | --- | --- |
| 移行元の Hive テーブル | 3500 | 3500 |
| 移行先の Iceberg テーブル | 3500 | 3000 |

件数は一致していて、移行の状態は `succeeded`、`objectsFailedMigration` は0です。件数と状態だけを確認していると、値が失われたことに気づけません。

<br>

# 検証結果のまとめ

| ファイル | 事前レビュー：そのファイルがサンプル | 事前レビュー：サンプル以外 | fail / fail の結果 | drop / setNull の結果 |
| --- | --- | --- | --- | --- |
| 正常（5個） | 指摘なし | 指摘なし | `skipped` | すべて移行 |
| `extra_column` | 未検証 | 指摘なし | 失敗 | `audit` 列を除いて移行 |
| `type_mismatch` | 検知 | 指摘なし | 失敗 | `customer_id` を null にして移行 |

fail / fail の結果は、正常なファイルがサンプルになった事前レビューを承認したものです。drop / setNull の移行では、`type_mismatch` がサンプルでした。

この結果から、移行する場合は次の点に注意が必要だと考えます。

- 事前レビューを通過しても、移行できるとは限りません。今回は、指摘がない状態で承認した移行が失敗しました。全ファイルのスキーマは、別の方法で確認する必要があります（本記事では、その方法は検証していません）。
- 移行元のクエリが成功しても、移行できるとは限りません。Athena で読めたファイルが、移行では非互換と判定されました。
- `setNull` を使う場合は、object migration report と列ごとの値の確認が必要です。移行元と移行先で、件数に加えて、列ごとの null でない件数や集計値を比べます。

いずれも、500行のファイル7個を1つのパーティションに置いた構成で確認した結果です。移行元の読み取りは Athena だけを確認しました。範囲外の値、ほかの型の組み合わせ、複数パーティションは確認していません。

<br>

# おわりに
今回の事前レビューでは、型の違うファイルがサンプルになった回に、その不整合を検知できました。サンプル以外の不整合は検知できなかったため、指摘がなくても、移行元に不整合が残っている可能性があります。定義にない列を追加したファイルがサンプルになる場合は、確認していません。次の記事では、Sync でファイルの追加・削除・上書きがどう扱われるかを確認します。

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Data type mappings for table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-data-type-mappings.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
- [Setting up table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-setting-up.html)
- [Integrating Amazon S3 Tables with AWS analytics services](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-aws.html)
