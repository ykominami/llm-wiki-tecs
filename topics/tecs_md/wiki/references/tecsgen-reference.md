---
title: "tecsgen コマンドリファレンス"
summary: "TECSジェネレータ tecsgenのコマンドラインリファレンス。全オプション（-D/-G/-I/-L/-R/-g/-k/-r など）、出力ファイル一覧、環境変数（TECSPATH/TECS_CPP）、終了ステータス。"
tags: [tecs, tecsgen, generator, cli, reference, command-line]
category: reference
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# tecsgen コマンドリファレンス

## 名前

`tecsgen` — TECS ジェネレータ

TECS CDL に基づいて記述されたコンポーネント記述ファイルを入力とし、インタフェースコードを生成するツールです。ソース: TECS Documentation Chapter 14 (tecscmd-tecsgen)。

## 使用方法

```
tecsgen [OPTION...] CDL-File
```

## オプション一覧

| オプション | 説明 |
|-----------|------|
| `-D def` | Cプリプロセッサへのマクロ定義。複数指定可 |
| `-G path` | コード生成するリージョンを限定。`-G`を繰り返すことで複数指定可能 |
| `-I path` | `import`/`import_C`のサーチパス兼Cプリプロセッサのincludeパス。複数指定可 |
| `-L path` | Rubyライブラリパス（`generator/tecslib`へのパスが必要） |
| `-R` | RAM初期化コード生成。RAM領域を未初期化変数として出力し、`INITIALZE_TECS()`で初期化 |
| `-U` | 最適化を無効化 |
| `-c cpp_cmd` | Cプリプロセッサコマンド指定（デフォルト: `gcc -E -D TECSGEN`） |
| `-d` | ドライラン（コード生成なし、文法チェックのみ） |
| `-f` | 出力を強制上書き（デフォルト: 変更があったファイルのみ更新） |
| `-g dir` | 出力ディレクトリ指定（デフォルト: `./gen`） |
| `-i` | 全セルタイプで`idx_is_id`指定子を適用 |
| `-k code` | 文字コード指定（`euc`/`sjis`/`none`/`utf8`、デフォルト: `euc`） |
| `-r` | RAMのみで動作するコード生成 |
| `-s` | パースツリーを表示（デバッグ用） |
| `-t` | tecsgenデバッグモード（パーストークン逐次表示） |
| `-u` | ユニークID: 全セルで異なるIDを割当 |
| `-v` | 詳細表示 |
| `-y` | パーサーデバッグモード |
| `--no-banner` | バナー非表示 |
| `--version` | バージョン表示 |
| `--generate-all-template` | 全セルタイプのテンプレートを生成 |
| `--generate-no-template` | テンプレートを生成しない |
| `--no-default-import-path` | デフォルトの`$TECSPATH`サーチパスを除外 |
| `--c-suffix=c` | 生成Cソースファイルのサフィックス変更 |
| `--h-suffix=h` | 生成Cヘッダファイルのサフィックス変更 |

## 出力ファイル一覧

| ファイル | 説明 |
|---------|------|
| `gen/global_tecsgen.h` | グローバルヘッダ（`INITIALZE_TECS()`マクロ含む） |
| `gen/CELLTYPE_tecsgen.h` | セルタイプヘッダ（マクロ・型定義） |
| `gen/CELLTYPE_tecsgen.c` | セルCB定義・初期値 |
| `gen/CELLTYPE_factory.h` | ファクトリ出力ヘッダ |
| `gen/SIGNATURE_tecsgen.h` | シグニチャヘッダ |
| `gen/CELLTYPE_templ.c` | セルタイプコードテンプレート |
| `gen/CELLTYPE_inline_templ.h` | インライン受け口関数テンプレート |
| `gen/Makefile.templ` | Makefileテンプレート |
| `gen/Makefile.tecsgen` | tecsgen用Makefile |
| `gen/Makefile.depend` | 依存関係Makefile |
| `gen/tecsgen.cfg` | ファクトリ出力（OS設定ファイル） |

## 環境変数

| 変数 | 説明 |
|------|------|
| `TECSPATH` | tecsgen/tecsの所在ディレクトリへのパス |
| `TECS_CPP` | Cプリプロセッサコマンド（`-c`オプションと同等） |
| `LANG` | 言語・文字コード決定に使用 |
| `TECSGEN_LANG` | tecsgen専用の言語・文字コード指定 |
| `TECSGEN_FILE_LANG` | ファイル文字コードのみに影響する指定 |

## 終了ステータス

| コード | 意味 |
|--------|------|
| 0 | 正常終了 |
| 1 | エラー（CDL文法エラー、ファイル読み書き失敗等） |

## 注意事項

- TECSコンポーネントを呼び出す前に `INITIALZE_TECS()` を呼ぶこと（V1.3以降）
- V1.3以降でexerb版はサポート終了

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECSコンポーネントシステム全体像
- [[implementation-reference|実装モデルリファレンス]] ([実装モデルリファレンス](../topics/implementation-reference.md)) — tecsgen生成コードの仕様
- [[plugin-reference|プラグインリファレンス]] ([プラグインリファレンス](plugin-reference.md)) — tecsgenプラグイン一覧
- [[tecsmerge-reference|tecsmerge コマンドリファレンス]] ([tecsmerge-reference](tecsmerge-reference.md)) — テンプレートマージャー
- [[tecsflow-reference|tecsflow コマンドリファレンス]] ([tecsflow-reference](tecsflow-reference.md)) — 呼出しフロー解析ツール
