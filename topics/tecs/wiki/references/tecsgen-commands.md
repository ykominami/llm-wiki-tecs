---
title: "tecsgen / tecsmerge / tecsflow コマンドリファレンス"
category: references
tags: [tecs, tecsgen, tecsmerge, tecsflow, cli, command, code-generation, merge, flow-analysis, options]
summary: "TECS ツールチェーン3コマンドの完全リファレンス。tecsgen（全18オプション・出力ファイル・環境変数）、tecsmerge（マージキーワード詳細・制限事項）、tecsflow（Makefile例・3パート出力形式）。"
confidence: high
volatility: cold
verified: 2026-05-28
created: 2026-05-06
updated: 2026-05-28
sources:
  - raw/articles/2026-05-06-tecs-command-reference.md
  - raw/articles/2026-05-28-tecsgen-command-detail.md
  - raw/articles/2026-05-28-tecsmerge-command-detail.md
  - raw/articles/2026-05-28-tecsflow-command-detail.md
---

# tecsgen / tecsmerge / tecsflow コマンドリファレンス

TECS ツールチェーンは3コマンドで構成される:

```
CDL 作成 → tecsgen → tecsmerge → C コンパイル → (tecsflow)
```

---

## tecsgen

CDL ファイルを読み込み、セルタイプ実装用 C コードを生成する。

### 書式

```
tecsgen [OPTION] CDL-File
ruby [PATHtoTECSGEN]/tecsgen.rb CDL-File
```

### オプション

#### ファイル処理

| オプション | デフォルト | 説明 |
|---|---|---|
| `-g, --gen=dir` | `gen` | 生成ディレクトリ指定 |
| `-f, --force-overwrite` | — | 出力ファイルを強制上書き |

#### C プリプロセッサ

| オプション | 説明 |
|---|---|
| `-c, --cpp=cpp_cmd` | C プリプロセッサコマンド指定 |
| `-D, --define=def` | マクロ定義（複数指定可） |
| `-I, --import-path=path` | インクルードパス指定（複数指定可） |
| `-L, --library-path=path` | Ruby ライブラリパス指定 |

#### コード生成

| オプション | 説明 |
|---|---|
| `-R, --RAM-initializer` | RAM 初期化コード生成 |
| `-r, --ram` | RAM のみで動作するコード生成 |
| `-G, --generate-region=path` | コード生成リージョン限定 |
| `-U, --unoptimize` | 最適化を無効化 |

#### テンプレート生成制御

| オプション | 説明 |
|---|---|
| `--generate-all-template` | セルなし・再利用 celltype を含む全テンプレートを生成 |
| `--generate-no-template` | テンプレート非生成（`--generate-all-template` より優先） |

#### デバッグ・診断

| オプション | 説明 |
|---|---|
| `-d, --dryrun` | 文法チェックのみ（コード生成なし） |
| `-v, --verbose` | 詳細情報（未定義セル / ロードプラグイン / CPP コマンド等）を出力 |
| `-s, --show-tree` | パースツリー表示 |
| `-t, --generator-debug` | トークン逐次表示。内部エラー時スタックトレース表示 |
| `-y, --yydebug` | パーサーデバッグ（`bnf-deb.tab.rb` 使用） |
| `--no-banner` | バナー非表示 |
| `--version` | バージョン表示 |

#### 識別子・サフィックス

| オプション | 説明 |
|---|---|
| `-i, --idx_is_id` | 全 celltype に `idx_is_id` 指定子を適用 |
| `-u, --unique-id` | 全セルで異なる ID を割付（デフォルトは celltype ごとに 1 から） |
| `--c-suffix=c` | 生成 C ソースのサフィックス変更（C++ 用は `cc` / `cpp`） |
| `--h-suffix=h` | 生成 C ヘッダのサフィックス変更（factory ヘッダ名に注意） |

### 出力ファイル

| ファイル | 説明 |
|---|---|
| `global_tecsgen.h` | グローバルヘッダ（const マクロ等） |
| `CELLTYPE_tecsgen.h` / `.c` | セルタイプヘッダ・実装コード |
| `CELLTYPE_factory.h` | ファクトリ宣言 |
| `SIGNATURE_tecsgen.h` | シグニチャ宣言 |
| `CELLTYPE_templ.c` | tecsmerge 用テンプレート |
| `CELLTYPE_inline_templ.h` | インライン関数テンプレート |
| `Makefile.templ` / `.tecsgen` / `.depend` | ビルド支援 Makefile |
| `tecsgen.rbdmp` | tecsflow 用中間ダンプ（V1.7.0 以降） |

### 終了ステータス: 0 = 正常、1 = エラー（警告はエラーにならない）

### 環境変数

| 変数 | 説明 |
|---|---|
| `TECSPATH` | `tecsgen/tecs` ディレクトリパス。V1.2.1.4 以降は自動推定（exerb 版除く）。import/import_C のサーチパスに追加 |
| `TECS_CPP` | C プリプロセッサコマンド（`-c` オプションと同等） |
| `LANG`, `TECSGEN_LANG`, `TECSGEN_FILE_LANG` | 言語・文字コード決定に影響（優先度: codepage → LANG → TECSGEN_LANG → -k オプション） |
| `RUBYLIB` | Ruby ライブラリパス（`-L` オプションと同等） |

