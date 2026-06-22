---
title: "TECS コマンドリファレンス（tecsgen / tecsmerge / tecsflow）"
source: "https://tecs-docs.readthedocs.io/ja/latest/tecs/CMDref.html"
type: articles
ingested: 2026-05-06
tags: [tecs, tecsgen, tecsmerge, tecsflow, cli, command, code-generation, merge, flow-analysis]
summary: "TECS ツール群の3コマンドリファレンス。tecsgen（CDL → Cコード生成）・tecsmerge（テンプレートマージャー）・tecsflow（アクティブセル呼出しフロー解析）のオプション・書式・終了ステータスを網羅。"
---

# TECS コマンドリファレンス

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/CMDref.html

3コマンドで構成されるツールチェーン：

1. **tecsgen** — CDL ファイルを読み込み、セルタイプ実装用 C コードを生成する
2. **tecsmerge** — tecsgen 生成テンプレートと既存実装コードをマージする
3. **tecsflow** — アクティブセルの呼口関数を起点とした呼出しフローを解析する

---

## 1. tecsgen

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/tecsgen.html

### コマンド書式

```
tecsgen [OPTION] CDL-File
```

または Ruby スクリプト直接実行:

```
ruby [PATHtoTECSGEN]/tecsgen.rb CDL-File
```

### オプション一覧

#### ファイル処理

| オプション | 説明 |
|---|---|
| `-g, --gen=dir` | 生成ディレクトリ指定（デフォルト: `gen`） |
| `-f, --force-overwrite` | 出力ファイルを強制上書き |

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

#### その他

| オプション | 説明 |
|---|---|
| `-d, --dryrun` | 文法チェックのみ（コード生成なし） |
| `-v, --verbose` | 詳細情報出力 |
| `--version` | バージョン表示 |

### 終了ステータス

| 値 | 意味 |
|---|---|
| 0 | 正常終了 |
| 1 | エラー（文法誤り・ファイル操作失敗等） |

---

## 2. tecsmerge

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/tecsmerge.html

### 機能

tecsgen が生成したテンプレートファイルから初版セルタイプコードを生成、または修正版にマージする。対象はセルタイプコードとインラインヘッダ。

### コマンド書式

```
tecsmerge [OPTION] gen_dir src_dir
tecsmerge [OPTION] template_templ.c [template2_templ.c ...] src_dir
```

- `gen_dir` — tecsgen が出力した gen ディレクトリ
- `src_dir` — セルタイプコードの配置先ディレクトリ

### オプション一覧

| オプション | 説明 |
|---|---|
| `-e, --exist-only` | マージ対象ファイルが既存時のみ実行（誤ったコピーを防止） |
| `-p, --port=name` | ポート名指定。置換時は `old:new` 形式 |
| `-f, --func=old:new` | 関数名置換（`-p` で先にポート名指定必須） |
| `-s, --show_change_set` | 名前変更結果を表示 |
| `-o, --old-mode` | 従来互換モード |

### マージ対象キーワード

テンプレートファイル内の `#[<...>]#` ～ `#[</...>]#` コメントで囲まれた領域がマージ対象:

```c
#[<PREAMBLE>]#
/* ... */
#[</PREAMBLE>]#

#[<ENTRY_PORT>]#
/* ... */
#[</ENTRY_PORT>]#

#[<ENTRY_FUNC>]#
void tMyCelltype_eMyFunc(CELLIDX idx)
{
    /* ユーザ実装をここに記述 */
}
#[</ENTRY_FUNC>]#

#[<POSTAMBLE>]#
/* ... */
#[</POSTAMBLE>]#
```

マージ後も `#[<...>]#` キーワードは保持される。既存コードの変更部分のみ更新される。

### 終了ステータス

| 値 | 意味 |
|---|---|
| 0 | 正常終了 |
| 1 | エラー（キーワード不整合・ファイル I/O 失敗等） |

---

## 3. tecsflow

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/tecsflow.html

### 機能

アクティブなセルタイプに属するセルの呼口関数を起点とする、関数単位の呼出しフローを解析する。タスクやハンドラから呼び出される一連の関数を追跡できる。V1.7.0 で追加。

### コマンド書式

```
tecsflow [-g gen_dir]
```

### オプション

| オプション | 説明 |
|---|---|
| `-g, --gen=dir` | 生成ディレクトリ指定（デフォルト: `gen`） |

### 入力ファイル

tecsflow の実行には以下2ファイルが必要:

| ファイル | 生成元 |
|---|---|
| `tecsgen.rbdmp` | tecsgen の出力（TECS ジェネレータ生成物） |
| `tcflow.rbdmp` | tcflow の出力（C 言語フロー解析ツール） |

### 出力構成

3つのパートから構成:

1. **アクティブセルを起点とするフロー** — 実行エントリポイントからの呼出し連鎖
2. **未使用の受け口関数を起点とするフロー** — 呼ばれていない受け口関数の特定
3. **未使用の非受け口関数を起点とするフロー** — 呼ばれていない一般関数の特定

---

## ツールチェーンの典型的な使用フロー

```
CDL ファイル作成
    ↓
tecsgen [CDL-File]
    → gen/ ディレクトリに C コード・ヘッダ・テンプレートを生成
    ↓
tecsmerge gen/ src/
    → テンプレートをセルタイプ実装コードにマージ
    ↓
C コンパイル（gcc 等）
    ↓
（オプション）tecsflow でフロー解析
```
