## はじめに

前回はDBのインデックスについて記事を書きました。データ構造、インデックスの利用ポイントに着目して書いてみましたが、やはり実践の意味では多少物足りないと思い、どこかのタイミングで実践の話を書こうとずっと思いました。

実は今プロダクション環境のDBは、Cloud SQLでPostgres14約2年ほど走っていますが、結構以前からCPU使用率はたまに高くなったりするケースがあります。

![](https://storage.googleapis.com/zenn-user-upload/7f273b896ccf-20250506.png)

直近ではとある機能導入の準備段階で、この問題がより顕著になり、DBのクエリー実行が1時間以上とかとんでもない時間がかかることになったのです。この記事では、この問題との戦いの記録になります。

## 問題背景について

この件の発端は、完全にCPU使用率の話**だけではなかった**のです。まずは背景からある程度説明します。

今回の問題が起こっているサービスというは様々なデータソースやスキーマを持つデータを集約して、一定固まった形のデータに変換する「データパイプライン」機能を持つものとなります。全体の処理の流れはいくつかステップがありますが、問題が起こったステップに関してはシンプルに言えば、一定のスキーマを持っているテーブル群Aに対して、ユーザー指定のフィルター情報に基づいて、必要なデータを抽出し、継続の処理に必要なスキーマに変換させることとなります。ただテーブル群Aは内部でスキーマ上の制約関係で、そのままフィルターをかけることができず、同じデータをAからテーブル群Bにコピーしてからかける必要があります。テーブル群Bにコピーされたデータは、処理の前後に削除されます。便宜上以下ではこのステップの操作を「データ変換機能」と呼びます。

このデータ変換機能は従来、データ群Aに10つ程度のテーブルが存在し、それぞれ1000件以内のデータ量となっていました。今回はお客様のニーズにより数倍大きい件数にも対応しよう、との話になりました。しかし、実際に動作確認していたところ、なぜかデータ変換機能の処理が30min以上もかかっていて、タイムアウトになったことが報告されました。

調査が進むとようやく、起因が長時間実行のクエリーがある、というのが分かり、その時間はなんと1.26時間もかかっていました。この間のCPU使用率が高騰し、100までも達していました。

![](https://storage.googleapis.com/zenn-user-upload/41108bfed0f8-20250506.png)

これを見ると直感的に、どんな実行プランしているか？が気になるかと思います。残念ながら、Cloud SQLのQuery Insights機能使っていますが、この長時間実行のクエリープランのサンプルがずっと取れていません。これは、サンプリングレートの値が低いのと、長時間実行の場合に失敗して取れないのがあるからだと思います。

また、メトリックスにCPU使用率以外で他に連動する異常はあるか、をsystem insightsから確認しましたが、クエリーのレーテンシーとトランザクション年齢以外（実行時間が長いとの事象そのまま反映しているだけ）、ディスクサイズ、コネクション数、トランザクションID、メモリー使用量、ディスクIO、ロック待ち時間、デッドロック、tempファイルなどいずれも問題が見当たりませんでした。

さらに調査のハードルを上げたのは、今回の事象は本番環境のDBしか現れないことです。本番DBをバックアップして、新しい同じスペックのインスタンスにリストアして、同じ条件で実行しても再現できませんでした。バックアップで作られたDBでは、全く問題なく、1s以内にクエリー実行が終わっていました。この再現性の難題がある中で、実際仮説を立てながら進めるしかなく、想定より難航していました。

このような背景がある中で、いくつか仮説とその検証結果、最終的な解決方法について紹介したいと思います。

## 仮説1: バキュームが犯人か

一旦この事象自体について、gcloudのサポートに反映したら一つ良いヒントをもらいました。それは、この時間帯にDBのバキューム操作が大量に入っているとのことが分かりました。DBのログにも下記のような大量にautovacuumのものが見えていて、確かにありそうだと。

```
 "2025-04-01 03:18:55.860 UTC [1302682]: [9-1] db=,user= LOG:  automatic vacuum of table "<db_name>.<schema_name>.<table_name>": index scans: 0
pages: 0 removed, 273 remain, 0 skipped due to pins, 0 skipped frozen
tuples: 0 removed, 1886 remain, 1426 are dead but not yet removable, oldest xmin: 11982139
index scan not needed: 0 pages from table (0.00% of total) had 0 dead item identifiers removed
I/O timings: read: 0.000 ms, write: 0.000 ms
avg read rate: 0.000 MB/s, avg write rate: 1.344 MB/s
buffer usage: 493 hits, 0 misses, 1 dirtied
WAL usage: 1 records, 1 full page images, 7937 bytes
system usage: CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s"
```


実際に調べると、いくつか関連記事もgcloud側で見つかりました（[1](https://cloud.google.com/sql/docs/postgres/optimize-cpu-usage?hl=ja#monitor_vacuum_activity), [2](https://cloud.google.com/blog/products/databases/deep-dive-into-postgresql-vacuum-garbage-collector?hl=en), [3](https://cloud.google.com/solutions/optimizing-monitoring-troubleshooting-vacuum-operations-postgresql?hl=ja)）。そのため、**頻繁すぎるバキューム操作により、CPUの使用率が高くなっている**のではないか、との仮説が立てられ、バキューム関連の調査を始めました。

### MVCCの仕組み

まず背景知識として触れておきたいところです。 PostgreSQLには厳密にいえば、行(row)という概念はあくまでも建前で、内部的にはタプル(tuple)でデータを保持しています。これは、PostgreSQLのMVCCの（Multi-Version Concurrency Control）仕組みと関係していて、PostgreSQLは、データの更新や削除の際に古いバージョンのデータを残し、トランザクションの整合性を保つためです。

少し詳しく説明すると、一つの行には、複数のバージョン（タプル）が存在することがあり得ます。タプルが挿入された際に、`xmin`とのシステム列に挿入時のトランザクションIDが記録されます。これはタプルの「誕生日」ともいえます。削除または更新された時に、`xmax`との列に削除・更新のトランザクションIDが記録されます（この値は挿入時には0です）。

これらの数値がなぜ必要かと言うと、トランザクション開始時に見えるデータを決めてくれているのです。新しいトランザクションXが始まる時に、`xmin`と`xmax`が両方有効=トランザクションXより古いのであれば、トランザクションXがこのバージョンの行が見えます。以下の例を考えてみてください。


```
Time / XID Progression
 |
 |--- TX 100 Starts -------------------------+
 |    |                                       |
 |    '-> INSERT => Creates V1                | Tuple State:
 |                  (V1: xmin=100, xmax=0)    |   V1 (100, 0) Live from TX 100's perspective
 |                                            |
 |--- TX 100 Commits --------( C100 )---------+
 |                                            |   V1 (100, 0) Potentially visible after C100
 |                                            |
 |--- TX 150 Starts --------- Takes Snapshot S150 ---+
 |    (Sees effects of commits up to C100)    |
 |                                            |
 |--- TX 200 Starts -------------------------+
 |    |                                       |
 |    '-> UPDATE => Modifies V1, Creates V2   | Tuple State:
 |                  (V1: xmin=100, xmax=200)  |   V1 (100, 200) Logically deleted by TX 200
 |                  (V2: xmin=200, xmax=0)    |   V2 (200, 0) Live from TX 200's perspective
 |                                            |   (V1 still visible to S150 for now)
 |                                            |
 |--- TX 200 Commits --------( C200 )---------+
 |                                            |   V1 (100, 200) "Dead" to snapshots after C200
 |                                            |   V2 (200, 0) "Live" & potentially visible after C200
 |                                            |
 |--- TX 250 Starts --------- Takes Snapshot S250 ---+
 |    (Sees effects of commits up to C200)    |
 |                                            |
 V

 ==========================================================================
 VISIBILITY CHECKS:
 ==========================================================================

 For Transaction TX 150 (Snapshot S150 taken AFTER C100, BEFORE C200):
 --------------------------------------------------------------------------
 -> Checking V1 (xmin=100, xmax=200):
    - Is xmin 100 committed before S150?  YES (C100 is before S150)
    - Is xmax 200 committed after S150?   YES (C200 is after S150)
    ===> TX 150 SEES V1 (The original version)

 -> Checking V2 (xmin=200, xmax=0):
    - Is xmin 200 committed before S150?  NO (C200 is after S150)
    ===> TX 150 DOES NOT SEE V2

 RESULT FOR TX 150: Sees the row as it existed after TX 100 committed.


 For Transaction TX 250 (Snapshot S250 taken AFTER C200):
 --------------------------------------------------------------------------
 -> Checking V1 (xmin=100, xmax=200):
    - Is xmin 100 committed before S250?  YES (C100 is before S250)
    - Is xmax 200 committed after S250?   NO (C200 is before S250)
    ===> TX 250 DOES NOT SEE V1

 -> Checking V2 (xmin=200, xmax=0):
    - Is xmin 200 committed before S250?  YES (C200 is before S250)
    - Is xmax 0 zero?                     YES
    ===> TX 250 SEES V2 (The updated version)

 RESULT FOR TX 250: Sees the row as it existed after TX 200 committed.
 ==========================================================================
```

トランザクション開始時に、一つのDBスナップショットが決まっている、これを言い換えると、開始時より前に存在しているデータは、終了までこのトランザクションにとって**必要なデータ**、という捉え方ができます。ここが非常に大事なところで、また下の話で触れます。

### バキューム

上記のように、ポスグレのDBに保存されているのは、生きているタプル（live tuple）だけではなく、`xmax`がついている、いわばdead tupleも保存されます。行のマルチバージョンを保持することによって、トランザクションの平行実行が可能になるとの大きなメリットがあります。

しかし、古いデータ（dead tuple）が蓄積すると、データベースのサイズが肥大化し、クエリの性能が低下する可能性があります。なぜ肥大化になるかというと、下記の例を考えてみてください。


```
Time / XID Progression
 |
 | --- Initial State of Tuple V1 ---
 |     V1: (xmin=TX_Initial_Committed, xmax=0)  <-- V1 is live and visible
 |
 |
 | --- Long Transaction A (XID_A) STARTS --------------------------------+
 |     |
 |     '-> A UPDATES/DELETES V1
 |         Now V1's state is:
 |         V1: (xmin=TX_Initial_Committed, xmax=XID_A)
 |
 |         IMPORTANT: XID_A is still RUNNING (NOT COMMITTED yet)
 |
 |
 | --- Short Transaction B (XID_B) STARTS & TRIES TO READ V1 -----------+
 |     |
 |     '-> B encounters V1: (xmin=TX_Initial_Committed, xmax=XID_A)
 |         B checks status of XID_A (from V1.xmax):
 |         Finds XID_A is "IN PROGRESS" (not committed).
 |
 |         Decision for B: Since XID_A isn't committed, B ignores
 |                         this xmax for visibility.
 |         Result for B: B SEES V1 (as if xmax was still 0).
 |
 |
 | --- VACUUM Process Runs (While TX A is STILL RUNNING) --------------- +
 |     |
 |     '-> VACUUM encounters V1: (xmin=TX_Initial_Committed, xmax=XID_A)
 |         VACUUM checks status of XID_A (from V1.xmax):
 |         Finds XID_A is "IN PROGRESS" (not committed).
 |
 |         Decision for VACUUM: Since XID_A isn't committed, the "death"
 |                              of V1 isn't permanent yet. If TX A aborts,
 |                              V1 would effectively become live again from
 |                              this modification's perspective.
 |         Result for VACUUM: V1 CANNOT BE RECLAIMED YET.
 |
 |
 | --- Transaction A (XID_A) IS STILL RUNNING... -----------------------+
 |     (V1 remains un-vacuumable because its xmax points to live XID_A)
 |
 |
 | . . . LATER . . .
 |
 | --- Transaction A (XID_A) finally COMMITS! -------------------------+
 |     | Status of XID_A is now "COMMITTED".
 |     | V1: (xmin=TX_Initial_Committed, xmax=XID_A_Committed) is now
 |     |     definitively a "dead tuple" due to XID_A.
 |     |
 |     | --- Next VACUUM Run (After TX A committed) ---
 |         |
 |         '-> VACUUM encounters V1: (xmin=TX_Initial_Committed, xmax=XID_A_Committed)
 |             VACUUM checks status of XID_A (from V1.xmax):
 |             Finds XID_A is "COMMITTED".
 |
 |             Decision for VACUUM: V1 is truly dead.
 |             Result for VACUUM: V1 CAN BE RECLAIMED
 |                                (if no other older snapshots still need it).
 |
 V
```

トランザクションBで仮にV1のデータを削除したとしても、トランザクションAが終わらない限り、トランザクションBがあとで実行されているとはいえ、V1のデータを見えます。もちろん、Aがコミットされないと、V1のデータをもバキュームによって削除できないのです。そのため、長時間実行のトランザクションがあると、トランザクションB, C, D ...で作られたデッドタプルも削除できず、この問題が拡大されます。テーブルの肥大化が進むと、1) 自動バキュームによるディスクスペースの回収できる範囲が狭まる、2) インデックスやテーブル探索の効率が*相対的*に悪くなる、3) バキュームの所要時間が増えていき、CPU使用率が上がってしまう、などの問題が挙げられます。
これはいわば、テーブルブロート（[table bloat](https://pganalyze.com/docs/vacuum-advisor/what-is-bloat)）になります。

このテーブルブローと・肥大化を防ぐためにバキュームが存在しています。 バキュームは自動バキュームと手動バキュームに分けられます。手動はもちろん、`VACCUUM <table>`コマンドで実行されます。ここは基本自動バキュームを前提に話します。

バキュームのプロセスは、launcherとworkerに分けられています。launcherはデーモン（daemon）プロセスとしてDBサーバー起動時に起動され、どのテーブルにバキュームが必要かを定期的にチェックしています。仮に*一定の条件*がマッチすれば、ワーカープロセスを立ち上げて、実際のバキュームとアナライズを実行させます。それぞれの役割についてシンプルに言えば以下となります。

- launcher
  - バキューム対象のテーブルをチェック
  - ワーカーのアサインと並行数の管理
- worker
  - `VACUUM`コマンドで不要なタプルの物理削除と古いトランザクションIDの凍結（次節）
  - `ANALYZE`コマンドで統計データの更新

### トランザクションID周回問題

デッドタプル掃除の他に、バキュームにはもう一つ大事な役割があります。上記のトランザクションの例を上げましたが、そもそもポスグレは**どういうふうに古いトランザクションを判定しているのか**は気になるでしょう。ポスグレにはトランザクションごとにint32の整数ID(XID)が振られます。この番号さえあれば、どのトランザクションが古いかはわかるようになります。

ただ、2^32で約40億ありますが、やはりキリがあるので、切れるケースはあるのです（[SENTRYの事例](https://blog.sentry.io/transaction-id-wraparound-in-postgres/)）。使い切った時にどうなるかというと、一周して3に戻ります[^XID値]。これはトランザクションID周回（transaction ID wraparound）と言われます。ただこの場合だと、4,294,967,295のXIDと3を比較してもどれが新しいかわからなくなり、本来3で見えるべきデータが見えなくなったり、4,294,967,295で見えるべきではないデータが現れたりすることが起こります。

もちろん、そうなるとMVCCが崩壊するので、バキュームを通して、一定条件に満たしたタプルのXIDを全てのトランザクションに見えるようにかなり小さい数字（2）に下げます。これはトランザクションID凍結（freezing）と言います。この「一定条件」というのは、トランザクションの年齢（age）に関わっていて、年齢とはTRX_XとNextXIDの差になります（当然実行が長ければこの差が増えていく）。バキューム関連の設定では、`vacuum_freeze_min_age`, `vacuum_freeze_table_age`, `autovacuum_freeze_max_age`などがあります。例えば、自動バキュームの場合は、実行中のTRX_Aの年齢が`autovacuum_freeze_max_age`よりも大きいのであれば、これが自動バキュームの対象になります[^xid-freezing]。

自動バキュームでXIDの凍結を行うと、タプルごとの更新になるため非常にIOコストがかかる操作になります。今回のサービスのDBにはまだそこまでの頻繁操作がないので、正直トランザクションID周回の問題はあまり気にする必要がありませんが、MVCCの仕組みにはかなり重要な一部ではあるため、理解しておくのが良いでしょう。


### 設定チューニング


自動バキュームはデフォルトで有効になっています。自動バキュームの判定条件というのは、下記の設定値によって決められています([ 参考 ](https://www.postgresql.jp/document/14/html/runtime-config-autovacuum.html))。

- `autovacuum_vacuum_threshold`: テーブルがバキューム処理の対象となるまでに、テーブルが持つデッドタプルの最小数、デフォルトは50タプルです。
- `autovacuum_vacuum_scale_factor`: テーブルサイズに対する割合で、バキューム処理の対象となるライブタプルの数を計算、デフォルトは0.2=20%です。
- `autovacuum_vacuum_insert_threshold`: PostgreSQL14以降で挿入操作に対して設定可能になり、挿入にもバキュームが走るようになります。デフォルトは1000タプルです。
- `autovacuum_vacuum_insert_scale_factor`: テーブルサイズに対する割合で、バキューム処理の対象となるライブタプルの数を計算、デフォルトは0.2=20%です。

それで、具体的な計算式というのは、`dead_tuple_count > autovacuum_vacuum_threshold + (autovacuum_vacuum_scale_factor * live_tuple_count)`となります。ここのlive_tuple_countは精確な行数ではなく、`pg_class.reltuples`（[reltuples](https://www.postgresql.org/docs/14/catalog-pg-class.html) ）となっています。`dead_tuple_count`は、統計データから`pg_stat_all_tables.n_dead_tup`で分かります。つまり、ここのロジックは**デッドタプルの数が固定の閾値＋ライブタプルのx割より大きくなっているか**を聞いています。デフォルトの設定で見ると、テーブルサイズに対して2割程度のデッドタプルが存在すると、自動バキュームが走る、との大雑把な捉え方ができます。

挿入の場合は、更新・削除が少ないテーブルにもバキュームを有効にするためにv14以降に追加されているものです。通常の自動バキュームはあくまでもdead tupleを基準にしているので、挿入だけしているテーブルならこの数値はほぼ変わらず、永遠にトリガーされない問題があります。この時のバキュームは、デッドタプルの掃除よりも、トランザクションID周回問題に触れた、挿入された行に対してトランザクションID凍結をかけるために存在しています。

それで、今回のデータ変換処理の流れから考えると、上記の設定にはいくつかトリガーさせるタイミングが存在します。

- データ挿入時：これはテーブル群Aからテーブル群Bへデータコピーする際に、テーブル群Bのテーブルには千件以上の挿入が入るからです。
- データ削除時：テーブル群Bのデータは、フィルタリングされた最後には全部削除されるため、デッドタプル数が閾値を超えるからです。

そのため、テーブル群Bにとっては、データ変換機能が実行されるたびに、挿入と削除に当たって同じバキューム操作が行われます。これがわかった途端に思った対策として挿入時のバキュームは走らせないようにすると改善されるのでは、と思いました。

もう一つ注目したい設定項目として、

- `autovacuum_vacuum_cost_delay`: バキューム処理の実行を遅延させる時間（ミリ秒単位）、デフォルトは2ミリ秒です。
- `autovacuum_vacuum_cost_limit`: バキューム処理が消費できるコストの制限値、デフォルトは-1ですが、`vacuum_cost_limit=200`の値が採用されます。

バキュームプロセスはCPUへの負荷がかかるので、一定のコストを超えると遅延させて実行する仕組みとなっています。実行頻度を下げる意味では、こちらの遅延を増やして、delayのコスト閾値を下げると、実行自体をより小まめに遅らせることでした。この辺りは主に[こちらの記事](https://www.timescale.com/learn/how-to-reduce-bloat-in-large-postgresql-tables)を参考にしています。

### 検証

いくつかの条件でそれぞれ実行してみましたが、冗長になりそうでここは結果だけまとめます。

- まず本番環境で見られた1時間以上のクエリーはいずれの条件でも再現できなかった
  - 本番環境と模倣して同じデータ量の実行を並行3-6件に起動させても起こらない
  - この再現性の問題は今回終始存在する
- 検証の条件として
  - 本番環境と同じインスタンススペックと設定値（自動バキューム関連は未調整の状態）
    - 実行時間が9s程度（これでも遅いが、問題になるほどではない）
    - CPU使用率が14%->24%に上がる（1コアの状態）
    - 自動バキュームは9回程度（基本テーブル群のテーブル数に一致する）
  - 本番環境よりCPUのコア数を1->2へ調整し、設定値は未調整の状態
    - クエリー実行はさほど変わらない（8-9s程度）
    - 自動バキューム回数も変わらない
    - CPU使用率が5->10%程度になる（当たり前かもしれないが1コアと比べて改善されている）
  - CPUコア数を2に調整し、挿入時の自動バキュームを無効にする
    - CPUの使用率に変動する波がなくなった
    - クエリー実行は200ms程度になった（上記の8-9s台と比べて大きく改善）
    - ただ自動バキュームのログ回数は変化ないように見える（ここは一定想定外ではある）
  - CPUコア数を2に調整し、a) cost_limit=2,delay=50ms, b) cost_limit=2000,delay=50msの組み合わせでそれぞれ検証
    - aの条件では、バキュームのログは実行終了後に約1.5min程度徐々に続いている
      - 従来はデータ変換処理の実行中にログでているが、この調整によって処理終了後にログが出ているようになった
      - delay=100msに調整すると、このログは実行終了後に4min程にわたって出ていた
      - CPU使用率はほぼ変動しない（1%微増）
      - クエリー実行時間は200ms台
    - bの条件では、遅延の効果が見えなくなった
      - 実行中にバキュームのログが集中になっている
      - CPU使用率は6%->13%に上がった
      - クエリー実行時間は4s以上
  - CPUコア数を2に調整し、cost_limit=100,delay=50ms、挿入時の自動バキュームを無効 -> 採用案⭐
    - ログはデータ変換処理終了後に4秒程度の間に出ている
    - CPU使用率は2.6%程度微増
    - クエリー実行時間は200ms台


上記のようにさまざまな条件で実行を繰り返したところで、最終的に行った調整は以下となります[^autovacuum-setting]。

```sql
ALTER TABLE table_name SET (
  autovacuum_vacuum_cost_delay = 50, -- 自動バキュームの遅延を増やす
  autovacuum_vacuum_cost_limit = 100,  -- 遅延する条件を緩める
  autovacuum_vacuum_insert_threshold = -1 -- 挿入の際は自動バキュームしない
);

-- 戻すために
ALTER TABLE table_name RESET (
  autovacuum_vacuum_cost_delay,
  autovacuum_vacuum_cost_limit,
  autovacuum_vacuum_insert_threshold
);
```

### 結果

上記の変更を本番環境で適応して、早速最実行したら、解決になりませんでした。CPU使用率自体は確かに100まで行かなくなりましたが、それはCPUのコア数を増やした関係だとみており、実行時間の短縮と使用率の跳ね上げ自体は解消されていません。



## 次の手は？

これで次の手をどうするかを考えないといけないですが、いくつか考えとして

- 肝心な実行プランはいまだに取れていないため、なんとか取りたい
- クエリーが長時間に実行時のアクティビティ関しをすることができる
- DBレベルのログをより豊富にするとヒントが得られる


### ログを取る

ここは基本[公式のログドキュメント](https://www.postgresql.jp/document/14/html/runtime-config-logging.html)を参考にしています。

主な問題は、いつログを取得するか、とのところですが、関係しそうな設定をこちらにまとめました。

- `log_temp_files`: これは、一定KBサイズを超えるtempファイルが作られる時にログを出すものですが、0に設定すると、サイズの縛りがなくなり、作られる度に出るようになります。前の記事でmerge-sort-joinやhash-joinといったジョインアルゴリズムを説明しましたが、それらの方法はデータを一時的なデータ構造に整理するため、work_memが足りなくなる時にファイルに書き込むことがあります。今まで観測した結果（Cloud SQLのSystem Insights）ではtempファイルの作成がなかったが、今後の異常検知の為もあり、追加しました。
- `log_lock_waits`: これは、`deadlock_timeout`より長い待機時間があると（デフォルトは1s）ログを出すものです。他のクエリーを待っているかどうかを検証したいためです。
- `log_autovacuum_min_duration`: こちらはバキュームの実行時間が長くなる場合にログするものです。前節で説明した通り、テーブルにdead_tupleが増えすぎてかつ削除できないパターン（長時間のトランザクションがあるとか）になると、バキュームが対象タプルを集めるための時間が増えていきます。その実行自体が長くなると異常（bloat table）の可能性があるので設定しました。
- `log_min_duration_statement`: これは名前通りクエリーの実行時間をみています。設定値を超える場合そのクエリーのログを出すようにするとなります。これと関連する設定項目`log_statement`というものがありますが、`none`, `ddl`, `mod`,`all`というように内容のカテゴリーで判断しています。`all`に試してみましたが無関係なログが出過ぎてやはり今回の調査に不要と判断しました。
- `pg_stat_statements.track`: この設定は、統計データとしてトラックしたいクエリーのスコープを決めています。`pg_stat_statements`との[モジュール](https://www.postgresql.jp/document/14/html/pgstatstatements.html)の有効化が必要です（例えば、`CREATE EXTENSION IF NOT EXISTS pg_stat_statements`）。シンプルに言えばSQL分のプラン生成、実行などの非常に詳しい統計情報を記録してくれます。なのでどこで時間を使っているかのヒントがもらえるのです。結果的に今回の調査にはあまりみていなかったのですが、今後のために有効化しておくのも意味があると思います。

```js
  databaseFlags: [
    // sort, hashなどtempファイル作成が行われた場合ログに出す
    { name: 'log_temp_files', value: '0' },
    // ロックの待ち時間が1s以上の場合はログに出す
    { name: 'log_lock_waits', value: 'on' },
    // autovacuumの実行時間が1s以上の場合はログに出す
    { name: 'log_autovacuum_min_duration', value: '1000' },
    // クエリーの実行時間が1s以上の場合はログに出す
    { name: 'log_min_duration_statement', value: '1000' },
    // 全てのクエリー統計データをpg_stat_statementsに蓄える
    { name: 'pg_stat_statements.track', value: 'all' },
  ],
```


### auto_explain拡張

ログの設定はこれで一旦終わりますが、肝心な実行プランをどう取れるか、少し悩みました。

ここで主に2つの懸念点があります

- `EXPLAIN`だけではプランは取れるが、`ANALYZE`と併用しないと実際の実行時間などの情報が見れません。つまり予実の比較という意味で`EXPLAIN`だけでは足りないのです。しかし、`ANALYZE`すると、元々非常に時間がかかるクエリーを実際に実行することになるので、これが終わらない可能性が一定あります。
- もう一つは、一定の再利用可能な条件またはスコープを制限しないと、今後調査する度に`EXPLAIN ANALYZE ...`を書いてリリースしなければならない。

この2つの懸念点を解消してくれたのは、`auto_explain`との拡張でした。これも[公式のモジュール](https://www.postgresql.jp/document/14/html/auto-explain.html)となります。目的も今回の調整とピッタリで、「自動的に遅い文の実行計画をログ記録する手段」となっています。最適化されていないクエリーを追跡するのに特に有用です。

ただこの拡張を有効にする時に一つ注意点があります。Cloud SQLとかでフラグを追加すれば（[参考](https://www.kylehailey.com/post/auto_explain-on-google-cloud-sql-gcp)）簡単にできる、と思いがちですが、この拡張の有効化ははDBの再起動が必要になります（[公式ドキュメント](https://cloud.google.com/sql/docs/postgres/flags)）。つまりダウンタイムが発生するのです[^db-downtime]。

そのため、グローバルに有効化するにはメンテナンスタイムを取る必要があるので、今回はその迂回策として、セッションのみに有効することにしました。

項目設定の説明は割愛しますが、最終的に調整したものは以下となります。

```sql
LOAD 'auto_explain';
-- 10分以上をログに出す
SET auto_explain.log_min_duration = 60000;
-- ANALYZEオプション有効にして実行時間と統計情報を表示
SET auto_explain.log_analyze = true;
-- BUFFERSオプション有効にして、ブロックヒット数などを表示
SET auto_explain.log_buffers = true;
-- スタートアップ時間や各ノードの所要時間を表示
SET auto_explain.log_timing = true;
-- VERBOSEオプション有効にして、詳細の計画ツリーなどを表示
SET auto_explain.log_verbose = true;
SET auto_explain.log_format = 'json';
SET auto_explain.log_nested_statements = true;
```

### 実行中のステータス監視

本番以外の環境では全く再現しないので、ここの考えとしては、本番で再現したら、長時間実行中にアクティビティのデータを取得することです。

より具体的に言えば、一つスクリプトを作り、監視用のSQLを定期実行することで下記の情報を記録することです。
- pg_stat_activityメタデータの確認
    - 確認するポイントとして、wait_event_typeとwait_eventで時間がかかっている原因を調査する
    - 下記のクエリーの実行自体をスクリプトに組んで、bastion hostからcron_jobの形で実行するようにする
    - 実行した結果のログはbastion hostに保存される
- pg_stat_user_tablesからtuple数の変更確認（[参考](https://lets.postgresql.jp/documents/technical/statistics/3)）
  - メトリックス上予想以上の変動があったため、変換が実行される前と、実行された最後に行う
    - メトリックスinsightsには一応見れるので不要でもあり

```sql
SELECT
    now() as capture_time, -- Add capture time directly in query output
    pid,
    usename,
    application_name,
    client_addr,
    backend_start,
    state,
    wait_event_type,
    wait_event,
    query_start,
    state_change,
    substring(query for 200) as query_snippet, -- Limit query length in log
    backend_type
FROM pg_stat_activity
WHERE state <> 'idle'        -- Exclude idle connections
  AND pid <> pg_backend_pid() -- Exclude this script's own connection
ORDER BY query_start;

-- 簡易版 wait_eventのみ確認する
SELECT pid, wait_event_type, wait_event FROM pg_stat_activity WHERE wait_event is NOT NULL;
```

クエリーが止まっている時に実行し、`state`, `wait_event_type`, and `wait_event`を見る.
wait_eventが`Lock`の場合は、wait_event_typeの値が重要（[参考](https://www.postgresql.jp/docs/14/monitoring-stats.html#WAIT-EVENT-TABLE)）:

```sql
SELECT
    now() as capture_time, -- Add capture time directly in query output
    locktype,
    relation::regclass,     -- Show table name if applicable
    page,                   -- Page number (if page lock)
    tuple,                  -- Tuple number (if tuple lock)
    virtualtransaction,
    pid,                    -- Process ID holding or waiting for the lock
    mode,                   -- Type of lock
    granted                 -- False indicates waiting
FROM pg_locks
WHERE NOT granted;          -- Only show processes WAITING for locks
```

- Lock: ロックを待っている、この場合は次のクエリーで確認する
- LWLock: 軽量ロックを待機中（Postgres内部メカニズム）。内部構造（例: バッファマッピング、WAL挿入）に競合がある可能性を示します。
- IO: ディスクI/Oを待機中（DataFileRead、WALWriteなど）。メモリ不足によりディスクからの読み取りが発生している、またはストレージが遅い可能性があります。
- Client: クライアントへデータ送信を待機中。実行中に停止する可能性は低いが、ネットワーク経路が飽和しているか、クライアントがデータを読み込んでいない可能性があります。
- CPU: プロセスがCPUを消費中（stateが'active'で、wait_eventがnullまたはそれほど示唆的でない場合）。非効率なプランが原因でアクティブに動作している可能性を示します。

と色々な可能性がありますが、あくまでも「Lock起因の長時間実行がある」との仮説を検証するためにこれらをやっているのです。

最後はtupleの数の変更確認のクエリーとなります。

```sql
-- tuples変更確認
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    n_live_tup + n_dead_tup AS total_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY total_tup DESC;
```

これらのクエリーを用意して、一つのスクリプトで一定の間隔で実行するようにしていました。

## 再チャレンジの結果

まず統計データとステータス監視についてですが、実際に本番で問題を再現した際に、上記のクエリーのスクリプトを回してログは取れましたが、`wait_event`がnullのままになっていて（もしくは別のクエリーで一瞬記録が見えたりする）、今回の長時間実行は、Lockを待っているわけではありませんでした。

ただ、一つ大きな進展として、`auto_explain`モジュールによって、実行プランはちゃんと取れました。その長時間実行のプランを、再現できない開発環境に作られたDBのプラント比較してみました。それでわかったこととして

![](https://storage.googleapis.com/zenn-user-upload/37387b08687e-20250609.png)

- 本番の実行時間は`2707151.330 ms`約45minかかっていました
- 本番では見積もりの行(plan rows)と実際の行(actual rows)に大きな差がある（1 vs 3000弱とか複数のジョインでみられている）
  - 実行プランは、上記の見積もりのミスによりネストループを選択している
  - ネストループは、ジョインする元テーブルAを一行毎にループして、それに対してジョイン先のテーブルBで対象を探すから、元テーブルのデータが多いと非常に非効率になる
  - 時間複雑度が単純計算でO(N*M)になる、ジョイン先でindex scanの場合はO(N * log M)
- share hitsが24億、つまりデータをメモリーにロードしているが何度も何度もそれをみている
  - これもネストループの問題で、1つのジョインでテーブルAの行数*Bの行数の比較が必要なので
  - 860万の`rows removed by join filter`との数が出ている -> tableA 3000 * tableB 3000 = 9,000,000との概算ができる

Devのdump DBでは
- 実行時間は84ms（チューニング済みの状態）
- 見積もりは割と正確（plan 3081 vs actual 2938）
  - 実行プランは上記の正確な見積もりより、ハッシュジョインを採用している
  - ハッシュジョインは、ジョインする元テーブルAのデータをハッシュテーブルに作り、ジョイン先テーブルBをループして（プランではseq scan）ハッシュテーブルからジョイン対象を見つける
  - 時間複雑度度がO(N + M) （今のデータ量はtempfileなし、disk scanもないのでメモリーだけいける）
- share hitsが724で健康的

シンプルに言うと、間違った見積もりにより、間違ったプランを選択肢、非効率な実行になってしまったのがわかりました。それでやりたいことも明確になっていて、とにかく開発環境に作られたダンプDBの状態にもっていきたい（正しい見積もりしてハッシュジョインを利用する）ことです。

## 対策

プランでわかったことは、統計データの問題で非効率的な結合を行ったのが原因だとわかります。そのため、解決の考えも割とわかりやすいと思います

- データ変換処理の開始時に、テーブル群Bに対してANALYZEを実行することで統計データを最新に更新すると、適切な見積もり行数になる
- ジョインのアルゴリズムがハズレになっているので、そちらをヒントなりなんなりで制御できると、ネストループからハッシュジョインに切り替えることができる

基本的に、DBのプランナー・オプティマイザーの決定に対して人為的に制御することがあまりお勧めできないので、間接的に、正確な統計データを用いて適切なプランを作ってもらう、というのが筋になると思います。ただ今回のケースは何方かと言えば、データ形式やデータ量と、処理の流れが決まっているものなので、後者を選択肢に入れても影響範囲が限定的になっています。

### ANALYZEで統計データ更新案

[ 公式ドキュメント ](https://www.postgresql.jp/document/14/html/sql-analyze.html)にも記載がありますが、

> ANALYZEはデータベース内のテーブルの内容に関する統計情報を収集し、その結果をpg_statisticシステムカタログに保存します。 問い合わせプランナが最も効率の良い問い合わせの実行計画を決定する際、この統計情報が使用されます。

### ジョインアルゴリズム制約案

[こちらのように](https://www.postgresql.jp/document/14/html/runtime-config-query.html)、ポスグレには様々な実行時のパラメーター調整ができます。そのなかで、プランナの判断を上書きするパラメーターも存在し、今回の例で言えば、`enable_nestloop`のフラグを、`on->off`にすることで目的は達成できます。なお、`mergejoin`は基本ソート前提なので、それを活用するためにはジョインキーのインデックス化が必要になりますが、今回の事例にはその条件が揃っていなく、ソートのコストが明らかにハッシュテーブルを作るより高いので、プランナーにとっては`hashjoin`一択になるのです。



## 結論とまとめ

---

[^XID値]: [ソース](https://github.com/postgres/postgres/blob/REL_14_17/src/include/access/transam.h#L31-L35)、[こちらの記事](https://www.alibabacloud.com/blog/599059)にも参考。
[^xid-freezing]: 厳密にいえば、TRX_AとかのIDではなく、データベースまたはテーブルの`frozendxid`を参照しています。`pg_database.datfronzenid`と`pg_class.relfrozenid`になります。
[^autovacuum-setting]: こちらのSQL文でautovacuumに関連する大域の設定詳細を確認することが可能: `select name, setting,unit from pg_settings where name like '%autovacuum%';`
[^db-downtime]: こちらのSQL分で再起動が必要なパラメータを一覧取得可能：`SELECT name FROM pg_settings WHERE context='postmaster'`。[こちら](https://pgpedia.info/hacks/administration/list-postgresql-configurations-which-require-a-server-restart.html)にも参考 。
