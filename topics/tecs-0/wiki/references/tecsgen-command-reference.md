---
title: "tecsgenコマンドリファレンス"
slug: tecsgen-command-reference
category: references
summary: "tecsgenコマンドの全オプション一覧。CDLファイルからCインタフェースコードを生成するRuby製ツール。"
tags: [tecs, tecsgen, command, reference, cli, options]
confidence: high
volatility: cold
verified: 2026-05-18
created: 2026-05-18
updated: 2026-05-18
aliases: [tecsgen, tecsgenオプション]
sources: [raw/articles/2026-05-17-tecs-spec-chap4-implementation-model.md]
---

# tecsgenコマンドリファレンス

CDLファイルからC言語インタフェースコードを生成するRuby製ツール。

## 基本構文

```
tecsgen [OPTION] CDL-File
```

## オプション一覧

| オプション | 説明 |
|-----------|------|
| `-D def` | `import_C` 時のプリプロセッサ define |
| `-I path` | `import_C` 時のインクルードパス |
| `-R` | RAM初期化コード生成（`INITILIZE_TECSGEN()` の呼出しが必要） |
| `-U` | 最適化無効（全最適化をオフ） |
| `-c cpp_cmd` | Cプリプロセッサコマンド指定（デフォルト: `gcc -E -DTECS`） |
| `-d` | ドライラン（文法チェックのみ。コード生成なし） |
| `-g dir` | 出力ディレクトリ指定（デフォルト: `gen/`） |
| `-i` | 全セルタイプを `idx_is_id` として扱う |
| `-r` | RAM onlyコード生成 |
| `-s` | パースツリー表示 |
| `-t` | ジェネレータデバッグ出力 |
| `-u` | 全セルで一意なIDを割付け |
| `-v` | verbose出力（最適化情報等） |

## verbose出力メッセージ

`-v` 指定時に出力される情報:

```
SYMBOL: only prototype, unused and undefined cell
load 'PLUGIN.rb'
new through THROUGH_CMD
CPP: cpp_cmd
optimizing celltype: CELLTYPE
optimizing port: CALL_PORT
cell_unique, VMT_useless & skelton_useless optimize
```

## 環境変数

| 変数 | 説明 |
|------|------|
| `TECS_CPP` | Cプリプロセッサコマンド（`-c` オプションで上書き可） |

## 関連ツール

| ツール | 説明 |
|--------|------|
| `tecsmerge` | テンプレートコードのマージ |
| `tecsflow` | フロー解析 |

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../topics/tecs-overview.md)) — tecsgenを含むツールチェーン全体像
- [[celltype-implementation|セルタイプ実装モデル]] ([セルタイプ実装モデル](../topics/celltype-implementation.md)) — tecsgenが生成するコードの構造
- [[cdl-language-spec|CDL言語仕様]] ([CDL言語仕様](../concepts/cdl-language-spec.md)) — tecsgenへの入力言語

## Sources

- [TECS仕様書 第4章：アプリケーション実装モデル](../../raw/articles/2026-05-17-tecs-spec-chap4-implementation-model.md)
