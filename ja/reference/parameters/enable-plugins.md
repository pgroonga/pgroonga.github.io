---
title: "pgroonga.enable_pluginsパラメーター"
upper_level: ../
---

# `pgroonga.enable_plugins`パラメーター

4.1.1で追加。

## 概要

`pgroonga.enable_plugins`パラメーターは[インデックスの`plugins`オプション][create-index-using-pgroonga-custom-plugins]を使えるかどうかを制御します。

プラグインは任意のコードを実行できます。マルチテナントのサービスなど、スーパーユーザーではないユーザーにPGroongaを提供する場合は、このパラメーターを`off`にするとよいでしょう。

後方互換性のため、デフォルト値は`on`です。

このパラメーターが`off`の場合、`CREATE INDEX ... WITH (plugins = '...')`と`ALTER INDEX ... SET (plugins = '...')`はエラーになります。インデックスの`plugins`オプションを使っている既存のインデックスはそのまま動き、`REINDEX`で再構築することもできます。

このパラメーターを変更できるのはスーパーユーザーだけです。

このパラメーターは[`pgroonga_command`関数][pgroonga-command]によるプラグインの登録は制限しないことに注意してください。これについては[セキュリティ][pgroonga-command-security]を参照してください。

## 構文

SQLの場合：

```sql
SET pgroonga.enable_plugins = boolean;
```

`postgresql.conf`の場合：

```text
pgroonga.enable_plugins = boolean
```

`boolean`は真偽値です。真偽値には`on`、`off`、`true`、`false`、`yes`、`no`のようなリテラルがあります。

## 使い方

インデックスの`plugins`オプションを無効にする設定例です。

```text
pgroonga.enable_plugins = off
```

`postgresql.conf`を編集する代わりに`ALTER SYSTEM`を使うこともできます。

```sql
ALTER SYSTEM SET pgroonga.enable_plugins = off;
SELECT pg_reload_conf();
```

## 参考

  * [インデックスの`plugins`オプション][create-index-using-pgroonga-custom-plugins]

  * [`pgroonga_command`関数][pgroonga-command]

[create-index-using-pgroonga-custom-plugins]:../create-index-using-pgroonga.html#custom-plugins

[pgroonga-command]:../functions/pgroonga-command.html

[pgroonga-command-security]:../functions/pgroonga-command.html#security