有効言語: `C`, `en_US`, `ja_JP` / 有効文字コード: `utf8`, `sjis`, `eucJP`, `iso8859-1`

---

## tecsmerge

tecsgen 生成テンプレートから初版コードを生成、または既存実装コードにマージする。

### 書式

```
tecsmerge [OPTION] gen_dir src_dir
tecsmerge [OPTION] template_templ.c [...] src_dir
```

### オプション

| オプション | 説明 |
|---|---|
| `-e, --exist-only` | 既存ファイルのみを対象（誤コピー防止） |
| `-p, --port=name` | ポート名指定（置換時は `old:new` 形式） |
| `-f, --func=old:new` | 関数名置換（`-p` で先にポート名指定必須） |
| `-s, --show_change_set` | 名前変更結果を表示 |
| `-o, --old-mode` | 従来互換モード |

### マージキーワード

テンプレートファイル内のコメント形式マーカーで囲まれた領域がマージ対象:

```c
/* #[<PREAMBLE>]#
 * #[</PREAMBLE>]#

/* #[<ENTRY_PORT>]# entry_port_name
   #[</ENTRY_PORT>]#

/* #[<ENTRY_FUNC>]# entry_function_name
{

/* #[<POSTAMBLE>]#
 * #[</POSTAMBLE>]#
```

- `ENTRY_FUNC` の終端マーカーは `{`（関数ヘッダ変更時に置換）
- キーワードの出現順は検査される
- マージ後もキーワードは保持される。既存コードの変更部分のみ更新
- 非受け口関数は `POSTAMBLE` の後、または PREAMBLE と最初の ENTRY_PORT の間に記述する
- `POSTAMBLE` は V1.0.0.7 以降の出力に存在

### 制限事項

- セルタイプに受け口を追加した場合・シグニチャに関数が追加された場合に使用する想定。毎回の `tecsgen` 後に実行する用途ではない
- `src_dir` に他ディレクトリのセルタイプコードがある場合、誤ってコピーされる可能性あり → `-e` で防止
- リネーム機能はコメント部のみ（関数ヘッダ等のコメント外は変更しない）
- `Makefile.templ` はマージ対象外
- 1バイト文字を前提（EUC/SJIS/UTF-8 本文は問題なし）

### 終了ステータス: 0 = 正常、1 = エラー（キーワード不整合 / ファイル読み込み失敗）

---

## tecsflow

アクティブセルの呼口関数を起点とする関数単位の呼出しフローを解析する（V1.7.0 追加）。

### 書式

```
tecsflow [-g gen_dir]
```

### オプション

| オプション | デフォルト | 説明 |
|---|---|---|
| `-g, --gen=dir` | `gen` | 生成ディレクトリ指定 |

### 入力ファイル

| ファイル | 生成元 |
|---------|-------|
| `gen/tecsgen.rbdmp` | tecsgen 自動生成（V1.7.0 以降） |
| `gen/tcflow.rbdmp` | tcflow（C フロー解析ツール）実行で生成 |

### Makefile 記述例

```makefile
TECS_TARGET = tecs
GEN_DIR     = gen
tecsflow : $(GEN_DIR)/tecsgen.rbdmp tcflow
	tecsflow -g $(GEN_DIR)

$(GEN_DIR)/tecsgen.rbdmp : $(TECS_TARGET)

$(GEN_DIR)/tcflow.rbdmp : $(CELLTYPE_SRCS) $(PLUGIN_CELLTYPE_SRCS)
	tcflow -g $(GEN_DIR) -c '$(CC) -E -DTECSFLOW $(CFLAGS) -I ./' $^
```

### 出力形式（3パート）

```
# (1) アクティブセルを起点とするフロー
[active cell] ::AVR_CyclicAVR (path 46)
    ciBody.main => AVR_AVRBody.eiCyclicBody.main (gen/tmp_tAVRBody.c 482)
          nxt_avr_updateBody: printed

# (2) 未使用の受け口関数
--- unreferenced entry functions ---
[unreferenced entry function] ::ASPKernel.eKernel.sleep (path 56)
    slp_tsk: [Function Out of TECS, not defined]

# (3) 未使用の非受け口関数
--- unreferenced C functions ---
[Function Out of TECS, unreferenced] at91sam7s_putc (path 667)
```

> **注意**: tcflow は gcc 拡張機能への対応が不十分なため、文法エラーが発生しても `tcflow.rbdmp` は生成される。エラー発生ファイルの関数が未定義扱いになる場合は `-DTECSGEN` を追加すると改善することがある。

---

## 典型的なビルドフロー

```bash
# 1. CDL を処理して C コードを生成
tecsgen -g gen/ myapp.cdl

# 2. テンプレートをセルタイプ実装にマージ
tecsmerge -e gen/ src/

# 3. C コンパイル（通常の make / cmake）
make

# 4. （オプション）フロー解析
tecsflow -g gen/
```

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — tecsgen が読み込む CDL の構文
- [[cdl-naming-conventions]] ([CDL 命名規則](references/cdl-naming-conventions.md)) — シグニチャ/セルタイプ/セルの接頭文字・グローバル名生成規則
- [[implementation-model]] ([実装モデル](concepts/implementation-model.md)) — tecsmerge がマージするセルタイプコードの記述方法
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS 全体の概要
