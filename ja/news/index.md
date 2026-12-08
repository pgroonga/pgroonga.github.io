---
title: おしらせ
upper_level: ../
---

# おしらせ

## 4.1.1: 2026-12-10 {#version-4-1-1}

### 改良

#### PostgreSQL 19に対応

PostgreSQL 19で動作するようになりました。PostgreSQL 19向けのパッケージを以下のプラットフォームで提供しました。

  * Debian GNU/Linux trixie (amd64/arm64): `postgresql-19-pgdg-pgroonga`
  * Ubuntu jammy, noble and resolute (amd64/arm64): `postgresql-19-pgdg-pgroonga`
  * AlmaLinux 9 and 10: `postgresql19-pgdg-pgroonga`

これらのパッケージ名でインストールしてください。PostgreSQL 19向けパッケージはPGDGパッケージのみとなります。PostgreSQL 19はDebianとUbuntuの公式リポジトリでまだパッケージ化されていないためです。

#### `pgroonga.enable_plugins` を追加

[GH-1048](https://github.com/pgroonga/pgroonga/issues/1048)[touhoku-japanさんの報告]

`pgroonga.enable_plugins` は `plugins` インデックスオプションを使えるかどうかを制御する新しく追加されたブール型パラメーターです。Groongaのプラグインは任意のコードを実行できるため、マルチテナントサービスの管理者はこのパラメーターを使って非スーパーユーザーが `plugins` インデックスオプションを使うことを禁止できます。

後方互換性のため既定値は `on` です。`off` の場合、`CREATE INDEX ... WITH (plugins = '...')` と `ALTER INDEX ... SET (plugins = '...')` はエラーになります。`PGC_SUSET` のパラメーターなので変更できるのはスーパーユーザーのみです。すでに `plugins` オプションを使っているインデックスは `off` でもそのまま動作し、`REINDEX` で再作成することもできます。

このパラメーターは `pgroonga_command('plugin_register ...')` を制限しないことに注意してください。これを制限するには `pgroonga_command()` に対して `REVOKE EXECUTE` を実行してください。

#### `pgroonga_wal_resource_manager` を使うスタンバイサーバーで `pgroonga_crash_safer` をサポート

以前は `pgroonga_wal_resource_manager` を使っているスタンバイサーバーで `pgroonga_crash_safer` を使うことは想定されていませんでした。このため、プライマリーとスタンバイで設定ファイルの値を変える必要がありました。

今回の変更で、`pgroonga_wal_resource_manager` を使っているスタンバイサーバーで、`pgroonga_crash_safer` が有効でも問題が発生しないよう変更したため、プライマリーとスタンバイで以下のように同じ設定を使えるようになりました。

```text
shared_preload_libraries = 'pgroonga_wal_resource_manager,pgroonga_crash_safer'
pgroonga.enable_wal_resource_manager = on
pgroonga.enable_crash_safe = on
```

#### `pgroonga_wal_resource_manager` で `pg_rewind` をサポート

以前は最終共通チェックポイント以降にPGroongaのインデックスが更新されていた場合、`pg_rewind` が失敗していました。

```text
pg_rewind: error: WAL record modifies a relation, but record type is not recognized: lsn: 0/30333F0, rmid: 138, rmgr: custom, info: 11
```

この修正により、最終共通チェックポイント以降にPGroongaのインデックスが更新されていた場合でも `pg_rewind` が失敗しなくなりました。

#### B-tree互換の比較条件で0ではないコストを使うように改善

以前は、PostgreSQLはPGroongaインデックスのコストを常に0として見積もっていました。そのため、generic planで `WHERE id = $1` や `WHERE id IN (...)` のように比較演算子だけを使うクエリでは、主キーのようなB-treeインデックスよりも常にPGroongaインデックスが優先されていました。

このリリースから、インデックスパスがB-tree互換の演算子（`<`、`<=`、`=`、`>=`、`>`）だけを含む場合は非ゼロのコストとPostgreSQLの統計情報を使うようになりました。`&@~` のようなPGroonga固有の演算子は今まで通りコスト0を返します。

```sql
PREPARE pk_lookup(bigint) AS SELECT * FROM items WHERE id = $1;
SET plan_cache_mode = force_generic_plan;
EXPLAIN EXECUTE pk_lookup(6);
-- Before: Index Scan using items_pgroonga_idx
-- After:  Index Scan using items_pkey
```

これにより、主キー検索のようにPGroongaを必要としないクエリで、PGroongaインデックスを強制的に使われることがなくなりました。

#### 言語モデルのライブラリを遅延して読み込むように改善

`_PG_init()` でllama.cppを初期化しすべてのggmlバックエンドを読み込むことをやめました。`pgroonga_language_model_vectorize()` の実行、`model` インデックスオプションの検証、セマンティック検索のオプション解決のように必要なときだけ言語モデルのローダーを開きます。これにより新しい接続での `LOAD 'pgroonga'` が速くなります：

| Groonga                   | Before          | After           |
| ------------------------- | --------------- | --------------- |
| Bundled llama.cpp (main)  | 16.1ms - 16.6ms | 10.3ms - 10.6ms |
| System llama.cpp (Debian) | 37.1ms - 37.5ms | 28.5ms - 28.9ms |

#### `pgroonga_wal_resource_manager` でスタンバイサーバーでのPGroongaのWALの適用を高速化

以前はstartupプロセスは各WALレコードの適用後に開いているGroongaのデータベース全体をロック付きでflushしていました。これは多くのオブジェクトが同期され、ロックされたオブジェクトが2回同期されるため遅くなっていました。

リカバリ中にGroongaのデータベースを変更するのはstartupプロセスだけです。そのためロックなしのflushは安全で、変更されたテーブルとそれに依存するオブジェクト（カラム、インデックスカラム、辞書）だけをflushすれば大丈夫です。

ext4（NVMe）でのベンチマーク結果を次に示します。スタンバイサーバーで `INSERT` レコードを適用する時間です。挿入した各行はインデックスごとにWALレコードを作ります。時間は2回の平均です：

| Rows   | Indexes |  Before |  After |
| -----: | ------: | ------: | -----: |
| 10,000 |       1 |   86.5s |  40.7s |
|  4,000 |       5 |  276.1s |  78.1s |

### 修正

#### PostgreSQL起動直後にPGroongaを使う操作が応答しなくなることがある問題を修正

この問題は、`pgroonga_crash_safer` を使っていないユーザーは影響を受けません。

PostgreSQLの起動直後に、同じデータベースで複数の接続があると、クライアントに応答が返らないことがあります。なお、PGroongaを使用しない操作はそのまま動作します。

#### `DROP DATABASE` の後に作成したデータベースで `pgroonga_crash_safer` がフラッシュプロセスを開始しない問題を修正

`DROP DATABASE` の後に作成したデータベースでは、PostgreSQLを再起動するまで、PGroongaを使う操作の応答が返らないことがありました。なお、PGroongaを使用しない操作はそのまま動作します。

#### PostgreSQL起動直後の最初のPGroongaの利用が失敗することがある問題を修正

この問題は、`pgroonga_crash_safer` を使っていないユーザーは影響を受けません。

PostgreSQLは `pgroonga_crash_safer` のメインプロセスを起動すると同時に、接続の受け入れを開始します。メインプロセスが自身のPIDを登録する前にバックエンドがPGroongaを使うと、以下のエラーが発生していました。

```text
ERROR:  pgroonga: pgroonga_crash_safer process doesn't exist: shared_preload_libraries may not include pgroonga_crash_safer
```

これは、通常の起動時およびクラッシュ後の再起動時の両方で発生していました。ただし、メインプロセスが起動中のごく短い期間のみ発生するもので、メインプロセスの起動が完了したあとにPGroongaを再び使えば成功していました。

#### `pgroonga_crash_safer` がフラッシュプロセスを開始できないときに接続がフラッシュプロセスを無限に待ち続ける問題を修正

`pgroonga_crash_safer` はPGroongaを有効にしているデータベースごとにバックグラウンドワーカーとしてフラッシュプロセスを起動します。`max_worker_processes` が小さすぎると、フラッシュプロセス用のバックグラウンドワーカーを確保できず、フラッシュプロセスを起動できません。この失敗が無視されていたため、PGroongaを使う接続はエラーも警告も出されないまま無限に待ち続けていました。

メインプロセスはフラッシュプロセスの起動に失敗した場合に警告を報告するようになりました。

```text
WARNING:  pgroonga: crash-safer: failed to start a flush process: 16926/1663
HINT:  You may need to increase max_worker_processes.
```

失敗が記録されている場合、フラッシュプロセスを待っている接続は無限に待つ代わりにエラーを報告します：

```text
ERROR: pgroonga: pgroonga_crash_safer failed to start a flush process
HINT:  You may need to increase max_worker_processes.
```

バックグラウンドワーカーのスロットが空くと新しい接続は成功します。

#### `pgroonga_crash_safer` により中断されたREINDEXが再実行されない問題を修正

`pgroonga_crash_safer` がPGroongaのインデックスを再構築している最中に、クラッシュまたは `pg_ctl stop -m immediate` でPostgreSQLが停止すると、次回起動後に検索が"object isn't found"エラーで失敗していました。中断された再構築は、次回起動時に再度実行されるようになりました。

#### `pgroonga_crash_safer` がスタンバイサーバーでREINDEXを試す問題を修正

この問題は、スタンバイサーバーで `pgroonga_crash_safer` と `pgroonga.enable_wal` を使っていないユーザーは影響を受けません。

`pgroonga.enable_wal` が有効なスタンバイサーバーで、`pgroonga_crash_safer` はGroongaのデータベースを開けないときにすべてのPGroongaのインデックスを再構築しようとしていました。しかし、スタンバイサーバーではこの再構築は常に失敗していました:

```text
ERROR:  cannot execute REINDEX during recovery
```

再構築が失敗した場合でも、`pgroonga_crash_safer` は「reindexed」とログに出力していました。

スタンバイサーバーでは、PGroongaのWALを適用することでGroongaのデータベースを復旧できるため、インデックスの再構築は不要ですし、スタンバイでは再構築を実行できないため、これをやめました。

#### `pgroonga_wal_resource_manager` を使うとGroongaのWALが増え続ける問題を修正

`pgroonga.enable_wal_resource_manager` が有効なときにサーバー起動後にPGroongaを使い始めたデータベースで発生していました。そのデータベースのGroongaのWALは増え続け、PostgreSQLの次回再起動時には不要なはずのPGroongaのインデックスの再構築が必ず発生していました。

#### `pgroonga_wal_resource_manager`だけが有効な場合に `pgroonga_wal_resource_manager` がprimaryでGroongaのWALを書き込む問題を修正

`pgroonga.enable_wal_resource_manager` だけが有効で `pgroonga.enable_crash_safe` が無効な場合、`pgrn*.wal` をフラッシュして削除するものが存在しないため `pgrn*.wal` は増え続けていました。

すでに存在している古い `pgrn*.wal` ファイルはこの修正では削除されません。`pgroonga_crash_safer` を有効にする前にPostgreSQLを正常に停止してこれらを削除してください。

#### アーカイブログリカバリでPGroongaのWALレコードが適用されない問題を修正

`recovery.signal` を使ったPITRのようなアーカイブログリカバリではベースバックアップ以降の変更がPGroongaのインデックスに適用されませんでした。たとえばベースバックアップの後に作成したPGroongaのインデックスは使えず、検索が"object isn't found"エラーで失敗していました。クラッシュしたprimaryを `standby.signal` で起動したときにstartupプロセスでクラッシュする問題も合わせて修正しました。

#### `pgroonga_standby_maintainer` が `SIGTERM` で終了しないことがある問題を修正

スタンバイサーバーが正しく停止できないことがありました。

#### スタンバイサーバーの停止時に `pgroonga_wal_resource_manager` がGroongaをファイナライズしない問題を修正

startupプロセスはGroongaのデータベースをクローズせずに終了していました。そのため、Groongaのデータベースは異常終了した状態になっていました。

#### 高速シャットダウンが `pgroonga_crash_safer` によるREINDEXの終了を待ってしまう問題を修正

高速シャットダウン（`pg_ctl stop -m fast`）は `pgroonga_crash_safer` によるインデックスの再構築の終了を待っていました。たとえば、200,000件のレコードを持つ4つのテーブルを再構築している最中の停止には3.1秒かかっていました。再構築を割り込んで中断するようにしたため、同じ停止は70ミリ秒になりました。

#### [macOS] `pgroonga_crash_safer` 関連の機能を使うとPGroongaがクラッシュすることがある問題を修正

macOSではシンボル解決の問題によりPGroongaが誤った関数を呼び出しており、クラッシュすることがありました。

#### `pgroonga_query_extract_keywords()` がインデックス名の後のごみデータを読むことがある問題を修正

インデックス名の引数の末尾を超えて読み取り、インデックス名が壊れることがありました。

### 感謝

- touhoku-japanさん

## 4.1.0: 2026-10-09 {#version-4-1-0}

### 改良

#### [`pgroonga_tuple_is_alive` Groonga関数](../reference/groonga-functions/pgroonga-tuple-is-alive.html): `post_filter` に対応

[`pgroonga_command()`](../reference/functions/pgroonga-command.html) でGroongaのコマンドを直接実行しているユーザー向けの変更です。SQLを通じてPGroongaを使っている多くのユーザーには影響はありません。

これまで `pgroonga_tuple_is_alive()` はGroongaの `select` コマンドの `filter` でしか使えませんでした。このリリースから `post_filter` でも使えるようになりました。

この機能を使うにはGroonga 16.1.3以降が必要です。

### 修正

#### `CREATE INDEX` をコミットする前に `VACUUM`/`ANALYZE` が実行されると必要なデータが削除されてしまうことがある問題を修正

[GH-1013](https://github.com/pgroonga/pgroonga/issues/1013)[Lev Litvinovさんの報告]

`CREATE INDEX` を実行したトランザクションがコミットされる前に別のセッションで `VACUUM` または `ANALYZE` を実行すると、PGroonga が作成したインデックスに必要なデータを削除してしまうことがありました。

この問題が発生すると、`REINDEX` を実行するまでそのインデックスを使った検索が"object isn't found"エラーで失敗していました。

### 感謝

- Lev Litvinovさん

## 4.0.9: 2026-09-23 {#version-4-0-9}

### 改良

#### `pgroonga_physical_table_names()` を新しく追加

パーティションテーブルに対してPGroongaのインデックスを作成すると、パーティションごとにインデックスが作成されます。これらのインデックスはそれぞれGroongaのテーブルを持っていますが、それらのGroongaのテーブル名を知る方法がありませんでした。

`pgroonga_physical_table_names()` は指定したパーティションインデックスのすべてのGroongaのテーブル名を返します。返り値はGroongaのコマンドの引数の形式に整形された `text[]` です。1つ目の引数はパーティションインデックスの名前、2つ目の引数は生成する引数名のプレフィックスです。

```sql
CREATE TABLE blogs (
  content text,
  registered_at date
) PARTITION BY RANGE (registered_at);

CREATE TABLE blogs_2025 PARTITION OF blogs
  FOR VALUES FROM ('2025-01-01') TO ('2025-12-31');
CREATE TABLE blogs_2026 PARTITION OF blogs
  FOR VALUES FROM ('2026-01-01') TO ('2026-12-31');

CREATE INDEX pgroonga_content_index ON blogs USING pgroonga (content);

SELECT pgroonga_physical_table_names('pgroonga_content_index', 'shard');
--               pgroonga_physical_table_names
-- ----------------------------------------------------------
--  {shard[0].table,Sources90187,shard[1].table,Sources90188}
-- (1 row)
```

#### `pg_stat_user_indexes` でインデックスのスキャン回数を確認できるように改良

[GH-1001](https://github.com/pgroonga/pgroonga/issues/1001)[SATO KENさんの報告]

PGroongaは `pg_stat_user_indexes` の `idx_scan` を更新していませんでした。そのため、PGroongaのインデックスを使って検索しても `idx_scan` は常に `0` のままでした。

このリリースからPGroongaは `idx_scan` を更新します。以下のようにPGroongaのインデックスが何回使われたかを確認できます。

```sql
SELECT idx_scan
  FROM pg_stat_user_indexes
 WHERE indexrelname = 'pgrn_content_index';
--  idx_scan
-- ----------
--         1
-- (1 row)
```

### 感謝

- SATO KENさん

## 4.0.8: 2026-08-03 {#version-4-0-8}

### 改良

#### [[Ubuntu][ubuntu]] Ubuntu 26.04 (Resolute Raccoon)をサポート

[GH-989]( https://github.com/pgroonga/pgroonga/issues/989 )[milliemoleさんの報告]

#### より大規模なデータに対しインデックス設定できるオプションを追加

PGroongaのインデックスは内部的には、Groongaのテーブルとして作成され、そこにインデックスのデータを追加します。デフォルトでは、このテーブルは `TABLE_PAT_KEY` です。

`TABLE_PAT_KEY` のトータルのキーサイズの上限は4GiBです。通常はこれで十分ですが、大規模なデータの環境では、データ追加時に"total key size is over"が発生することがあります。

この改良で、`TABLE_PAT_KEY` のトータルキーサイズの上限を4GiBから1TiBにするモードを新規に導入しました。この機能は、以下のように `lexicon_flags_mapping` を使うことで有効にできます。


```sql
CREATE TABLE memos (
  content text
);

CREATE INDEX pgrn_index ON memos
  USING pgroonga (content)
  WITH (lexicon_flags_mapping = '{
	  "content": ["LARGE"]
	}');
```

今のところ、このオプションは `LARGE` のみを指定できます。

#### [[Source][source]] ソースからビルドする手順をMakeからMesonに変更

[GH-459]( https://github.com/pgroonga/pgroonga.github.io/issues/459 )[junK433さんの報告]

[GH-989]( https://github.com/pgroonga/pgroonga/issues/989 )[milliemoleさんの報告]

#### [[Debian][debian]] Debian GNU/Linux 12 (bookworm)のサポートをやめました

2026-06-10でEOLになったためです。

### 修正

#### PGroongaがUUIDカラムの値を32byteに切り詰めてしまう問題を修正

[GH-947]( https://github.com/pgroonga/pgroonga/issues/947 )[Xuguang Wangさんの報告]

この問題は、Index Only scan または、マルチカラムインデックスでNOT NULLなカラムからUUIDの値を読み出す時にのみ発生します。UUIDの長さは33(32文字+NULL終端)ですが、ハイフンを含むUUIDは36文字になります。PGroongaは、ハイフンを含むUUIDを考慮していませんでした。

結果として、以下のような検索クエリーがエラーで失敗します：

```sql
CREATE TABLE data (
  id uuid NOT NULL
);

INSERT INTO data VALUES ('12345678-abcd-bcde-cdef-123456789012')

SELECT id
  FROM data
 WHERE id = '12345670-ABCD-BCDE-CDEF-123456789012';
-- ERROR:  invalid input syntax for type uuid: "12345670-ABCD-BCDE-CDEF-12345678"
```

#### Windows向けPGroongaがDebugモードでビルドされていた問題を修正

[GH-954]( https://github.com/pgroonga/pgroonga/issues/954 )[r-setoyamaさんの報告]

PGroongaがデバッグモードでビルドされていると、PGroongaロード時にデバッグ用のランタイムDLLを要求します。しかし、通常のWindows環境にはデバッグ用のランタイムDLLはありません。

その結果、PGroongaの起動に失敗することがあります。

#### `WHERE`句を持つ`UPDATE`と`VACUUM`が同時期に実行された時にクラッシュすることがある問題を修正

`WHERE`句を持つ`UPDATE`と`VACUUM`が同時期に実行されると、PGroongaは開いているオブジェクトを閉じますが、この閉じたオブジェクトは`WHERE`句の評価時に参照されることがあり、それが原因でクラッシュすることがあります。

このリリースで、この競合状態を防止する条件を追加しました。

### 感謝

- junK433さん

- milliemoleさん

- r-setoyamaさん

- Xuguang Wangさん

## 4.0.6: 2026-04-07 {#version-4-0-6}

### 改良

#### PostgreSQL 13のサポートをやめました

PostgreSQL 13は2025-11でEOLになったためです。

### 修正

#### `pgroonga_tokenize()`に無効なトークナイザーを指定してもエラーを出さない問題を修正

[GH-930](https://github.com/pgroonga/pgroonga/issues/930)[plw-pgさんの報告]

PGroongaは、以下のように`tokenizer`に無効な値を設定してもエラーを出していませんでした。この修正でエラーを出すようになります。

```sql
SELECT pgroonga_tokenize('This is a pen.',
                         'tokenizer', 'invalid');
```

#### `pgroonga.force_match_escalation = on`がWindows版のPostgreSQL 18で動作しない問題を修正

[GH-814](https://github.com/pgroonga/pgroonga/issues/814)

#### `pgroonga_normalize()`と`pgroonga_query_extract_keywords()`のメモリーリークを修正

これらの関数が呼ばれるたび、メモリーリークが発生していました。

### 感謝

* plw-pgさん

## 4.0.5: 2025-12-12 {#version-4-0-5}

### 改良

#### セマンティックサーチをサポート

セマンティック検索が利用可能になりました。

まだ実験的な機能です。

インデックスの作成方法と検索方法については、以下のドキュメントをご覧ください。

* [インデックスの作成方法。][create-index-using-pgroonga-semantic-search]

* 検索方法: [`&@*`][semantic-search-v2]演算子や[`<&@*>`][semantic-distance-v2]演算子を使います。

#### [`pgroonga_language_model_vectorize()`][language-model-vectorize]関数を追加

まだ実験的な機能です。

この関数は指定されたテキストの正規化されたエンべディングを返します。

### 修正

#### `LIKE`または`ILIKE`と`OR`を使ったときにPGroongaがレコードを返さない問題を修正

[GH-916](https://github.com/pgroonga/pgroonga/issues/916)

kurita0さんの報告。

PostgreSQLが`seqscan`を選択した場合は、この問題は発生しません。
この問題は、以下のようにPostgreSQLが`indexscan`または`bitmapscan`を選択した際に発生します。

```sql
CREATE TABLE memos (
  id integer,
  content text
);

INSERT INTO memos VALUES (1, 'PostgreSQL is a RDBMS.');
INSERT INTO memos VALUES (2, 'Groonga is fast full text search engine.');
INSERT INTO memos VALUES (3, 'PGroonga is a PostgreSQL extension that uses Groonga.');

CREATE INDEX grnindex
    ON memos
 USING pgroonga (content pgroonga_text_full_text_search_ops_v2)
  WITH (tokenizer='TokenNgram("unify_alphabet", false)');

SET enable_seqscan = off;
SET enable_indexscan = on;
SET enable_bitmapscan = off;

EXPLAIN (COSTS OFF)
SELECT id, content
  FROM memos
 WHERE content LIKE 'Po%' OR content LIKE 'Gr%';
                      QUERY PLAN                      
------------------------------------------------------
 Index Scan using grnindex on memos
   Index Cond: (content ~~ ANY ('{Po%,Gr%}'::text[]))
(2 rows)

SELECT id, content
  FROM memos
 WHERE content LIKE 'Po%' OR content LIKE 'Gr%';
 id | content
----+---------
(0 rows)

SET enable_seqscan = off;
SET enable_indexscan = off;
SET enable_bitmapscan = on;

EXPLAIN (COSTS OFF)
SELECT id, content
  FROM memos
 WHERE content LIKE 'Po%' OR content LIKE 'Gr%';
                               QUERY PLAN                               
------------------------------------------------------------------------
 Bitmap Heap Scan on memos
   Recheck Cond: ((content ~~ 'Po%'::text) OR (content ~~ 'Gr%'::text))
   ->  Bitmap Index Scan on grnindex
         Index Cond: (content ~~ ANY ('{Po%,Gr%}'::text[]))
(4 rows)

SELECT id, content
  FROM memos
 WHERE content LIKE 'Po%' OR content LIKE 'Gr%';
 id | content
----+---------
(0 rows)
```

### 感謝

* OreoYangさん

  * 開発中のカスタムスキャンにて、スナップショットの使い方を修正していただきました。 [GH-898](https://github.com/pgroonga/pgroonga/pull/898)

* kurita0さん

## 4.0.4: 2025-10-02 {#version-4-0-4}

### 改良

#### PostgreSQL 18をサポート

PostgreSQL 18向けのパッケージを提供しました。

#### [[Debian][debian]] Debian GNU/Linux trixieをサポート

Debian GNU/Linux trixie 向けのパッケージを提供しました。

#### [[AlmaLinux][almalinux]] AlmaLinux 10をサポート

AlmaLinux 10向けのRPMパッケージを提供しました。

#### [[AlmaLinux][almalinux]] AlmaLinux 9のPostgreSQL 14をサポート

Almalinux 9のPostgreSQL 14向けのパッケージを提供出来ていなかったため、提供しました。

#### PostgreSQL 18でソート済みインデックススキャンをサポート

[GH-771](https://github.com/pgroonga/pgroonga/pull/771)

PostgreSQL 18以降で、PostgreSQLのプランナはPGroongaをソート可能なインデックスとして認識できるようになりました。

`WHERE ... ORDER BY ... LIMIT`のようなクエリで、PGroongaで絞り込みとソート済みのレコードをPostgreSQLに返すことができます。
これにより、多くのレコードがマッチするときの応答時間の改善が見込めます。

```sql
CREATE TABLE messages (
  id serial,
  content text
);

CREATE INDEX messages_index ON messages
  USING PGroonga (content, id);

INSERT INTO messages (content)
  SELECT content FROM (SELECT 'a' AS content, generate_series(0, 9999)) AS values;
INSERT INTO messages (content)
  SELECT content FROM (SELECT 'b' AS content, generate_series(0, 9999)) AS values;
INSERT INTO messages (content)
  SELECT content FROM (SELECT 'c' AS content, generate_series(0, 9999)) AS values;

EXPLAIN ANALYZE VERBOSE
  SELECT * FROM messages
    WHERE content = 'b'
    ORDER BY id DESC LIMIT 10;
--                                                                        QUERY PLAN
-- --------------------------------------------------------------------------------------------------------------------------------------------------------
--  Limit  (cost=0.00..6.67 rows=10 width=36) (actual time=0.385..0.389 rows=10.00 loops=1)
--    Output: id, content
--    Buffers: shared hit=1
--    ->  Index Scan Backward using messages_index on public.messages  (cost=0.00..100.02 rows=150 width=36) (actual time=0.384..0.387 rows=10.00 loops=1)
--          Output: id, content
--          Index Cond: (messages.content = 'b'::text)
--          Index Searches: 0
--          Buffers: shared hit=1
--  Planning:
--    Buffers: shared hit=35
--  Planning Time: 5.679 ms
--  Execution Time: 0.438 ms
-- (12 rows)
```

## 4.0.2: 2025-09-12 {#version-4-0-2}

### 改良

#### 最新のDockerイメージを公開

Dockerイメージを更新し、最新のPostgreSQLリリースバージョンに対応しました。対応バージョンは次のとおりです。

- PostgreSQL 17.6
- PostgreSQL 16.10
- PostgreSQL 15.14
- PostgreSQL 14.19
- PostgreSQL 13.22

## 4.0.1: 2025-02-14 {#version-4-0-1}

This is a bug fix release.

### 改良

#### Dropped support for Ubuntu 20.04

[GH-709](https://github.com/pgroonga/pgroonga/issues/709)

Because Ubuntu 20.04 will reach EOL on 2025-05.

### 修正

#### Fixed an upgrade bug

[GH-713](https://github.com/pgroonga/pgroonga/issues/713)

It depends on initial PGroonga version you installed whether this happens or not. If you installed PGroonga 2.4.1 or earlier as the initial version, this will happen. There was a bug in 2.4.1 to 2.4.2 upgrade code. `pgroonga.snippet_html()` signature wasn't upgraded.

If you installed PGroonga 2.4.1 or earlier as the initial version, you can `ALTER EXTENSION pgroonga UPGRADE` without error with 4.0.1.

If you installed PGroonga 2.4.2 or later as the initial version, you don't need 4.0.1. 4.0.0 works.

Reported by Tim Abbott. Thanks!!!

### 感謝

* Tim Abbott

## 4.0.0: 2025-02-09 {#version-4-0-0}

This is a major release!

This release includes backward incompatibility changes. But they are affected to only users who still use PGroonga 1 API (`pgroonga.XXX` API). PGroonga 1 API was deprecated when we released PGroonga 2.0.0 on 2017-08-17. It's about 8 years ago. We hope that nobody is still using PGroonga 1 API.

If you're still using PGroonga 1 API, you should migrate to PGroonga 2.0.0 or API (`pgroonga.XXX` -> `pgroonga_XXX`) before you upgrade to PGroonga 4.0.0.

### 改良

  * Removed PGroonga 1 API. `pgroonga` schema isn't used anymore.

    * [GH-647](https://github.com/pgroonga/pgroonga/issues/647)

  * [`pgroonga_crash_safer` module][pgroonga-crash-safer]: Added support for database that PGroonga is installed in not `public` schema.

    * [GH-643](https://github.com/pgroonga/pgroonga/issues/643)

    * [GH-644](https://github.com/pgroonga/pgroonga/issues/644)

    * Reported by kurita0

  * Added support for parallel index build. This requires PostgreSQL 17 or later.

### 修正

  * Fixed a bug that `float4` index doesn't work with Groonga 10.0.2 or later.

    * [GH-665](https://github.com/pgroonga/pgroonga/issues/665)

### 感謝

  * kurita0

## 3.2.5: 2024-12-05 {#version-3-2-5}

### 改良

  * [[`pgroonga_wal_resource_manager` module][pgroonga-wal-resource-manager]] Improved `CREATE INDEX` and `REINDEX` performance.

  * [[`pgroonga_text_array_regexp_ops_v2` operator class][text-array-regexp-ops-v2]] Added a operator class for `text[]` and regular expression.

  * [[`&~` operator][regular-expression-v2]] Changed to return an empty result instead of error for `NULL` pattern.

  * Dropped support for PostgreSQL 12.

### 修正

  * [[`pgroonga_wal_resource_manager` module][pgroonga-wal-resource-manager]] Fixed memory leaks.

  * [[`&~` operator][regular-expression-v2]] Fixed a crash bug with an empty pattern.

  * [[`pgroonga_list_lagged_indexes()`][list-lagged-indexes]] Fixed a bug that some lagged indexes may not be detected.

  * [[`&~|` operator][regular-expression-in-v2]] Fixed a crash bug with one or more empty patterns.

## 3.2.4: 2024-10-03 {#version-3-2-4}

### 改良

  * Added support for PostgreSQL 17.

## 3.2.3: 2024-09-25 {#version-3-2-3}

### 改良

  * [[`pgroonga.log_rotate_threshold_size` parameter][log-rotate-threshold-size]][[`pgroonga.query_log_rotate_threshold_size` parameter][query-log-rotate-threshold-size]] Added `pgroonga.*log_rotate_threshold_size` parameter. [GH-532]

    It is available in Groonga 14.0.7 or later.

### 修正

  * Fixed a build error when we build Homebrew's PGroonga from source in combination with Postgres.app. [GH-531][Reported by siyukatu]

  * Fixed a bug that `log_level` is not reflected when we specify `pgroonga.log_type = postgresql`.

### 感謝

  * siyukatuさん

## 3.2.2: 2024-08-05 {#version-3-2-2}

### 改良

  * [[`pgroonga_wal_resource_manager` module][pgroonga-wal-resource-manager]] Added information to log.

  * Dropped support for Debian 11 (bullseye).

### 修正

  * [`pgroonga_condition()`] Fixed a bug that occurred when upgrading to 3.2.1 with PGroonga installed.

    * The following error occurred:

      * `HINT:  Could not choose a best candidate function. You might need to add explicit type casts.`

      * `ERROR:  function pgroonga_condition(unknown) is not unique`

## 3.2.1: 2024-07-04 {#version-3-2-1}

### 改良

  * [[`pgroonga_wal_resource_manager` module][pgroonga-wal-resource-manager]] Added a new module `pgroonga_wal_resource_manager`

    * PGroonga WAL is automatically applied when this module is enabled.

  * Added support downgrade by using `ALTER EXTENSION ... UPDATE`.

    Note that this feature only enable 3.2.1, currently.
    This feature can't use before 3.2.1.

  * [[`pgroonga_list_broken_indexes()`][list-broken-indexes]] Added a new function `pgroonga_list_broken_indexes()`.

    This function list the indexes of PGroonga's that may be broken.

  * [[`pgroonga_crash_safer` module][pgroonga-crash-safer]] Putted index names when the `pgroonga-crash-safer` rebuild index in log.

  * [WAL] Added support for registering a plugin.

    `plugin = '...'` in `WITH` phrase is also written into PGroonga's WAL.

  * [[`pgroonga_list_lagged_indexes()`][list-lagged-indexes]] Added a new function `pgroonga_list_lagged_indexes()`.

    This function display a index of PGroonga with unapplied PGroonga WAL (not PostgreSQL WAL).

  * [[`pgroonga-primary-maintainer.sh`][primary-maintainer]] Added a new execution file `pgroonga-primary-maintainer.sh`.

    * This command is used to suppress the size of PGroonga WAL on the primary server where WAL is enabled.

    * Also added execution file to configure systemd timer.

      * [`pgroonga-generate-primary-maintainer-service.sh`][generate-primary-maintainer-service]

      * [`pgroonga-generate-primary-maintainer-timer.sh`][generate-primary-maintainer-timer]

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 24.04 (Noble Numbat).

  * [`pgroonga_condition()`] Added support `fuzzy_max_distance_ratio`

### 修正

  * [[`&@~` operator][query-v2]] Fixed a crash bug with multiple conditions including blank only query condition.

    An error will occur if any of the multiple conditions have a blank space condition as below.

    ```sql
    CREATE TABLE memos (
      id integer,
      content text
    );
    INSERT INTO memos VALUES (1, 'PostgreSQL is a RDBMS.');
    INSERT INTO memos VALUES (2, 'Groonga is fast full text search engine.');
    INSERT INTO memos VALUES (3, 'PGroonga is a PostgreSQL extension that uses Groonga.');
    CREATE INDEX grnindex ON memos USING pgroonga (content);
    SELECT id, content
      FROM memos
     WHERE content &@~ pgroonga_condition('PGroonga') AND
           content &@~ pgroonga_condition(' ');
    ```

  * Fixed a crash bug related to auto vacuum

    This is happen when:

      * A query has multiple index scans and/or bitmap scans with
        PGroonga indexes
      * Auto vacuum is executed while the query is executing

    If you're lucky, this may not cause a crash. But the following errors
    may be happen:

      * "invalid match target: <>"
      * "column isn't found"

## 3.2.0: 2024-04-18 {#version-3-2-0}

### 修正

  * Fixed a crash on connection close.

    This occurred when the connection was closed "during a transaction
    and when releasing resources for a sequential search".

    This was caused by a callback being run to release a sequential search
    resource even though all resources had already been released.

    Fixed unregistration of callbacks that are no longer needed when releasing
    all resources.

## 3.1.9: 2024-03-27 {#version-3-1-9}

### 改良

  * Added [`pgroonga_crash_safer.max_recovery_threads`][pgroonga-crash-safer-max-recovery-threads] parameter to [`pgroonga-crash-safer`][pgroonga-crash-safer].

## 3.1.8: 2024-02-27 {#version-3-1-8}

### 修正

  * Fixed a crash bug when the last cached sequential search datum was vacuumed that is happen every 100 queries.

    Note that "vacuum" here is PGroonga internal vacuum only for sequential search datum.
    It's not PostgreSQL's vacuum.

    For example, we are crashed PGroonga by executing in the following procedure.

    1. We send the following query to PostgreSQL.

       `SELECT WHERE content &@ ('hello', null, 'memos_index')::pgroonga_full_text_search_condition;`.

    2. We send hundred non PGroonga's sequential search related queries such as `SELECT 1;`.

    3. We send the query same as 1. to PostgreSQL again.

## 3.1.7: 2024-02-05 {#version-3-1-7}

### 改良

  * PGroonga avoid blocking of process termination while [`pgroonga-crash-safer`][pgroonga-crash-safer] is flushing.

### 修正

  * [[`pgroonga_highlight_html` function][highlight-html]] Fixed a bug that PGroonga may crash if valid index name is specified and then an invalid index name is specified.

## 3.1.6: 2024-01-10 {#version-3-1-6}

### 改良

  * Added a new script for setting up the build environment. [GitHub#358][Patched by askdkc]

  * Added a new option `pgroonga.enable_row_level_security`.

    If we disabled `pgroonga.enable_row_level_security`, PGroonga might improve performance.
    However, it has a security risk.

    So, we must not disable this option when we use RLS.
    We must check whether we don't use RLS before we disable this.

  * Added new type `pgroonga_condition` and new function `pgroonga_condition()`.

    `pgroonga_full_text_search_condition` type and `pgroonga_full_text_search_condition_with_scorers` type are deprecated.
    We use `pgroonga_condition` type instead.

    Here is the signature of `pgroonga_condition()`.

    ```
    pgroonga_condition(query text,
                       weights int[],
                       scorers text[],
                       schema_name text,
                       index_name text,
                       column_name text)
    ```

### 修正

  * Fixed a bug if we update PGroonga from 2.4.1 to 2.4.2, we can't use `pgroonga_snippet_html()`. [Reported by takadat]

  * Fixed a bug if we specify non PostgreSQL's table as the first argument of `pgroonga_query_expand()`, PGroonga crashes as below.

    ```sql
    CREATE EXTENSION IF NOT EXISTS postgres_fdw;

    CREATE SERVER remote_server
        FOREIGN DATA WRAPPER postgres_fdw
        OPTIONS (host 'localhost', port '5432', dbname 'remote_database');

    CREATE FOREIGN TABLE synonym_groups (
      synonyms text[]
    ) SERVER remote_server;

    SELECT pgroonga_query_expand('synonym_groups',
                                 'synonyms',
                                 'synonyms',
                                 'groonga');

    server closed the connection unexpectedly
    	This probably means the server terminated abnormally
    	before or while processing the request.
    The connection to the server was lost. Attempting reset: Failed.
    ```

  * Fixed a bug if many error occured in PGroonga, PostgreSQL might consume all error stack and PANIC.

    This problem might occure since PGroonga 2.3.3.

### 感謝

  * askdkc
  * takadat

## 3.1.5: 2023-09-29 {#version-3-1-5}

### 修正

  * [[`pgroonga_highlight_html` function][highlight-html]] [[`&@~`
    operator][query-v2] and so on for sequential search] Fixed a crash
    bug when nonexistent attribute name in the index is specified.

## 3.1.4: 2023-09-29 {#version-3-1-4}

### 改良

  * Added support for PostgreSQL 16.

  * Dropped support for Amazon Linux 2.

  * Added `tokenizer_mapping` option that can be used to customize
    tokenizer for each indexed target.

  * [[`` &` `` operator][script-v2]] Raised an error for sequential
    scan explicitly.

  * [[`pgroonga_highlight_html` function][highlight-html]] [[`&@~`
    operator][query-v2] and so on for sequential search] Added support
    for specifying full index name to use the specific index's
    configuration.

## 3.1.3: 2023-08-17 {#version-3-1-3}

### 修正

  * [`pgroonga_highlight_html` function][highlight-html]: Fixed a
    crash bug.  This may be occurred only when you use
    `NormalizerTable` in your index and specify the index that uses
    `NormalizerTable`.

  * Fixed a bug that PGroonga WAL may not be applied on standbys.

    This isn't caused by broken PGroonga WAL. So you can fix this
    problem by just upgrading your PGroonga to 3.1.3 or later.

## 3.1.2: 2023-08-09 {#version-3-1-2}

### 改良

  * [[Crash safe][crash-safe]] Added support for resetting WAL applied
    position automatically on startup only on primary.

    Note that this is not done on standbys because WAL applied
    position may not be the latest on standbys.

  * [[`pgroonga_standby_maintainer.max_parallel_wal_appliers_per_db` parameter][pgroonga-standby-maintainer-max-parallel-wal-appliers-per-db]]
    Added support for parallel WAL application.

### 修正

  * Fixed a crash bug in sequential search. This may be occurred only
    when you use `NormalizerTable` in your index and specify the index
    that uses `NormalizerTable` by
    `pgroonga_full_text_search_condition` or
    `pgroonga_full_text_search_condition_with_scorers`.

## 3.1.1: 2023-07-25 {#version-3-1-1}

### 改良

  * [[Debian][debian]] Added support for Debian GNU/Linux bookworm.

## 3.1.0: 2023-07-12 {#version-3-1-0}

### 改良

  * Required Groonga 13.0.2 or later.

  * Added support for backtrace on `abort()`.

### 修正

  * Fixed a potential crash bug when `VACUUM` including auto `VACUUM`
    is used.

## 3.0.9: 2023-07-03 {#version-3-0-9}

### 改良

  * [[`pgroonga_query_expand` function][query-expand]] Added support
    for trace log.

## 3.0.8: 2023-06-22 {#version-3-0-8}

### 改良

  * [[`&=~` operator][equal-query-v2]] Added support for
    `pgroonga_full_text_search_condition` to use an index options in
    sequential search too.

  * [[`pgroonga.enable_trace_log` parameter][enable-trace-log]] Added
    support for trace log.

## 3.0.7: 2023-06-13 {#version-3-0-7}

### 改良

  * Improved error handling on sequential search.

  * [[`pgroonga_query_expand` function][query-expand]] Used
    `AnyArrayType` API instead of `ArrayType` API again because it
    doesn't have a problem.

  * [[`pgroonga_score` function][score]] Improved performance when HOT
    doesn't exist.

    [GH-346][gh-346] [Reported by Michael Fester]

  * [[Windows][windows]] Required CMake 3.16 or later on build.

### 感謝

  * Michael Fester

## 3.0.6: 2023-06-01 {#version-3-0-6}

### 改良

  * [`pgroonga_wal_set_applied_position` function][wal-set-applied-position]:
    Added support for declarative partitioning with PostgreSQL < 15.

  * `VACUUM`: Added support for removing broken objects forcibly.

  * [`pgroonga_highlight_html` function][highlight-html]: Rejected
    parent index of declarative partitioning explicitly.

### 修正

  * [Streaming replication][streaming-replication]: Fixed a bug that
    needless WAL may be applied by `SELECT`/`INSERT`/`DELETE`/`UPDATE`
    while `REINDEX CONCURRENTLY`.

## 3.0.5: 2023-05-31 {#version-3-0-5}

### 改良

  * [`pgroonga_wal_set_applied_position` function][wal-set-applied-position]:
    Added.

### 修正

  * Fixed a crash bug that may be occurred when `VACUUM` including
    `autovacuum` is finished while index scan is executed.

## 3.0.4: 2023-05-29 {#version-3-0-4}

### 改良

  * [[`pgroonga_query_expand` function][query-expand]] Reverted using
    `AnyArrayType` API instead of `ArrayType` API because it seems
    that it's needless.

### 修正

  * [[`pgroonga_query_expand` function][query-expand]] Fixed a crash
    bug when synonyms array includes a `NULL` element.

## 3.0.3: 2023-05-18 {#version-3-0-3}

### 修正

  * Fixed a bug that PGroonga may have crashed when PGroonga writed PGroonga's WAL.

  * [GH-336][gh-336]: Fixed a bug that PGroonga crashed if we specify ``shared_preload_libraries = 'pgroonga'`` in the PostgreSQL's config file. [Reported by askdkc and Rui Chen]

    PGroonga doesn't crash even if we specify ``shared_preload_libraries = 'pgroonga'`` by this modification.

    However, if we specify ``shared_preload_libraries = 'pgroonga'``, PGroonga doesn't work well.
    For example, ``CREATE INDEX USING pgroonga`` is failed.
    However, probably, old PGroonga also has not worked well with ``shared_preload_libraries = 'pgroonga'``.
    Because we don't have a timing that initializes Groonga's DB.

    Therefore, we don't specify ``shared_preload_libraries = 'pgroonga'`` in the PostgreSQL's config file.

### 感謝

  * askdkc
  * Rui Chen

## 3.0.2: 2023-05-11 {#version-3-0-2}

### 修正

  * Fixed a bug that PGroonga may crash when we used ``pgroonga_query_expand()``.

    However, probably, this problem rarely occur.

  * Fixed a bug that ``SELECT`` using PGroonga's index may fail after PostgreSQL crashed while execution ``INSERT``.

    However, probably, this problem rarely occur.

  * [GH-331][gh-331]: Fixed a bug that many compile errors rised when we did not not define ``HAVE_MSGPACK`` in ``src/pgrn-wal.c``. [Reported by OBATA Akio]

    This problem only occures when we build PGroonga from sources.

### 感謝

  * OBATA Akio

## 3.0.1: 2023-04-27 {#version-3-0-1}

### 改良

  * [[`pgroonga_wal_status` function][wal-status]] Added a newly function ``pgroonga_wal_status()``.

    This function display a status of applying PGroonga's WAL.
    The maximum size of PGroonga's WAL is limited by ``pgroonga.max_wal_size``.

    If we execute many modification before PGroonga doesn't apply PGroonga's WAL, not applied PGroonga's WAL may lost.
    Because PGroonga's WAL is over writed from the head of it when the size of modification over ``pgroonga.max_wal_size``

    We understand the size of applied PGroonga's WAL by this function. Therefore we can prevent lost for not applied PGroonga's WAL.

### 修正

  * Fixed a bug that dead lock occures when we execute ``UPDATE`` or ``INSERT`` while we execute ``REINDEX INDEX ... CONCURRENTLY``.

  * [GH-90][gh-90], [GH-117][gh-117]: Fixed a bug that if we repeated ``REINDEX`` and ``VACUUM``, PGroonga may return incorrect results and fail ``INSERT``.

    For example, if this problem is occurred when INSERT, the following error is raised:

    ```
    ERROR:  pgroonga: [insert] failed to add a record: <75300883>:
    [table][add][hash] failed to add:
     #<key "\u0013\u0000}\u0004\u0000\u0000\u0000\u0000"
       table:#<hash Sources17192 key:ShortText>>
    ```

### 感謝

  * Daisuke Ando
  * Raphael Gaschignard

## 3.0.0: 2023-04-13 {#version-3-0-0}

### 改良

  * [GH-291][gh-291]: Stopped defining v1 compatible operators to the `public` schema. Now, you can install PGroonga to non-`public` schema (Supabase uses `extensions` schema by default) and work without any tricky SQL.

    This is a backward incompatible change but most users will not be affected because PGroonga 2.0.0 was released 6 years ago. Most users must not use v1 compatible operators.

  * [GH-308][gh-308]: [[`pgroonga_query_extract_keywords` function][query-extract-keywords]] Added support for `query_allow_column=true` by specifying index name.
    [Reported by yodhcn]

  * [GH-317][gh-317]: [[`&=~` operator][equal-query-v2]] Added support for query syntax for `text[]` and `varchar[]`.
    [Reported by yodhcn]

### 感謝

  * yodhcn

## 2.4.7: 2023-03-27 {#version-2-4-7}

### 改良

  * Added a newly support for AlmaLinux 9.

  * Dropped support for Ubuntu 18.04.

    Because Ubuntu 18.04 will reache EOL in April 2023.

### 修正

  * Fixed a bug that PGroonga crashed when we execute ``CREATE INDEX`` against a column of UUID type. [GitHub:GH-305][Reported by ghevge]

### 感謝

  * ghevge

## 2.4.6: 2023-03-24 {#version-2-4-6}

### 改良

  * [`&^` operator][prefix-search-v2] Added support for ``pgroonga_full_text_search_condition``.

  * [[`pgroonga_highlight_html` function][highlight-html]] Added support prefix search.

  * [`&=` operator][exact-match-search] Added a newly operator `&=`.

    We can use custom normalizers with this in exact match search even if PGroonga's index is used or not.

  * Added support for UUID type. [GitHub#302][Reported by ghevge]

  * [tuning] Added a newly documentation for PGroonga's tunung. [GitHub:pgroonga/pgroonga.github.io#99][Patched by askdkc]

  * [streaming-replication] Update replication example to use Ubuntu 22.04 and the latest PostgreSQL. [GitHub:pgroonga/pgroonga.github.io#100][Patched by askdkc]

### 感謝

  * askdkc
  * ghevge

## 2.4.5: 2023-03-06 {#version-2-4-5}

### 修正

  * [[`pgroonga_text_regexp_ops_v2` operator class][text-regexp-ops-v2]] Fixed a bug that TokenRegexp isn't used with options. [GitHub#293][Reported by askdkc]

  * [[Crash safe][crash-safe]] Fixed a bug that re-index recovery doesn't work.

### 感謝

  * askdkc

## 2.4.4: 2023-01-29 {#version-2-4-4}

### 改良

  * [[`pgroonga_wal_apply` function][wal-apply]] add target index information to error logs

    We can find indexes that failed to apply WAL records of PGroonga by this modification.

## 2.4.3: 2023-01-06 {#version-2-4-3}

### 改良

  * [[`pgroonga_highlight_html` function][highlight-html]] Added support for the `text[]` type as `target`. [GitHub#219][Reported by Kentaro Hayashi] 

    We can now specify the `text[]` type as `target` with `pgroonga_highlight_html`.
    It only supported the `text` type for `target` before.

    A type of a returned value is also `text[]` when we specify the `text[]` type as `target`.

    ```sql
    SELECT pgroonga_highlight_html(
      ARRAY['one two three', NULL, 'five', 'six three'],
      ARRAY['two', 'six']);
    --                                     pgroonga_highlight_html                                        
    -- -------------------------------------------------------------------------------------------------------
    -- {"one <span class=\"keyword\">two</span> three",NULL,five,"<span class=\"keyword\">six</span> three"}
    -- (1 row)
    ```

### 修正

  * Fixed a bug that PGroonga failed to create an index during executing two-phase commit. [GitHub#269][Reported by Raif Atef]

  * Published the latest [Docker image](https://hub.docker.com/r/groonga/pgroonga).

    The matched Docker images were not published between 2.3.9 and the current version.

### 感謝

  * Kentaro Hayashi

  * Raif Atef

## 2.4.2: 2022-11-29 {#version-2-4-2}

### 改良

  * Added support for PostgreSQL 15 on Windows.[GitHub#256][Reported by Raif Atef]

  * Added support for PostgreSQL 15 on Ubuntu 22.04.

  * Added a new module [`pgroonga_standby_maintainer` module][pgroonga-standby-maintainer] executing ``pgroonga_wal_apply()`` and ``pgroonga_vacuum()`` automatically on a standby database.

  * [`pgroonga_snippet_html` function][snippet-html] Added a new argument, ``pgroonga_snippet_html``, specifying snippet length dynamically.[GitHub#253][Reported by askdkc][GitHub#255][Patched by askdkc]

### 修正

  * Fixed a bug that ``VACUUM`` fails while we execute two-phase commit. [GitHub#252][Reported by Raif Atef]

### 既知の問題

  * PGroonga may fail to create index while we execute two-phase commit. [GitHub#269][Reported by Raif Atef]

### 感謝

  * askdkc

  * Raif Atef

## 2.4.1: 2022-10-28 {#version-2-4-1}

### 改良

  * Added support for PostgreSQL 15.

  * Dropped support for PostgreSQL 10.

    Because PostgreSQL 10 will reach EOL on November 2022.

  * [[`` &@~ `` operator for jsonb type][query-jsonb-v2]] Added translation about how to perform full text search with indexes against jsonb type values. 
    [GitHub:pgroonga/pgroonga.github.io#83][Patched by askdkc]

### 感謝

  * askdkc

## 2.4.0: 2022-10-07 {#version-2-4-0}

### 改良

  * [[Ubuntu][ubuntu]] Added support for PoatgreSQL 10, 11, 12, 13, and 14 for PGDG packages on Ubuntu 22.04. [GitHub#228][Reported by sousuke0422]

### 感謝

  * sousuke0422

## 2.3.9: 2022-09-14 {#version-2-3-9}

### 修正

  * Fixed a bug that PGroonga crash when an append node that had "never executed" statue existed in a query plan.

    For example, this bug occurred in a following condition.

      * If PostgreSQL narrow down child nodes by "Partition pruning" function.

## 2.3.8: 2022-08-08 {#version-2-3-8}

### 改良

  * Added support for Unlogged Table. [GitHub#95][Reported by kurita0]

    We can create a index of PGroonga on Unlogged Table.

  * [[Debian][debian]] Dropped support for Debian 10 (buster).

    Because Debian 10 (buster) reaches EOL in August 2022.

  * [[Ubuntu][ubuntu]] Dropped ssupport for Ubuntu 21.10 (Impish Indri).

    Because Ubuntu 21.10 reached EOL in July 2022.

  * [[pgroonga-query-expand][query-expand]] Added document for an example of how to search keywords using synonym groups. [GitHub:pgroonga/pgroonga.github.io#71][GitHub:pgroonga/pgroonga.github.io#72][Patched by askdkc]

### 感謝

* kurita0
* askdkc

## 2.3.7: 2022-06-07 {#version-2-3-7}

  * Add support for `pg_stat_progress_create_index`.

    We can get the progress for creating an index of PGroonga.

  * [[Windows][windows]] Upgraded bundled Groonga to 12.0.4.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 22.04.

## 2.3.6: 2022-03-17 {#version-2-3-6}

  * [[Crash safe][crash-safe]] Improved reindex order.

    * PGroonga also became able to reindex against indexes that have dependencies by this improvement.

  * Added support for PostgreSQL 12.5.

### 修正

  * [[Crash safe][crash-safe]] Fixed a bug that `REINDEX` failed even if `REINDEX` succeed actually.

## 2.3.5: 2022-03-09 {#version-2-3-5}

### 改良

  * [[CentOS][centos]] Dropped support for CentOS 8.

  * Added support for PostgreSQL 15.

  * [[Crash safe][crash-safe]] Improved performance.

  * Added support for parallel vacuum.

  * Added support for `INCLUDE` in `CREATE INDEX`.

  * Added support for `INCLUDE` in `CREATE INDEX`.

  * [[`pgroonga_text_term_search_ops_v2` operator class][text-term-search-ops-v2]] Ignored empty terms with warning.
    [Gitter#6204a9bfced11857f9a1852d](https://gitter.im/groonga/en?at=6204a9bfced11857f9a1852d)[Reported by Zhanzhao (Deo) Liang]

  * [`pgroonga_crash_safer` module][pgroonga-crash-safer]
    Added support for logging backtrace on crash.

  * [[Amazon Linux][amazon-linux]] Changed to use PostgreSQL package provided by Amazon Linux not PostgreSQL.

  * [[Windows][windows]] Upgraded bundled Groonga to 12.0.1.

  * [[Ubuntu][ubuntu]] Dropped support for Ubuntu 21.04.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 21.10.

### 修正

  * Fixed a bug that index only scan may return `NULL` unexpectedly.

### 感謝

  * Zhanzhao (Deo) Liang

## 2.3.4: 2021-11-09 {#version-2-3-4}

### 改良

  * [[AlmaLinux][almalinux]] Added support for AlmaLinux 8.

### 修正

  * Fixed a crash bug when we execute `EXPLAIN ANALYZE` on sequential search.

## 2.3.3: 2021-11-05 {#version-2-3-3}

### 改良

  * Added support for [row level security][postgresql-row-level-security].

  * Dropped support for PostgreSQL 9.6.

  * Added support for limiting max WAL size:

    * [`pgroonga_wal_applier` module][pgroonga-wal-applier]

    * [`pgroonga_wal_applier.naptime` parameter][pgroonga-wal-applier-naptime]

    * [`pgroonga.max_wal_size` parameter][max-wal-size]

  * Added support for crash safe:

    * [Crash safe][crash-safe]

    * [`pgroonga_crash_safer` module][pgroonga-crash-safer]

    * [`pgroonga_crash_safer.flush_naptime` parameter][pgroonga-crash-safer-flush-naptime]

    * [`pgroonga_crash_safer.log_level` parameter][pgroonga-crash-safer-log-level]

    * [`pgroonga_crash_safer.log_path` parameter][pgroonga-crash-safer-log-path]

    * [`pgroonga.enable_crash_safe` parameter][enable-crash-safe]

## 2.3.2: 2021-10-04 {#version-2-3-2}

### 改良

  * Added support for parallel scan.

  * Added support for parallel scan against declarative partitioning.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga-custom-index-flags]]
    Added `index_flags_mapping` option that can be used to customize
    index flags for each indexed target.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga-custom-normalizer]]
    Added support for `${table:INDEX_NAME}` substitution in `normalizers_mapping`
    option.

  * Added support for PostgreSQL 14.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 21.04.

### 修正

  * [[`pgroonga_highlight_html` function][highlight-html]]
    Fixed a bug that a lexicon may not update when we recreate the lexicon.

## 2.3.1: 2021-08-05 {#version-2-3-1}

PGroonga requires Groonga 11.0.5 since this version.

### 改良

  * [[Ubuntu][ubuntu]] Added packages for PostgreSQL 11 packages
    provided by PostgreSQL Global Developer Group.
    [GitHub#184][Reported by Tim Abbott]

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga-custom-normalizer]]
    Added `normalizers` option that can be used to customize
    normalizers. `normalizer` option is deprecated.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga-custom-normalizer]]
    Added `normalizers_mapping` option that can be used to customize
    normalizer for each indexed target.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga-custom-normalizer]]
    Added support for `${table:INDEX_NAME}` substitution in normalizer
    name.

  * [[`pgroonga_result_to_recordset` function][result-to-recordset]]
    Added support for term indexed column.

  * [[`pgroonga_result_to_jsonb_objects` function][result-to-jsonb-objects]]
    Added support for term indexed column.

  * [[Ubuntu][ubuntu]] Dropped support for Ubuntu 20.10.

  * [[Windows][windows]] Upgraded bundled Groonga to 11.0.5.

### 感謝

  * Tim Abbott

## 2.3.0: 2021-05-14 {#version-2-3-0}

### 改良

  * [[Debian][debian]] Added support for Debian GNU/Linux bullseye.

  * [[Windows][windows]] Upgraded bundled Groonga to 11.0.2.

  * [[`pgroonga_result_to_recordset` function][result-to-recordset]] Added.

  * [[`pgroonga_result_to_jsonb_objects` function][result-to-jsonb-objects]]
    Added.

### 修正

  * Fixed a bug that `NULL` `jsonb` data with partial index may not
    return records of `NULL` value. [GitHub#181][Reported by Artem]

### 感謝

  * Artem

## 2.2.9: 2021-04-04 {#version-2-2-9}

### 改良

  * [[Debian][debian]] Dropped support for Debian GNU/Linux buster i386.

  * [[Debian][debian]] Added support for arm64.

  * [[Windows][windows]] Upgraded bundled Groonga to 11.0.1.

  * Avoided `COUNT(*)` with large value.
    [GitHub:clear-code/redmine_full_text_search#96][Reported by ryouma-nagare]

### 感謝

  * ryouma-nagare

## 2.2.8: 2020-12-27 {#version-2-2-8}

### 改良

  * [[Ubuntu][ubuntu]], [[Debian][debian]] Added packages for
    PostgreSQL packages provided by PostgreSQL Global Developer Group.

  * [[Debian][debian]] Dropped support for Debian GNU/Linux stretch.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 20.10.

  * [[CentOS][centos]] Dropped support for CentOS 6.

  * [[`pgroonga.force_match_escalation` parameter][force-match-escalation]]
    Added. [GitHub#157][Reported by Hung Nguyen V.]

  * Similar search functions: Increased cost to ensure using index
    scan. [GitHub#163][Reported by oyhan]

  * [[Windows][windows]] Upgraded bundled Groonga to 10.1.0

  * [[`pgroonga_match_positions_byte` function][match-positions-byte]]
    Added support for custom normalizer.

  * [[`pgroonga_match_positions_character` function][match-positions-character]]
    Added support for custom normalizer.

### 修正

  * [[`pgroonga_wal_truncate` function][wal-truncate]] Fixed a bug
    that calling this after large update is failed. This bug was
    introduced in 2.2.6. [GitHub#150][Reported by BiscuitsColonel]

### 感謝

  * Hung Nguyen V.

  * oyhan

  * BiscuitsColonel

## 2.2.7: 2020-11-10 {#version-2-2-7}

### 改良

  * Provided the packages for PostgreSQL 13.

  * [[Windows][windows]] Upgraded bundled Groonga to 10.0.8

  * Added support for using system xxHash by HAVE_XXHASH

### 修正

  * Fixed a bug that PGroonga might crash when PostgreSQL wrote WAL.

  * [[Ubuntu][ubuntu]], [[Debian][debian]] Fixed a bug that WAL
    support was disabled. [GitHub#144][Reported by DeoLeung and
    zyp-rgb]

### 感謝

  * Zhanzhao (Deo) Liang

  * zyp-rgb

## 2.2.6: 2020-07-01 {#version-2-2-6}

NOTE: If you have PGroonga index for `jsonb`, you need to reindex all
your PGroonga indexes for `jsonb` after you upgrade to this
version. This version has a fix for `jsonb`.

### 改良

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 20.04.

  * [[Ubuntu][ubuntu]] Dropped support for Ubuntu 16.04.

  * Added support for PostgreSQL 13.

  * Dropped support for PostgreSQL 9.5.

  * Added support for Postgres-XL.
    [GitHub#140][Reported by nateekarn-e]

  * [[Windows][windows]] Upgraded bundled Groonga to 10.0.4.

  * Suppressed assertions reported by debug build PostgreSQL.
    [GitHub#135][Reported by Malt]

  * [[`pgroonga_index_name` function][index-column-name]] Added.

### 修正

  * [`jsonb`] Fixed a bug that wrong paths are generated for nested
    objects/array. You need to reindex all PGroonga indexes for
    `jsonb` to apply this fix after you upgrade to PGroonga 2.2.6.
    [GitHub#137][Reported by Zhanzhao (Deo) Liang]

### 感謝

  * Malt

  * Zhanzhao (Deo) Liang

  * nateekarn-e

## 2.2.5: 2020-03-12 {#version-2-2-5}

### 修正

  * Fixed a bug that failed update to version 2.2.4.

  * [`jsonb`] Added a workaround for `SELECT COUNT(*)`.

## 2.2.4: 2020-03-12 {#version-2-2-4}

### 修正

  * [[Debian][debian]] Fixed wrong PostgreSQL package name.

  * [[Ubuntu][ubuntu]] Fixed wrong PostgreSQL package name.
    [GitHub#128][Reported by Volo Zyko] [Reported by punchagan]

### 感謝

  * Volo Zyko

  * punchagan

## 2.2.3: 2020-03-11 {#version-2-2-3}

### 改良

  * Added support for `CREATE TABLE`, `CREATE INDEX` and `TRUNCATE` in
    the same transaction.
    [GitHub#123][Reported by Alex Rudenko]

  * Reduced the number of estimated size when too much estimated case.

  * Increased operator cost to 300 from 200.

  * [`jsonb`] Added support for `SELECT COUNT(*)`.

### 修正

  * Fixed a bug that PGroonga occurred error on sequential search
    when we set PGroonga's index with libgroonga 10.0.0 or later.

### 感謝

  * Alex Rudenko

## 2.2.2: 2019-11-14 {#version-2-2-2}

### 改良

  * Added support for PostgreSQL 12.

  * Dropped support for PostgreSQL 9.4.

  * Dropped support for Greenplum.

  * [[Windows][windows]] Upgraded bundled Groonga to 9.0.9.

  * Upgrade bundled xxHash to 0.7.2 from 0.6.2.

  * [[Debian][debian]] Added support for Debian GNU/Linux buster.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 19.10.

  * [[Ubuntu][ubuntu]] Dropped support for Ubuntu 18.10.

  * [[CentOS][centos]] Added support for CentOS 8 but WAL isn't enabled.

  * Removed needless copyright holders.

### 修正

  * Fix a build failure on CentOS 6.

## 2.2.1: 2019-07-19 {#version-2-2-1}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 9.0.4.

  * [[`&~|` operator][regular-expression-in-v2]] Added.

  * [[`!&^|` operator][not-prefix-search-in-v2]] Added.

  * Added support for [`@>` operator][contain-array] to the following
    operator classes.

    * [`pgroonga_text_array_term_search_ops_v2` operator class][text-array-term-search-ops-v2]

    * [`pgroonga_varchar_array_term_search_ops_v2` operator class][varchar-array-term-search-ops-v2]

  * [[`pgroonga_query_expand` function][query-expand]] Added support
    for synonyms only data.

### 修正

  * Fix a bug that index only scan is used for nullable column.

## 2.2.0: 2019-06-05 {#version-2-2-0}

### 改良

  * Added support for Groonga 9.0.3.

  * [[Windows][windows]] Upgraded bundled Groonga to 9.0.3.

  * Added operator class for `int4[]`. Normally, this isn't
    useful. It's useful only when you want to access `int4[]` data by
    [`pgroonga_command` function][command].

## 2.1.9: 2019-05-08 {#version-2-1-9}

### 改良

  * Added support for Groonga 9.0.2.

  * [[Windows][windows]] Upgraded bundled Groonga to 9.0.2.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 18.10.

  * [[Ubuntu][ubuntu]] Added support for Ubuntu 19.04.

  * [[Ubuntu][ubuntu]] Dropped support for Ubuntu 14.04.

## 2.1.8: 2019-01-11 {#version-2-1-8}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.1.0.

  * [[`pgroonga_database`][pgroonga-database]]: Added. It provides
    functions that manage PGroonga database. For now,
    [`pgroonga_database_remove` function][database-remove] is only
    provided.

## 2.1.7: 2018-12-25 {#version-2-1-7}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.9.

  * Added support for PostgreSQL 11.

  * [[`pgroonga_tokenize` function][tokenize]] Added a new function
    that tokenizes the given text.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]]
    Added support for token filter options.

  * [[`pgroonga_normalize` function][normalize]] Added support for
    normalizer options.

  * [[`pgroonga_vacuum` function][vacuum]] Added a new function that
    removes garbage in Groonga explicitly.

### 修正

  * Fixed a crash bug on error in `SELECT`.

  * Fixed a bug that needless records in `IndexStatuses` internal
    Groonga table on `VACUUM`.
    [Gitter#5c10aad7e4787d16e3833ffe][Reported by kwata]

  * Fixed a bug that wrong ctid may be returned in `SELECT`.
    [GitHub#89][Reported by Daisuke Ando]

  * [[`pgroonga_escape` function][escape]] Fixed a bug that
    `pgroonga_escape(float4)` returns wrong result.

### 感謝

  * kwata

  * Daisuke Ando

## 2.1.6: 2018-10-18 {#version-2-1-6}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.7.

  * Reduces memory usage on multiple sub-selects.

  * Reduces memory usage on index only scan.
    [groonga-dev,04684][Reported by Kawakami]

### 修正

  * Fixed a bug that streaming replication doesn't work.
    [GitHub#84][Reported by tongsama]

### 感謝

  * tongsama

  * Kawakami

## 2.1.4: 2018-09-18 {#version-2-1-4}

### 改良

  * Use resource release mechanism to release internal data in scan.
    [GitHub#82][Reported by dodaisuke]

### 感謝

  * dodaisuke

## 2.1.3: 2018-09-11 {#version-2-1-3}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.6.

  * Added debug logs.

  * Added a workaround for error by `SELECT FOR UPDATE NOWAIT`.
    It's a PostgreSQL problem.
    [GitHub#80][Reported by dodaisuke]

  * [`&@~` operator][query-v2] Added valid index check.

  * Improved PGroonga index detection for PGroonga < 9.6.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]]
    Added `query_allow_column` option to use `column:...` syntax in
    `&@~`.

### 修正

  * Fixed a crash bug that is occurred when executing `&@~` by
    sequential search with multiple indexes.

### 感謝

  * dodaisuke

## 2.1.2: 2018-08-23 {#version-2-1-2}

### 改良

  * Added support for PostgreSQL 11.

  * [[`pgroonga_score` function][score]] Added missing error checks.

  * Added more debug logs on insert and delete.

### 修正

  * [[`pgroonga_score` function][score]] Fixed a bug that score is 0 when
    HOT redirection is occurred.

## 2.1.1: 2018-08-08 {#version-2-1-1}

### 修正

  * Fixed packages.

## 2.1.0: 2018-08-08 {#version-2-1-0}

### 改良

  * Improved cost estimation.

  * [[Travis CI][travis-ci]] Added support for WAL with `PGROONGA_MASTER=yes`.
    [GitHub#71][Reported by Jason Truesdell]

  * Added support for closing unused files after recreating indexes.
    [GitHub#72][Reported by Jason Truesdell]

  * Added support for index only scan availability check for vector
    column.

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.5.

  * Required Groonga 8.0.5 or later.

  * [[`pgroonga_score` function][score]] Added debug logs.

  * [[Debian][debian]] Dropped Debian GNU/Linux Jessie support.

  * [[Ubuntu][ubuntu]] Dropped Ubuntu 17.10 support.

### 修正

  * [WAL] Fixed a bug that WAL may be broken when multiple updates are
    occurred at once.
    [GitHub#70][Reported by Eiji Ito]

### 感謝

  * Jason Truesdell

  * Eiji Ito

## 2.0.9: 2018-07-04 {#version-2-0-9}

### 修正

  * Fixed a bug that sequential full text search against array data uses wrong configuration.

## 2.0.8: 2018-07-03 {#version-2-0-8}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.4.

  * Improved index cost estimation.

## 2.0.7: 2018-06-07 {#version-2-0-7}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.3.

  * Changed to require Groonga 8.0.3 or later.

  * Added index options support on sequential scan in the following operators:

    * [`&@` operator][match-v2]

    * [`&@~` operator][query-v2]

    * [`` &` `` operator][script-v2]

  * [[`pgroonga_highlight_html` function][highlight-html]] Added support for index based highlight.

  * Increased sequential scan cost of full text search related operators. They aren't so lightweight.

### 修正

  * Fixed a bug in 2.0.5 to 2.0.6 upgrade SQL.

  * Fixed a bug that `text[] &@~` has different behavior between index scan and sequential scan.

## 2.0.6: 2018-05-14 {#version-2-0-6}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.2.

  * Changed to require Groonga 8.0.2 or later.

  * Added scorer support in the following operators:

    * [`&@` operator][match-v2]

    * [`&@~` operator][query-v2]

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]] Added tokenizer options support.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]] Added normalizer options support.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]] Added new options.

    * `lexicon_type`

  * [[Ubuntu][ubuntu]] Added Ubuntu 18.04 (Bionic Beaver) support.

  * [[Ubuntu][ubuntu]] Dropped Ubuntu 17.04 (Zesty Zapus) support.

  * [[Debian][debian]] Added package for PostgreSQL 10 on Debian GNU/Linux Strecth.

### 修正

  * Fixed a bug that wrong search result may be returned when `ARRAY` has one or more `NULL`.
    [GitHub#64][Reported by peter-schmitz]

  * Fixed a bug that `timestamp (without time zone)` value is stored with long offset.

    * You need to recreate PGroonga indexes that use `timestamp (without time zone)` after you upgrade PGroonga.

### 感謝

  * peter-schmitz

## 2.0.5: 2018-04-04 {#version-2-0-5}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.1.

### 修正

  * Fixed a bug that large index update may fail with WAL related error after [[`pgroonga_wal_truncate` function][wal-truncate]] is used.

  * Fixed required Groonga version. PGroonga will always depend on the latest Groonga to prevent this problem.

## 2.0.4: 2018-03-22 {#version-2-0-4}

### 改良

  * [[`pgroonga_score` function][score]] Improved performance.

    * `pgroonga_score(tableoid, ctid)` version is faster than existing `pgroonga_score(record)` version.

  * Added parallel query support.
    [GitHub#59][Reported by tedypranolo]

  * Added summer time support.

  * Added weight support in the following operators:

    * [`&@` operator][match-v2]

    * [`&@~` operator][query-v2]

### 感謝

  * tedypranolo

## 2.0.3: 2018-03-08 {#version-2-0-3}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 8.0.0.

  * Improved performance for sub `SELECT`.
    [GitHub#55][Reported by tedypranolo]

  * Improved `text[]` load performance.
    [groonga-dev,04533][Reported by Toshio Uchiyama]

  * [[`pgroonga_jsonb_full_text_search_ops_v2` operator class][jsonb-full-text-search-ops-v2]] Added.

  * [[`CREATE INDEX USING PGroonga`][create-index-using-pgroonga]] Added new options.

    * `full_text_search_normalizer`

    * `regexp_search_normalizer`

    * `prefix_search_normalizer`

  * Made query parsing loose. No syntax error is occurred.
    [GitHub:zulip/zulip#8457][Reported by burek967]

  * [[`pgroonga_wal_apply` function][wal-apply]] Added.

  * [[`pgroonga_wal_truncate` function][wal-truncate]] Added.

  * [[`pgroonga_set_writable` function][set-writable]] Added.

  * [[`pgroonga_is_writable` function][is-writable]] Added.

  * Added vector column comparison support.

    * It requires Groonga 8.0.1.

  * [[`pgroonga.libgroonga_version` parameter][libgroonga-version]] Added.

  * [WAL] Added record deletion on `VACUUM`.

  * Changed location to store `ctid` to source table key from a column.

    * It requires Groonga 8.0.1.

    * It doesn't break backward compatibility. Only newly created indexes uses this style. Old style indexes are still supported.

  * [[`pgroonga_normalize` function][normalize]] Added.
    [GitHub#13][Patch by Fujimoto Seiji]

### 修正

  * Fixed a bug that `timestamp (without time zone)` value is stored as local time.

    * You need to recreate PGroonga indexes that use `timestamp (without time zone)` after you upgrade PGroonga.

  * Fixed a bug that `jsonb` WAL was broken since 2.0.2.

  * Fixed a bug that wrong table may be removed on `VACUUM`.

  * [[`pgroonga_text_array_full_text_search_ops_v2` operator class][text-array-full-text-search-ops-v2]] Fixed a bug that it may return wrong result.

    * You need to recreate PGroonga indexes that use [`pgroonga_text_array_full_text_search_ops_v2` operator class][text-array-full-text-search-ops-v2] after you upgrade PGroonga.

  * [[`pgroonga_varchar_full_text_search_ops_v2` operator class][varchar-full-text-search-ops-v2]] Fixed a bug that needless 4KiB check is done.
    [Reported by Rising Sun]

### 感謝

  * tedypranolo

  * Toshio Uchiyama

  * Rising Sun

  * Fujimoto Seiji

## 2.0.2: 2017-10-10 {#version-2-0-2}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 7.0.7.

  * [[Ubuntu][ubuntu]] Added Ubuntu 17.10 (Artful Aardvark) support.

  * Added `INTEGER_COLUMN = ANY(ARRAY[]::integer[])` support.
    [GitHub#53][Reported by tedypranolo]

  * [[`pgroonga_query_expand` function][query-expand]] Added `text` type for synonym column.

  * Improved index search estimation with `IMMUTABLE` or `STABLE` function call.

  * Added missing empty array check for the following functions:

    * [`pgroonga_snippet_html` function][snippet-html]

    * [`pgroonga_highlight_html` function][highlight-html]

    * [`pgroonga_command` function][command]

  * Added PostgreSQL 10 packages.

### 修正

  * Fixed build error on Windows.

  * Fixed a bug that creating index may be removed by `VACUUM` including `AUTO VACUUM`.

### 感謝

  * tedypranolo

## 2.0.1: 2017-08-17 {#version-2-0-1}

### 修正

  * Fixed upgrading failure on PostgreSQL 9.5 or earlier.

## 2.0.0: 2017-08-17 {#version-2-0-0}

This is the second major release! It's upgradable from 1.X! 2.X is backward compatible with 1.X!

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 7.0.5.

  * Added PostgreSQL 10 support.

  * Added logical replication support.

  * Changed to install functions, operators and operator classes to the current schema with `pgroonga_` prefix from `pgroonga` schema without `pgroonga_` prefix. `pgroonga` schema is still used for backward compatibility. But `pgroonga` schema is deprecated.

  * Changed to the default operator classes to `_v2` operator classes.

### 修正

  * Fixed a crash bug when primary key column isn't the first indexed column.
    [GitHub#50][Reported by tedypranolo]

  * Fixed upgrade failure from 1.2.0 on PostgreSQL 9.6 or later.

### 感謝

  * tedypranolo

## 1.2.3: 2017-07-03 {#version-1-2-3}

### 修正

  * [[Ubuntu][ubuntu]] Fixed invalid package.

  * [[Debian][debian]] Supported Debian GNU/Linux Stretch.

## 1.2.2: 2017-07-03 {#version-1-2-2}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 7.0.4.

  * Improved performance against empty array.

  * [[`pgroonga.text_term_search_ops_v2` operator class][text-term-search-ops-v2]] Ignored tokenizer option.

  * Supported `NULL` value for `jsonb` column.
    [groonga-dev,04382][Reported by Hirokazu Matsuo]

  * [[`pgroonga.query_expand` function][query-expand]]: Added

  * [[`pgroonga.text_term_search_ops_v2` operator class][text-term-search-ops-v2]] Supported comparison operators.

  * Stopped to use `?` for operator name:
    [GitHub#45][Reported by YUKI "Piro" Hiroshi]

    * [[`&@~` operator][query-v2]]: Added. Deprecated `&?` operator.

    * [[`&@~|` operator][query-in-v2]]: Added. Deprecated `&?|` operator.

    * [[`&@*` operator][similar-search-v2]]: Added. Deprecated `&~?` operator.

### 感謝

  * Hirokazu Matsuo

  * YUKI "Piro" Hiroshi

## 1.2.1: 2017-06-08 {#version-1-2-1}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 7.0.3.

  * [[`pgroonga.text_full_text_search_ops_v2` operator class][text-full-text-search-ops-v2]] Supported `@@` and `%%` for backward compatibility.

  * [[`pgroonga.text_array_full_text_search_ops_v2` operator class][text-array-full-text-search-ops-v2]] Added.

  * [[`pgroonga.text_array_full_text_search_ops` operator class][text-array-full-text-search-ops]] Added the following v2 operators for forward compatibility:

    * [`&@` operator][match-v2]

    * [`&?` operator][query-v2]

  * [[`pgroonga.varchar_full_text_search_ops_v2` operator class][varchar-full-text-search-ops-v2]] Added.

  * [[`pgroonga.varchar_full_text_search_ops` operator class][varchar-full-text-search-ops]] Added the following v2 operators for forward compatibility:

    * [`&@` operator][match-v2]

    * [`&?` operator][query-v2]

  * [[`pgroonga.text_term_search_ops_v2` operator class][text-term-search-ops-v2]] Added the following operators:

    * [`&^|` operator][prefix-search-in-v2]

    * [`&^~|` operator][prefix-rk-search-in-v2]

  * [[`pgroonga.text_array_term_search_ops_v2` operator class][text-array-term-search-ops-v2]] Added the following operators:

    * [`&^` operator][prefix-search-v2]

    * [`&^~` operator][prefix-rk-search-v2]

  * [[`pgroonga.text_array_term_search_ops_v2` operator class][text-array-term-search-ops-v2]] Added the following operators:

    * [`&^|` operator][prefix-search-in-v2]

    * [`&^~|` operator][prefix-rk-search-in-v2]

  * [[`pgroonga.text_regexp_ops_v2` operator class][text-regexp-ops-v2]] Added.

  * [[`pgroonga.varchar_regexp_ops_v2` operator class][text-regexp-ops-v2]] Added.

  * [[`pgroonga.varchar_array_term_search_ops_v2` operator class][varchar-array-term-search-ops-v2]] Added.

  * [[`pgroonga.varchar_array_ops` operator class][varchar-array-ops]] Added the following v2 operators for forward compatibility:

    * [`&>` operator][contain-term-v2]

  * [[`pgroonga.jsonb_ops_v2` operator class][jsonb-ops-v2]] Added.

  * [[`pgroonga.jsonb_ops` operator class][jsonb-ops]] Added the following v2 operators for forward compatibility:

    * [`` &@ `` operator][match-jsonb-v2]

    * [`` &? `` operator][query-jsonb-v2]

    * [`` &` `` operator][script-jsonb-v2]

  * [[Debian][debian]][[Ubuntu][ubuntu]] Supported log rotation by logrotate.

  * [[`pgroonga.text_regexp_ops` operator class][text-regexp-ops]] Added the following v2 operators for forward compatibility:

    * [`&~` operator][regular-expression-v2]

  * [[`pgroonga.varchar_regexp_ops` operator class][varchar-regexp-ops]] Added the following v2 operators for forward compatibility:

    * [`&~` operator][regular-expression-v2]

  * [[`pgroonga.match_escalation_threshold` parameter][match-escalation-threshold]] Added. [GitHub#37][Reported by ArturFormella]

### 修正

  * Fixed a bug that removed entries may be referenced. [GitHub#36][Reported by peter-schmitz]

### 感謝

  * peter-schmitz

  * ArturFormella

## 1.2.0: 2017-04-29 {#version-1-2-0}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 7.0.2.

  * [[CentOS](../install/centos.html) 6] Supported WAL.

  * Dropped [[CentOS](../install/centos.html) 5] support.

  * [[Ubuntu](../install/ubuntu.html) 17.04] Supported. It supports WAL.

  * [[Replication](../reference/replication.html)] Supported NULL column value.

  * [[`pgroonga.score` function](../reference/functions/pgroonga-score.html)] Improved performance. This improvements makes `pgroonga.score` function 30 times faster. [GitHub#31][Reported by yongxianggao-chanjet]

  * Supported PostgreSQL 9.6.2.

  * Required Groonga 6.1.1 or later.

  * [[`pgroonga_check`][pgroonga-check]] Added. It checks PGroonga database consistency on startup. If PGroonga database is broken, it tries to recover the database.

  * Supported applying WAL on `INSERT`.

  * [[`CREATE INDEX USING pgroonga`][create-index-using-pgroonga] Supported token filters. [GitHub#32][Reported by Tim Bellefleur]

  * [[Windows][windows]] Supported PostgreSQL 9.5.6.

  * [[Windows][windows]] Supported PostgreSQL 9.6.2.

  * Added [`&@` operator](../reference/operators/match-v2.html) to `pgroonga.text_full_text_search_ops` (the current default operator class for `text` type). It means that you can use `&@` operator both with `pgroonga.text_full_text_search_ops` and `pgroonga.text_full_text_search_ops_v2` operator classes. [`%%` operator](../reference/operators/match.html) is deprecated.

  * Added [`&?` operator](../reference/operators/query-v2.html) to `pgroonga.text_full_text_search_ops` (the current default operator class for `text` type). It means that you can use `&?` operator both with `pgroonga.text_full_text_search_ops` and `pgroonga.text_full_text_search_ops_v2` operator classes. [`@@` operator](../reference/operators/query.html) is deprecated.

### 修正

  * [[CentOS](../install/centos.html)] Fixed wrong msgpack library link.

## 1.1.9: 2016-11-30 {#version-1-1-9}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 6.1.1.

  * Reduced memory usage on static index construction. You can use index construction by executing `CREATE INDEX` after inserting data to table.

  * Supported logging backtrace on SEGV. It doesn't work on Windows.

  * Supported Zstandard. If Groonga supports Zstandard, PGroonga uses Zstandard. If Groonga doesn't support Zstandard but supports LZ4, PGroonga uses LZ4. If Groonga doesn't support Zstandard nor LZ4 but supports zlib, PGroonga uses zlib.

  * Added PID to log.

  * Made the following functions optimizable for constant arguments case:

    * [`pgroonga.table_name` function](../reference/functions/pgroonga-table-name.html)

    * [`pgroonga.snippet_html` function](../reference/functions/pgroonga-snippet-html.html)

    * [`pgroonga.highlight_html` function](../reference/functions/pgroonga-highlight-html.html)

    * [`pgroonga.match_positions_byte` function][match-positions-byte]

    * [`pgroonga.match_positions_character` function][match-positions-character]

    * [`pgroonga.query_extract_keywords` function](../reference/functions/pgroonga-query-extract-keywords.html)

  * [[`pgroonga.escape` function](../reference/functions/pgroonga-escape.html)] Added a new function to escape script syntax value.

  * [[`pgroonga.query_escape` function](../reference/functions/pgroonga-query-escape.html)] Added a new function to escape query syntax value.

  * [[`pgroonga.command_escape_escape` function](../reference/functions/pgroonga-query-escape.html)] Added a new function to escape Groonga command argument value.

  * [[`pgroonga.table_name` function](../reference/functions/pgroonga-table-name.html)] Changed return type to `text` from `cstring`.

  * [[`pgroonga.command` function](../reference/functions/pgroonga-command.html)] Added arguments array style. The style is recommended for preventing Groonga command injection.

  * [[`pgroonga.query_log_path` parameter](../reference/parameters/query-log-path.html)] Added a new parameter to control path of query log.

### 修正

  * [[`pgroonga_tuple_is_alive` Groonga function](../reference/groonga-functions/pgroonga-tuple-is-alive.html)] Fixed a bug that it may always return `false`.

## 1.1.8: 2016-11-09 {#version-1-1-8}

### 改良

  * Added startup log with PGroonga version.

  * Supported index only scan availability check for 8KiB over column (TOAST-ed column).

  * Changed to use zlib compression as fallback for text column when LZ4 isn't available.

  * [[CentOS](../install/centos.html) 7] Supported WAL. It requires EPEL.

  * [[`pgroonga_tuple_is_alive` Groonga function](../reference/groonga-functions/pgroonga-tuple-is-alive.html)] Added a new Groonga function to remove invalid tuples. It can be used with [`pgroonga.command` function](../reference/functions/pgroonga-command.html).

## 1.1.7: 2016-11-03 {#version-1-1-7}

### 修正

  * Fixed build error with PostgreSQL 9.4 or earlier.

  * [[Ubuntu](../install/ubuntu.html)] Supported Yakkety Yak (16.10).

## 1.1.6: 2016-11-03 {#version-1-1-6}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 6.1.0.

  * [experimental][WAL] Supported WAL. WAL support requires PostgreSQL 9.6 or later and [MessagePack](http://msgpack.org/). WAL support means that you can use PostgreSQL's [stream replication feature]({{ site.postgresql_doc_base_url.en }}/warm-standby.html) but doesn't mean that PGroonga is crash safe. If PostgreSQL crashes while updating PGroonga data, PGroonga data may be broken. See also [replication](../reference/replication.html) and [`pgroonga.enable_wal` parameter](../reference/parameters/enable-wal.html).

  * Upgraded required Groonga version to 6.0.7 or later.

  * Supported [tablespace]({{ site.postgresql_doc_base_url.en }}/manage-ag-tablespaces.html).

  * Disabled index only scan automatically when there is one or more long records.

  * [[Ubuntu](../install.ubuntu.htmp)] Dropped Wily Werewolf (15.10) support.

### 修正

  * Fixed a bug that living PGroonga indexes are removed on `VACUUM` when PGroonga index is created at non default tablespace. [GitHub#27][Reported by pavelpopovgmail]

### 感謝

  * pavelpopovgmail

## 1.1.5: 2016-10-22 {#version-1-1-5}

### 改良

  * [[Windows][windows]] Provided PostgreSQL 9.5 package again.

### 修正

  * [`&?>` operator](../reference/operators/query-contain-v2.html) Fixed a bug that it may return `true` even if it's not matched.

  * [`&@>` operator](../reference/operators/query-contain-v2.html) Fixed a bug that it may return `true` even if it's not matched.

  * [`pgroonga.score` function](../reference/functions/pgroonga-score.html) Fixed a memory leak. [groonga-dev,04154][Reported by Takahashi]

### 感謝

  * Takahashi

## 1.1.4: 2016-10-08 {#version-1-1-4}

### 改良

  * [[Windows][windows]] Upgraded target PostgreSQL to 9.6.0.

  * [[CentOS](../install/centos.html)] Supported PostgreSQL 9.6.0.

### 修正

  * Fixed a bug that living records may be removed from index unexpectedly when you `UPDATE` or `DELETE` one or more records. [GitHub#23][Reported by yongxianggao-chanjet]

### 感謝

  * yongxianggao-chanjet

## 1.1.3: 2016-09-29 {#version-1-1-3}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.9.

  * Supported `Windows-1252` encoding.

### 修正

  * Fixed a bug that [`pgroonga.flush`](../reference/functions/pgroonga-flush.html) function doesn't work against JSONB.

  * Fixed a bug that searching against JSONB may return wrong result.

  * [[Windows][windows]] Fixed a bug that [`pgroonga.flush`](../reference/functions/pgroonga-flush.html) isn't found on `CREATE EXTENSION pgroonga`. [Gitter:groonga/ja?at=57e1f1cfc8af41d45f31d2b2][Reported by Truong Dinh Anh Duy]

  * [[Windows][windows]] Fixed a bug that `SELECT` may be crashed.

### 感謝

  * Truong Dinh Anh Duy

## 1.1.2: 2016-09-07 {#version-1-1-2}

### 改良

  * Supported `IN` by integer. [GitHub#21][Reported by yongxianggao-chanjet]

### 修正

  * Fixed a bug that PGroonga doesn't work with PostgreSQL 9.3. [GitHub#22][Reported by Tim Abbott]

### 感謝

  * yongxianggao-chanjet

  * Tim Abbott

## 1.1.1: 2016-08-31 {#version-1-1-1}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.8.

  * ヒット件数の見積に対応しました。これにより性能が向上します。

  * バンドルしているxxHashを0.6.2にアップデートしました。

  * Added [`pgroonga.match_positions_character`][match-positions-character] function that returns match positions in character.

  * メモリー上にバッファーされている変更を書き出す[`pgroonga.flush`](../reference/functions/pgroonga-flush.html)関数を追加しました。

### 修正

  * バックグラウンドワーカーが使われているときにクラッシュする問題を修正しました。[GitHub#17][svsoolさんが報告]

  * ビットマップヒープスキャン実行時に不必要なrecheckが走ることがある問題を修正しました。

### 感謝

  * svsoolさん

## 1.1.0: 2016-06-06 {#version-1-1-0}

### 改良

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.4.

## 1.0.9: 2016-06-02 {#version-1-0-9}

### 改良

  * Supported PostgreSQL 9.6beta1.

  * [`pgroonga.text_array_term_search_ops_v2`] Supported prefix search against `text[]` by [`&^>`](../reference/operators/prefix-search-contain-v2.html).

  * [`pgroonga.text_array_term_search_ops_v2`] Supported prefix RK search against `text[]` by [`&^~>`](../reference/operators/prefix-rk-search-contain-v2.html).

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.3.

## 1.0.8: 2016-05-21 {#version-1-0-8}

### 改良

  * [[Windows][windows]] Upgraded base PostgreSQL to 9.5.3 from 9.5.2

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.2.

### 修正

  * Fixed a bug that [`pgroonga.match_positions_byte`][match-positions-byte] function returns wrong positions when text has 17 or more keywords. [Reported by 张建春]

### 感謝

  * 张建春

## 1.0.7: 2016-04-24 {#version-1-0-7}

### 改良

  * [Ubuntu] Supported Xenial Xerus (16.04 LTS).

  * Added [`pgroonga.highlight_html`](../reference/functions/pgroonga-highlight-html.html) function that highlight the specified keywords in the specified text.

  * Added [`pgroonga.match_positions_byte`][match-positions-byte] function that returns match positions of the specified keywords in the specified text. The unit of position is byte.

  * Added [`pgroonga.query_extract_keywords`](../reference/functions/pgroonga-query-extract-keywords.html) function that returns keywords from the specified query.

## 1.0.6: 2016-04-15 {#version-1-0-6}

### 改良

  * [[Windows][windows]] Added version information to DLL. [groonga-dev,03962] [Suggested by Naoki Takami]

  * [`pgroonga.text_full_text_search_ops_v2`] Supported similar search by [`&~?`][similar-search-v2].

  * [`pgroonga.text_term_search_ops_v2`] Supported prefix search by [`&^`][prefix-search-v2].

  * [`pgroonga.text_term_search_ops_v2`] Supported [prefix RK search](http://groonga.org/docs/reference/operations/prefix_rk_search.html) by [`&^~`][prefix-rk-search-v2].

  * [[Windows][windows]] Changed Visual Studio version to 2013 from 2015. Because PostgreSQL binary uses 2013.

  * [[Windows][windows]] Upgraded base PostgreSQL to 9.5.2 from 9.5.1

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.1.

### 感謝

  * Naoki Takami

## 1.0.5: 2016-03-01 {#version-1-0-5}

### 修正

  * Added missing update SQL files.

## 1.0.4: 2016-03-01 {#version-1-0-4}

### 修正

  * [[Windows][windows]] Added a missing symbol export.

## 1.0.3: 2016-02-29 {#version-1-0-3}

### 改良

  * Supported multibyte column name in UTF-8.

  * [`pgroonga.text_full_text_search_ops_v2`] Added `` &` `` operator that accepts [script syntax](http://groonga.org/docs/reference/grn_expr/script_syntax.html) as condition.

  * [[Windows][windows]] Enabled LZ4.

  * [[Windows][windows]] Upgraded base PostgreSQL to 9.5.1 from 9.5.0.

  * [[Windows][windows]] Upgraded bundled Groonga to 6.0.0 from 5.1.2.

### 修正

  * Added missing update SQL. [groonga-dev,03950] [Reported by Naoki Takami]

### 感謝

  * Naoki Takami

## 1.0.2: 2016-02-09 {#version-1-0-2}

### 改良

  * Required Groonga 5.1.2 or later.

  * [[Windows][windows]] Upgraded base PostgreSQL to 9.5.0 from 9.4.5.

  * [[Windows][windows]] Upgraded bundled Groonga to 5.1.2.

  * [[Windows][windows]] Enabled mruby.

  * [RPM] Supported PostgreSQL 9.5.

  * [`jsonb`] Supported sequential scan.

  * Added `pgroonga.text_full_text_search_ops_v2` operator class. It's an experimental operator class. It may break backward compatibility but includes new features.

    Here are supported operators:

    * `LIKE`

    * `ILIKE`

    * `&@`: It's equal to `%%` in `pgroonga.text_full_text_search`.

    * `&?`: It's equal to `@@` in `pgroonga.text_full_text_search`.

    * `&@>`: It returns true when one of the right hand side texts returns true by `&@`.

    * `&?>`: It returns true when one of the right hand side texts returns true by `&?`.

  * Support composite primary key.

### 修正

  * Fixed a bug that valid tables and columns are removed by `VACUUM` or `ANALYZE`. It's caused after you use `REINDEX`. [groonga-dev,03850] [Reported by Naoki Takami]

### 感謝

  * Naoki Takami

## 1.0.1: 2015-12-29 {#version-1-0-1}

### 改良

  * Accepted `none` as none value for tokenizer and normalizer. [groonga-dev,03664] [Reported by Naoki Takami]

  * Supported `CREATE DATABASE TABLESPACE`. [Suggested by Hiroyuki Sato]

### 修正

  * Fixed a bug that sequential scan doesn't work for regular expression search.  [Reported by Hiroyuki Sato]

### 感謝

  * Naoki Takami

  * Hiroyuki Sato

## 1.0.0: 2015-10-29 {#version-1-0-0}

It's the first major release!!!

You need to run `DROP EXTENSION pgroonga CASCADE`, upgrade PGroonga binary, run `CREATE EXTENSION pgroonga` and create indexes again to upgrade to 1.0.0 from older versions.

### 改良

  * Propagated double initialization on failing to open database. [groonga-dev,03528] [Reported by Naoki Takami]

  * Supported index only scan.

  * Supported regular expression search by `@~`. [groonga-dev,03563] [Reported by Hiroaki Tachikawa]

  * [[Windows][windows]] Bundled MeCab.

  * Made `LIKE` with index outputs `LIKE` with sequential scan compatible outputs. It's implemented by using recheck feature provided by PostgreSQL. It means that `LIKE` is slower than `%%` operator and `@@` operator.

  * Supported `ILIKE` with index.

### 感謝

  * Naoki Takami

  * Hiroaki Tachikawa

## 0.9.0: 2015-09-29 {#version-0-9-0}

You can update to 0.9.0 from 0.8.0 by override install and executing the following SQL:

```sql
ALTER EXTENSION pgroonga UPDATE;
```

You don't need to re-create `pgroonga` indexes.

### 改良

  * Supported `jsonb`. You can use `@>` operator like GIN index for `jsonb`. `@>` operator works like GIN index for `jsonb`. It's compatible. You can also use `@@` operator. It's PGroonga original operator. It's more flexible.

## 0.8.0: 2015-09-01

You can update to 0.8.0 from 0.7.0 by override install. You don't need to re-create `pgroonga` indexes.

### 改良

  * Reduced needless loop on `VACUUM`.
  * Reduced temporary memory usage.
  * `pgroonga.log_path`: Added a variable that changes path for Groonga log.
  * incompatible: Changed the path for Groonga log to the database directory by default. You can change it by `pgroonga.log_path`.
  * `pgroonga.log_type`: Added a variable that changes how to log.
  * Supported `TRUNCATE`-ed table. [GitHub#1] [Reported by Hiroki Nakamura]
  * `pgroonga.snippet_html()`: Added a function that generates snippet HTML. [groonga-dev,03398] [Reported by Hiroki Nakamura]
  * Supported Ubuntu 14.04 LTS (Trusty Tahr). [Suggested by Yokoda Toshiaki]
  * `pgroonga.lock_timeout`: Added a variable that changes the number of lock retries. [groonga-dev,03419] [Suggested by Naoki Takami]

### 感謝

  * Hiroki Nakamura
  * Yokoda Toshiaki
  * Naoki Takami

## 0.7.0: 2015-07-10

You can update to 0.6.0 from 0.5.0 by override install. You don't need to re-create `pgroonga` indexes.

### 改良

  * incompatible: Changed to use Groonga's default logger. Messages for PGroonga is logged to `pgroonga.log` in database directory instead of PostgreSQL's log path.
  * `pgroonga.log_level`: Added a variable that changes log level.

### 修正

  * Fixed a bug that lexicon tables for dropped indexes aren't removed on `VACUUM`.

## 0.6.0: 2015-05-29

You can update to 0.6.0 from 0.5.0 by override install. You don't need to re-create `pgroonga` indexes.

### 改良

  * `pgroonga.score()`: Supported HOT update on PostgreSQL 9.3.
  * Supported log messages from Groonga.
  * Stopped to try opening Groonga database when Groonga database path doesn't exist.
  * Supported Debian GNU/Linux Jessie.

### 修正

  * Fixed a bug that large block number in ctid is overflowed.

## 0.5.0: 2015-04-29

You can't upgrade to 0.5.0 from 0.4.0 without re-creating `pgroonga` index. You need to re-install PGroonga:

```sql
DROP EXTENSION pgroonga CASCADE;
CREATE EXTENSION pgroonga;
-- Create your pgroonga indexes again.
```

### 改良

  * `pgroonga.score()`: Supported HOT update.
  * Supported Ubuntu 15.04 Vivid Vervet.
  * Supported Windows.

### 変更

  * `pgroonga.score()`: Required primary key.

## 0.4.0: 2015-03-29

You can't upgrade to 0.4.0 from 0.3.0 without re-creating `pgroonga` index. You need to re-install PGroonga:

```sql
DROP EXTENSION pgroonga CASCADE;
CREATE EXTENSION pgroonga;
-- Create your pgroonga indexes again.
```

### 改良

  * Supported `column LIKE '%keyword'` as a short cut of `column @@ 'keyword'`.
  * Supported range search with multi-column index.
  * Added PGroonga setup script on Travis CI. Add the following line to `install` section in your `.travis.yml`:

        curl --silent --location https://github.com/pgroonga/pgroonga/raw/master/data/travis/setup.sh | sh

  * Added `pgroonga.table_name()` that returns table name in Groonga.
  * Added `pgroonga.command()` that executes Groonga command line.
  * Added `pgroonga.score()` that returns search score in Groonga.
  * Supported `timestamp` type.
  * Supported `timestamp with time zone` type.
  * Supported `varchar[]` type.
  * Supported full-text search for `text[]` type.
  * Supported full-text search by index and other search by index in one `SELECT`.
  * Added Yum repositories for CentOS 5 and 6.

### 変更

  * Dropped `text == text` search by index. Use 4096 bytes or smaller `varchar` instead.
  * Dropped PostgreSQL 9.2 support.

## 0.3.0: 2015-02-09

You can't upgrade to 0.3.0 from 0.2.0 without re-creating `pgroonga` index. You need to re-install PGroonga:

```sql
DROP EXTENSION pgroonga CASCADE;
CREATE EXTENSION pgroonga;
-- Create your pgroonga indexes again.
```

### 改良

  * Supported encoding
  * Supported customizing tokenizer and normalizer by `WITH` such as:

    ```sql
    CREATE INDEX pgroonga_index
              ON table
           USING pgroonga (column)
            WITH (tokenizer='TokenMecab',
                  normalizer='NormalizerAuto');
    ```

  * Reduced needless locks.
  * Supported column compression by LZ4.
  * Supported non full-text search index such as text, numbers and timestamp.

### 変更

  * Changed database file base name to `pgrn` from `grn`.

## 0.2.0: 2015-01-29

The first release!!!

[centos]:../install/centos.html
[almalinux]:../install/almalinux.html
[amazon-linux]:../install/amazon-linux.html
[debian]:../install/debian.html
[ubuntu]:../install/ubuntu.html
[windows]:../install/windows.html
[source]:../install/source.html

[create-index-using-pgroonga]:../reference/create-index-using-pgroonga.html
[create-index-using-pgroonga-custom-normalizer]:../reference/create-index-using-pgroonga.html#custom-normalizer
[create-index-using-pgroonga-custom-index-flags]:../reference/create-index-using-pgroonga.html#custom-index-flags
[create-index-using-pgroonga-semantic-search]:../reference/create-index-using-pgroonga.html#semantic-search

[text-regexp-ops]:../reference/#text-regexp-ops
[text-array-full-text-search-ops]:../reference/#text-array-full-text-search-ops
[varchar-full-text-search-ops]:../reference/#varchar-full-text-search-ops
[varchar-regexp-ops]:../reference/#varchar-regexp-ops
[varchar-array-ops]:../reference/#varchar-array-ops
[jsonb-ops]:../reference/#jsonb-ops

[text-full-text-search-ops-v2]:../reference/#text-full-text-search-ops-v2
[text-term-search-ops-v2]:../reference/#text-term-search-ops-v2
[text-regexp-ops-v2]:../reference/#text-regexp-ops-v2
[text-array-full-text-search-ops-v2]:../reference/#text-array-full-text-search-ops-v2
[text-array-term-search-ops-v2]:../reference/#text-array-term-search-ops-v2
[text-array-regexp-ops-v2]:../reference/#text-array-regexp-ops-v2
[varchar-full-text-search-ops-v2]:../reference/#varchar-full-text-search-ops-v2
[varchar-regexp-ops-v2]:../reference/#varchar-regexp-ops-v2
[varchar-array-term-search-ops-v2]:../reference/#varchar-array-term-search-ops-v2
[jsonb-ops-v2]:../reference/#jsonb-ops-v2
[jsonb-full-text-search-ops-v2]:../reference/#jsonb-full-text-search-ops-v2

[contain-array]:../reference/operators/contain-array.html
[contain-term-v2]:../reference/operators/contain-term-v2.html
[equal-query-v2]:../reference/operators/equal-query-v2.html
[exact-match-search]:../reference/operators/exact-match-search.html
[match-jsonb-v2]:../reference/operators/match-jsonb-v2.html
[match-v2]:../reference/operators/match-v2.html
[not-prefix-search-in-v2]:../reference/operators/not-prefix-search-in-v2.html
[prefix-rk-search-in-v2]:../reference/operators/prefix-rk-search-in-v2.html
[prefix-rk-search-v2]:../reference/operators/prefix-rk-search-v2.html
[prefix-search-in-v2]:../reference/operators/prefix-search-in-v2.html
[prefix-search-v2]:../reference/operators/prefix-search-v2.html
[query-in-v2]:../reference/operators/query-in-v2.html
[query-jsonb-v2]:../reference/operators/query-jsonb-v2.html
[query-v2]:../reference/operators/query-v2.html
[regular-expression-in-v2]:../reference/operators/regular-expression-in-v2.html
[regular-expression-v2]:../reference/operators/regular-expression-v2.html
[script-jsonb-v2]:../reference/operators/script-jsonb-v2.html
[script-v2]:../reference/operators/script-v2.html
[similar-search-v2]:../reference/operators/similar-search-v2.html
[semantic-search-v2]:../reference/operators/semantic-search-v2.html
[semantic-distance-v2]:../reference/operators/semantic-distance-v2.html

[command]:../reference/functions/pgroonga-command.html
[database-remove]:../reference/functions/pgroonga-database-remove.html
[escape]:../reference/functions/pgroonga-escape.html
[highlight-html]:../reference/functions/pgroonga-highlight-html.html
[index-column-name]:../reference/functions/pgroonga-index-column-name.html
[is-writable]:../reference/functions/pgroonga-is-writable.html
[language-model-vectorize]:../reference/functions/pgroonga-language-model-vectorize.html
[list-broken-indexes]:../reference/functions/pgroonga-list-broken-indexes.html
[list-lagged-indexes]:../reference/functions/pgroonga-list-lagged-indexes.html
[primary-maintainer]:../reference/commands/pgroonga-primary-maintainer.html
[generate-primary-maintainer-service]:../reference/commands/pgroonga-generate-primary-maintainer-service.html
[generate-primary-maintainer-timer]:../reference/commands/pgroonga-generate-primary-maintainer-timer.html
[match-positions-byte]:../reference/functions/pgroonga-match-positions-byte.html
[match-positions-character]:../reference/functions/pgroonga-match-positions-character.html
[normalize]:../reference/functions/pgroonga-normalize.html
[query-expand]:../reference/functions/pgroonga-query-expand.html
[query-extract-keywords]:../reference/functions/pgroonga-query-extract-keywords.html
[result-to-jsonb-objects]:../reference/functions/pgroonga-result-to-jsonb-objects.html
[result-to-recordset]:../reference/functions/pgroonga-result-to-recordset.html
[score]:../reference/functions/pgroonga-score.html
[set-writable]:../reference/functions/pgroonga-set-writable.html
[snippet-html]:../reference/functions/pgroonga-snippet-html.html
[tokenize]:../reference/functions/pgroonga-tokenize.html
[vacuum]:../reference/functions/pgroonga-vacuum.html
[wal-apply]:../reference/functions/pgroonga-wal-aplly.html
[wal-set-applied-position]:../reference/functions/pgroonga-wal-set-applied-position.html
[wal-status]:../reference/functions/pgroonga-wal-status.html
[wal-truncate]:../reference/functions/pgroonga-wal-truncate.html

[enable-crash-safe]:../reference/parameters/enable-crash-safe.html
[enable-trace-log]:../reference/parameters/enable-trace-log.html
[force-match-escalation]:../reference/parameters/force-match-escalation.html
[libgroonga-version]:../reference/parameters/libgroonga-version.html
[match-escalation-threshold]:../reference/parameters/match-escalation-threshold.html
[max-wal-size]:../reference/parameters/max-wal-size.html

[pgroonga-crash-safer-flush-naptime]:../reference/parameters/pgroonga-crash-safer-flush-naptime.html
[pgroonga-crash-safer-log-level]:../reference/parameters/pgroonga-crash-safer-log-level.html
[pgroonga-crash-safer-log-path]:../reference/parameters/pgroonga-crash-safer-log-path.html
[pgroonga-crash-safer-max-recovery-threads]:../reference/parameters/pgroonga-crash-safer-max-recovery-threads.html

[log-rotate-threshold-size]:../reference/parameters/log-rotate-threshold-size.html
[query-log-rotate-threshold-size]:../reference/parameters/query-log-rotate-threshold-size.html

[pgroonga-standby-maintainer-max-parallel-wal-appliers-per-db]:../reference/parameters/pgroonga-standby-maintainer-max-parallel-wal-appliers-per-db.html

[pgroonga-wal-applier-naptime]:../reference/parameters/pgroonga-wal-applier-naptime.html

[pgroonga-check]:../reference/modules/pgroonga-check.html
[pgroonga-crash-safer]:../reference/modules/pgroonga-crash-safer.html
[pgroonga-database]:../reference/modules/pgroonga-database.html
[pgroonga-wal-applier]:../reference/modules/pgroonga-wal-applier.html
[pgroonga-standby-maintainer]:../reference/modules/pgroonga-standby-maintainer.html
[pgroonga-wal-resource-manager]:../reference/modules/pgroonga-wal-resource-manager.html

[streaming-replication]:../reference/streaming-replication.html

[travis-ci]:../how-to/travis-ci.html

[tuning]:../how-to/tuning.html

[postgresql-row-level-security]:{{ site.postgresql_doc_base_url.ja }}/ddl-rowsecurity.html

[crash-safe]:../reference/crash-safe.html

[gh-90]:https://github.com/pgroonga/pgroonga/issues/90
[gh-117]:https://github.com/pgroonga/pgroonga/issues/117
[gh-291]:https://github.com/pgroonga/pgroonga/issues/291
[gh-308]:https://github.com/pgroonga/pgroonga/issues/308
[gh-317]:https://github.com/pgroonga/pgroonga/issues/308
[gh-331]:https://github.com/pgroonga/pgroonga/issues/331
[gh-336]:https://github.com/pgroonga/pgroonga/issues/336
[gh-346]:https://github.com/pgroonga/pgroonga/issues/346
