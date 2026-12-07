---
title: pgroonga_command関数
upper_level: ../
---

# `pgroonga_command`関数

## 概要

`pgroonga_command`関数は[Groongaのコマンド](http://groonga.org/ja/docs/reference/command.html)を実行して`text`型の値として結果を返します。

## 構文

この関数の構文は次の通りです。

```text
text pgroonga_command(command)
```

`command`は`text`型の値です。`pgroonga_command`は`command`をGroongaのコマンドとして実行します。

この関数にはもうひとつ構文があります。これは1.1.9以降で使えます。

```text
text pgroonga_command(name,
                      ARRAY[argument_name1, argument_value1,
                            argument_name2, argument_value2,
                            ...])
```

2つめの構文を推奨します。理由は引数の値を自動でエスケープするからです。これによりシンタックスエラーとGroongaコマンドインジェクションを防げます。

`name`は`text`型の値です。実行するコマンド名です。

`argument_name`は`text`型の値です。引数名です。この後に対応する引数の値が続きます。

`argument_value`は`text`型の値です。直前にした引数名に対応する値です。

`pgroonga_command`は`name`と`argument_name`と`argument_value`からGroongaコマンドを作り、そのGroongaコマンドを実行します。

Groongaのコマンドは結果をJSONとして返します。`pgroonga_command`はJSONを`text`型の値として返します。結果を`json`型か`jsonb`型にキャストすると[PostgreSQLが提供するJSON関数・演算]({{ site.postgresql_doc_base_url.ja }}/functions-json.html)を使うことができます。

## 使い方

サンプルスキーマとデータは次の通りです。

```sql
CREATE TABLE memos (
  content text
);

CREATE INDEX pgroonga_memos_index
          ON memos
       USING pgroonga (content);

INSERT INTO memos VALUES ('PGroonga (PostgreSQL+Groonga) is great!');
```

以下は[`status` Groongaコマンド](http://groonga.org/ja/docs/reference/commands/status.html)の実行例です。このコマンドには引数はありません。

```sql
SELECT jsonb_pretty(pgroonga_command('status')::jsonb);
--               jsonb_pretty               
-- -----------------------------------------
--  [                                      +
--      [                                  +
--          0,                             +
--          1480484730.607103,             +
--          0.0001363754272460938          +
--      ],                                 +
--      {                                  +
--          "uptime": 859,                 +
--          "version": "6.1.0-53-g460b5c9",+
--          "n_queries": 6,                +
--          "starttime": 1480483871,       +
--          "start_time": 1480483871,      +
--          "alloc_count": 14034,          +
--          "cache_hit_rate": 0.0,         +
--          "command_version": 1,          +
--          "max_command_version": 3,      +
--          "default_command_version": 1   +
--      }                                  +
--  ]
-- (1 row)
```

以下は挿入したデータを検索する例です。検索には[`select` Groongaコマンド](http://groonga.org/ja/docs/reference/commands/select.html)を使います。[`pgroonga_table_name`関数](pgroonga-table-name.html)を使ってPGroongaのインデックス名をGroongaのテーブル名に変換する必要があります。

```sql
SELECT jsonb_pretty(
  pgroonga_command(
    'select ' ||
    '--table ' || pgroonga_table_name('pgroonga_memos_index')
  )::jsonb
);
--                         jsonb_pretty                        
-- ------------------------------------------------------------
--  [                                                         +
--      [                                                     +
--          0,                                                +
--          1480484984.533947,                                +
--          0.0005786418914794922                             +
--      ],                                                    +
--      [                                                     +
--          [                                                 +
--              [                                             +
--                  1                                         +
--              ],                                            +
--              [                                             +
--                  [                                         +
--                      "_id",                                +
--                      "UInt32"                              +
--                  ],                                        +
--                  [                                         +
--                      "content",                            +
--                      "LongText"                            +
--                  ],                                        +
--                  [                                         +
--                      "ctid",                               +
--                      "UInt64"                              +
--                  ]                                         +
--              ],                                            +
--              [                                             +
--                  1,                                        +
--                  "PGroonga (PostgreSQL+Groonga) is great!",+
--                  1                                         +
--              ]                                             +
--          ]                                                 +
--      ]                                                     +
--  ]
-- (1 row)
```

以下は「PostgreSQL」と「Groonga」を含むレコードを検索する例です。「PostgreSQL Groonga」を1つの引数値として扱うためにダブルクォート（またはシングルクォート）で囲む必要がある点に注意してください。

```sql
SELECT jsonb_pretty(
  pgroonga_command(
    'select ' ||
    '--table ' || pgroonga_table_name('pgroonga_memos_index') || ' ' ||
    '--match_columns content ' ||
    '--query "PostgreSQL Groonga"'
  )::jsonb
);
--                         jsonb_pretty                        
-- ------------------------------------------------------------
--  [                                                         +
--      [                                                     +
--          0,                                                +
--          1480485153.923481,                                +
--          0.002448797225952148                              +
--      ],                                                    +
--      [                                                     +
--          [                                                 +
--              [                                             +
--                  1                                         +
--              ],                                            +
--              [                                             +
--                  [                                         +
--                      "_id",                                +
--                      "UInt32"                              +
--                  ],                                        +
--                  [                                         +
--                      "content",                            +
--                      "LongText"                            +
--                  ],                                        +
--                  [                                         +
--                      "ctid",                               +
--                      "UInt64"                              +
--                  ]                                         +
--              ],                                            +
--              [                                             +
--                  1,                                        +
--                  "PGroonga (PostgreSQL+Groonga) is great!",+
--                  1                                         +
--              ]                                             +
--          ]                                                 +
--      ]                                                     +
--  ]
-- (1 row)
```

引数を配列で指定するスタイルと使うと、ダブルクォートで囲むことについて気にする必要がなくなります。

```sql
SELECT jsonb_pretty(
  pgroonga_command(
    'select',
    ARRAY[
      'table', pgroonga_table_name('pgroonga_memos_index'),
      'match_columns', 'content',
      'query', 'PostgreSQL Groonga'
    ]
  )::jsonb
);
--                         jsonb_pretty                        
-- ------------------------------------------------------------
--  [                                                         +
--      [                                                     +
--          0,                                                +
--          1480485246.841189,                                +
--          0.00008869171142578125                            +
--      ],                                                    +
--      [                                                     +
--          [                                                 +
--              [                                             +
--                  1                                         +
--              ],                                            +
--              [                                             +
--                  [                                         +
--                      "_id",                                +
--                      "UInt32"                              +
--                  ],                                        +
--                  [                                         +
--                      "content",                            +
--                      "LongText"                            +
--                  ],                                        +
--                  [                                         +
--                      "ctid",                               +
--                      "UInt64"                              +
--                  ]                                         +
--              ],                                            +
--              [                                             +
--                  1,                                        +
--                  "PGroonga (PostgreSQL+Groonga) is great!",+
--                  1                                         +
--              ]                                             +
--          ]                                                 +
--      ]                                                     +
--  ]
-- (1 row)
```

## Groongaの`select`コマンドに関する注意事項 {#attention}

[Groongaの`select`コマンド](http://groonga.org/ja/docs/reference/commands/select.html)を使うとき、不正なタプルについて注意する必要があります。

詳細は[`pgroonga_tuple_is_alive` Groonga関数](../groonga-functions/pgroonga-tuple-is-alive.html)を参照してください。

## セキュリティ {#security}

デフォルトではすべてのユーザーが`pgroonga_command`関数を実行できます。Groongaのコマンドは検索以外のこともできます。たとえば、任意のコードを実行できるプラグインを登録できます。

マルチテナントのサービスなど、スーパーユーザーではないユーザーにPGroongaを提供する場合は、`PUBLIC`から`pgroonga_command`関数の`EXECUTE`権限を取り消してください。PGroongaをインストールしたデータベースごとに実行する必要があります。

```sql
REVOKE EXECUTE ON FUNCTION pgroonga_command(text) FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION pgroonga_command(text, text[]) FROM PUBLIC;
```

信頼できるロールには実行を許可できます。

```sql
GRANT EXECUTE ON FUNCTION pgroonga_command(text) TO trusted_role;
GRANT EXECUTE ON FUNCTION pgroonga_command(text, text[]) TO trusted_role;
```

`pgroonga_command`関数の`EXECUTE`権限がなくても、PGroongaのインデックスやほかのPGroongaの関数は使えます。

インデックスの`plugins`オプションを無効にする方法は[`pgroonga.enable_plugins`パラメーター][enable-plugins]も参照してください。

## 参考

  * [チュートリアルにある例](../../tutorial/#groonga)

  * [`pgroonga_table_name`関数][table-name]

  * [`pgroonga_tuple_is_alive` Groonga関数][tuple-is-alive]

[table-name]:pgroonga-table-name.html

[tuple-is-alive]:../groonga-functions/pgroonga-tuple-is-alive.html

[enable-plugins]:../parameters/enable-plugins.html
