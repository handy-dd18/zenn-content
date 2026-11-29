---
title: "S3 TablesのHive→Iceberg移行：Syncはファイルの追加・削除・上書きをどう扱うか"
emoji: "🔄"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "s3", "s3tables", "iceberg", "athena"]
published: false
---
<!--
公開前の確認
- スクリーンショットを入れる場合は /images/s3tables-hive-migration-sync/ に置く
- シリーズの他の記事のURLは公開後に差し込む
-->

# はじめに
Amazon S3 Tables の Hive テーブルのマネージド移行では、移行元への書き込みを止めずにデータをコピーし、その後の変更分は Sync で追従できます。

Hive テーブルを使うバッチには、ファイルを追加するだけでなく、削除して書き直したり、同じキーに上書きしたりするものもあります。
本記事では、Sync がファイルの追加・削除・上書きをそれぞれどう扱うかと、失敗した場合の復旧方法、Complete による切り替えを確認します。

追加の Sync と Complete 前後の書き込みは、[DevelopersIO の記事](https://dev.classmethod.jp/articles/20261105-amazon-s3-tables-migration-hive-to-iceberg/)でも確認されています。本記事では、削除と上書きの場合を中心に扱います。

本記事は、マネージド移行を検証するシリーズの2本目です（1本目：不整合ファイルの事前レビューと移行ポリシー）。

<br>

# 結論

| 移行元の操作 | Sync の結果 | コピーされた件数（object migration report） |
| --- | --- | --- |
| ファイルを1つ追加 | 成功 | 1件（追加分だけ） |
| ファイルを1つ削除 | 成功 | 59件（変更していないパーティションも含む） |
| 同じキーに同じ内容で上書き | 失敗（再実行しても失敗） | レポートの出力なし |
| 上書きしたファイルを削除し、別のキーに作り直す | 成功 | 59件 |

- 内容、サイズ、ETag が同じでも、上書きは Sync の失敗になりました
- 1ファイルの削除でも、変更していないパーティションまでコピーし直されました
- `GetTableMigration` の統計値は今回コピーした件数と一致せず、実際にコピーされた内容は object migration report で確認できました

<br>

# Sync の仕様
ドキュメントでは、Sync は次のように説明されています。

- 前回の Start / Sync 以降に変わったオブジェクトとパーティションだけをコピーする
- 移行元で削除されたオブジェクトのデータは、移行先からも削除する
- 前回の Start / Sync 以降に上書きされたオブジェクトは、内容が同じでも失敗する（バージョニングを有効にしたバケットでも同じ）

移行先は Complete まで読み取り専用です。Complete は取り消せず、実行後は Sync もできません。

料金は、初回の移行は無料です。Sync は、移行ごとに最初の500回（開始から3か月以内）が無料です。移行先のストレージとリクエストには、S3 Tables の料金がかかります。

<br>

# 検証環境
検証環境は1本目の記事と同じです。コードは GitHub で公開していて、手順は README に記載しています。

https://github.com/handy-dd18/s3tables-hive-iceberg-migration

移行元の `orders` テーブルには、`dt` でパーティションを分け、500行の Parquet ファイルを3日分、20個ずつ置きます（計60ファイル、30,000行）。

```bash
python3 sync.py setup
python3 sync.py start
```

Start は約1分45秒で成功し、60ファイルが移行されました。移行先のデータファイルは、10,000件のファイル3つにまとめられていました。

## 確認方法
各操作の後に、移行元と移行先の両方で次のクエリを実行します（`python3 sync.py compare`）。行の重複に気づけるように、`order_id` の種類数も集計しています。

```sql
SELECT dt, count(*) AS cnt, count(DISTINCT order_id) AS ids, sum(amount) AS total
FROM orders
GROUP BY dt
ORDER BY dt;
```

件数と種類数は完全に一致することを確認します。`amount` は `double` のため、合計の末尾の数桁は移行元と移行先で異なる場合があり、同じテーブルでも実行するたびに変わりました。足す順序の違いによるものと考え、末尾の差は不一致としていません。この方法では、合計がほとんど変わらないような小さな値の違いは見つけられません。

何がコピーされたかは、レポート用バケットに出力される object migration report で確認します。

<br>

# 検証1：ファイルの追加
新しいパーティション `dt=2026-11-04` に500行のファイルを1つ追加し、Glue にパーティションを登録してから Sync します。

```bash
python3 sync.py add
python3 sync.py sync
```

約3分で成功し、移行元と移行先の両方に500件が増えました。

object migration report は、追加した1ファイルの1行だけでした。移行先のデータファイルも、元の3つは名前、件数、サイズが変わらず、500件のファイルが1つ増えただけです。

一方、`GetTableMigration` の統計値は次のようになりました。

```json
"planningStats": { "objectsScanned": 61, "objectsPlanned": 61, "partitionCount": 4 },
"migrationStats": { "objectsMigrated": 61, "objectsFailedMigration": 0, "objectsPendingMigration": 0 }
```

`objectsMigrated` は61で、移行元の全ファイル数と同じです。ドキュメントはこの値を「コピーされて、クエリできるオブジェクトの数」と説明している一方、Sync の統計値は追加や再移行をしたオブジェクトを数えるとも書いています。今回の結果では、以降の Sync でも、この値は移行元の全ファイル数と一致しました。今回コピーされた内容を知るには、object migration report を確認する必要がありました。

<br>

# 検証2：ファイルの削除
`dt=2026-11-01` のファイルを1つ削除して Sync します。

```bash
python3 sync.py delete
python3 sync.py sync
```

約3分20秒で成功し、`dt=2026-11-01` は移行元と移行先の両方で9,500件になりました。ほかの日も一致しています。

しかし、object migration report には59行ありました。内訳は次のとおりです。

| パーティション | コピーされたファイル数 |
| --- | --- |
| `dt=2026-11-01` | 19（削除していない残りすべて） |
| `dt=2026-11-02` | 20 |
| `dt=2026-11-03` | 20 |
| `dt=2026-11-04` | 0 |

移行先のデータファイルを `$files` で比べると、次のように変わっていました。

| Sync の前 | Sync の後 |
| --- | --- |
| 10,000件のファイル | 9,500件の新しいファイル |
| 10,000件のファイル | 件数とサイズは同じで、名前が変わった |
| 10,000件のファイル | 件数とサイズは同じで、名前が変わった |
| 500件のファイル（追加した分） | 変化なし |

`$files` の一覧に削除ファイルはなく、データファイルの書き直しで削除が反映されていました。

ドキュメントには、変わったオブジェクトとパーティションだけをコピーすると書かれています。今回は、削除していない `dt=2026-11-02` と `dt=2026-11-03` のファイルもコピーし直されました。

結果から考えると、同じ処理でまとめて移行されたオブジェクトが1つの単位になっていて、その中の1つが変わると、単位全体がやり直されているのかもしれません。Start で移行した60ファイルは書き直され、後の Sync で追加した1ファイルは変化がありませんでした。書き直された移行先のファイル名にも、Start で作られたファイルと共通する番号が残っていました。ただし、これは推測です。こうした単位の説明はドキュメントで確認しておらず、ファイル数が多いテーブルでの挙動も確認していません。

<br>

# 検証3：ファイルの上書き
## 同じ内容で上書きする
`dt=2026-11-02` のファイルを1つ、同じ内容のまま同じキーにアップロードし直してから Sync します。

```bash
python3 sync.py overwrite
python3 sync.py sync
```

約3分で `failed` になりました。`failureReason` のコードは `objectCompatibilityReport` です。オブジェクト互換性レポートでは、上書きした1ファイルが `invalid`（`data` / `objectModified`）になっていました。`result_message` には、前回の移行時と現在の情報が記録されています。

```json
{
  "previousMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "currentMigration": { "size": 14405, "eTag": "385295cc460f754a5b37d7ce07a93bdf", "storageClass": "STANDARD", "encryptionStatus": "SSE-S3" },
  "message": "This object was overwritten after a previous migration copied it: it was created after that migration, even if its size and ETag are unchanged. To migrate the current version, start a new migration, or delete the object, create a new object with its current contents, and sync the table."
}
```

サイズと ETag が同じでも、前回の移行より後に作られたオブジェクトは、上書きと判断されます。バッチの再実行で同じファイルを書き直すだけでも、これに該当すると考えられます。

失敗は `planning` の段階で起きたため、object migration report は出力されず、移行先のデータファイルも変わりませんでした。今回は同じ内容で上書きしたので、比較は一致します。内容を変えて上書きした場合は試していません。

何も直さずにもう一度 Sync しても、同じ指摘で失敗しました。

## 失敗した後の状態
`ListTableMigrations` で確認すると、失敗した Sync の `hasValidPlan` は `false` でした。それより前の `orders` テーブルの移行は `true` のままです。ドキュメントでは、過去の移行に `hasValidPlan` が `true` のものがあれば、原因を直して Sync で再開できると説明されています。

## 別のキーに作り直して復旧する
レポートのメッセージは、新しく移行を始めるか、オブジェクトを削除して同じ内容の新しいオブジェクトを作ってから Sync するように案内しています。今回は後者を、キーを変える方法で試しました。`part-000.parquet` を `part-000-v2.parquet` にコピーしてから、元のオブジェクトを削除します。

```bash
python3 sync.py rename
python3 sync.py sync
```

約4分で成功し、行の重複や欠落はありませんでした。なお、同じキーのまま削除して作り直す方法は試していません。

このときも、object migration report は59行でした。削除の場合と同じように、変更していない `dt=2026-11-01` と `dt=2026-11-03` のファイルもコピーし直されています。作り直した `part-000-v2` の500行は、移行先では別のデータファイルになりました。

<br>

# 検証4：Complete で切り替える
移行元と移行先が一致していることを確認してから、Complete を実行します。その前後で、移行先に `INSERT` します。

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

| 操作 | 結果 |
| --- | --- |
| Complete 前の `INSERT` | `PERMISSION_DENIED`（S3 の 403）で失敗 |
| Complete 後の `INSERT` | 同じユーザー、同じ SQL で成功。移行先の `dt=2026-11-04` が501件になった |
| Complete 後の Sync | `BadRequestException` で失敗 |

Complete 前のエラーは権限不足のように見えます。しかし、同じユーザーで Complete 後は成功したため、移行中の読み取り専用の状態によるものと考えられます。

Complete 後の Sync のエラーメッセージは、次のとおりです。

> You can't sync this table, because it wasn't created by a migration or its migration is already complete.

<br>

# 検証結果から考える切り替え手順
今回の結果をもとにすると、切り替えは次の流れが考えられます。

1. 移行元のバッチに、同じキーへの上書きがないかを確認する。上書きがある場合は、移行の間だけでもキーを変えるなどの対応を検討する
2. Start を実行し、完了後は定期的に Sync する。失敗は早めに見つけて対応する
3. 移行元への書き込みを止める
4. 最後の Sync を実行し、object migration report と、移行元と移行先の集計を確認する
5. Complete し、読み書きするジョブの向き先を移行先に変える

3 から 5 の間は、書き込みを止めることになります。今回の小さいデータでも Sync には約3〜4分かかり、時間の多くは `planning` でした。削除や作り直しがあると、変更した量より多くのデータがコピーされることもあるため、停止時間の見積もりでは、実際のデータと変更の種類に近い条件で Sync の時間を測るのがよいと考えます。

本記事の結果は、500行のファイル60個を3パーティションに置いた構成で確認したものです。上書きの失敗は2回確認しましたが、そのほかの操作は1回ずつの確認です。大きいデータ、内容を変えた上書き、同じキーでの削除と再作成は確認していません。Sync の料金への影響も確認していません。

<br>

# おわりに
Sync を使うと、追加されたファイルは追加分だけで追従できました。一方で、上書きは失敗になり、削除では想定より広い範囲がコピーし直されました。移行元の書き込み方を確認してから、移行の計画を立てる必要があります。次の記事では、移行の前後でクエリの性能がどう変わるかを確認します。

<br>

# 参考リンク
- [How to migrate a table to S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-how-it-works.html)
- [Running a table migration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-running.html)
- [Migration reports and statistics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-migrate-reports.html)
