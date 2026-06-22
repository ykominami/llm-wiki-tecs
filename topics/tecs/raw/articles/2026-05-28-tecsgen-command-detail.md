---
title: "tecsgen コマンド詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\tecsgen.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, tecsgen, cli, options, reference]
summary: "tecsgen の全コマンドラインオプション（-D/-G/-I/-R/-U/-c/-d/-f/-g/-i/-k/-r/-s/-t/-u/-v/-y 他）、出力ファイル一覧、終了ステータス、言語・文字コード決定ロジック、参照する環境変数（TECSPATH・TECS_CPP）の完全リファレンス。"
---

# tecsgen コマンド詳細リファレンス

## 使用方法

```
tecsgen [OPTION] CDL-File
```

## オプション一覧

| オプション | 説明 |
|---|---|
| `-D, --define=def` | import_C で取込むヘッダのCプリプロセッサマクロを定義。複数指定可。Makefile.templ のコンパイルコマンド引数に継承。 |
| `-G, --generate-region=path` | コード生成するリージョンを限定。複数指定可。未指定リージョンへの結合はエラー。 |
| `-I, --import-path=path` | import の CDL パスおよび import_C の include パスを指定。複数指定可。Makefile.templ に継承。 |
| `-L, --library-path=path` | ruby ライブラリパス（RUBYLIB 環境変数でも可）。`generator/tecslib` へのパスが必要。 |
| `-R, --RAM-initializer` | RAM 初期値設定用初期化コードを生成。`INITIALZE_TECS()` を TECS 呼出し前に実行する必要あり。 |
| `-U, --unoptimize` | 最適化を無効化。 |
| `-c, --cpp=cpp_cmd` | C プリプロセッサコマンド（デフォルト: `gcc -E -D TECSGEN`）。環境変数 `TECS_CPP` でも指定可。 |
| `-d, --dryrun` | 処理するがコード生成しない。CDL 文法チェック用。 |
| `-f, --force-overwrite` | 出力を強制上書き（デフォルトは変化があったファイルのみ更新）。 |
| `-g, --gen=dir` | コード生成先ディレクトリ（デフォルト: `./gen/`）。 |
| `-i, --idx_is_id` | 全 celltype に `idx_is_id` 指定子が指定されたものとして扱う。 |
| `-k, --kcode=code` | 文字コード（euc / sjis / none / utf8）。デフォルト euc（exerb 版は sjis）。 |
| `-r, --ram` | RAM のみで動作するコードを生成（デフォルトは ROM 領域にも配置）。 |
| `-s, --show-tree` | パースツリー表示（デバッグ用）。 |
| `-t, --generator-debug` | パーサーが取込んだトークンを逐次表示。内部エラー時スタックトレース表示。 |
| `-u, --unique-id` | 全セルで異なる ID を割付（デフォルトは celltype ごとに 1 から）。 |
| `-v, --verbose` | 詳細情報（未定義セル / ロードするプラグイン / C プリプロセッサコマンド等）を出力。 |
| `-y, --yydebug` | パーサーデバッグ用。`bnf-deb.tab.rb` を使用。 |
| `--no-banner` | バナー非表示。 |
| `--version` | バージョン表示。 |
| `--generate-all-template` | 全 celltype のテンプレートを生成（デフォルトはセルなし・再利用 celltype は省略）。 |
| `--generate-no-template` | テンプレート非生成（`--generate-all-template` より優先）。 |
| `--no-default-import-path` | 環境変数 `$TECSPATH` ディレクトリをサーチパスから除外。 |
| `--c-suffix=c` | 生成 C ソースのサフィックス変更（C++ 用なら `cc` や `cpp`）。 |
| `--h-suffix=h` | 生成 C ヘッダのサフィックス変更（factory ヘッダ名不一致に注意）。 |

## 出力ファイル

- ヘッダファイル: `global_tecsgen.h`, `CELLTYPE_tecsgen.h`, `CELLTYPE_factory.h`, `SIGNATURE_tecsgen.h`
- セルタイプコード: `CELLTYPE_tecsgen.c`
- テンプレート: `CELLTYPE_templ.c`, `CELLTYPE_inline_templ.h`
- Makefile: `Makefile.templ`, `Makefile.tecsgen`, `Makefile.depend`
- 中間ファイル: プラグイン生成 CDL、取込み C ヘッダ

## 終了ステータス

- `0`: 正常終了
- `1`: エラー（CDL 文法誤り / ファイル読み込み失敗 / 出力ファイル作成失敗）
- 警告（warning）はエラーとみなさない

## 言語・文字コードの決定

優先順位（後の設定が優先）:
1. codepage（exerb 版かつ TERM 未設定または `TERM=cygwin`）
2. 環境変数 `LANG`
3. 環境変数 `TECSGEN_LANG`, `TECSGEN_FILE_LANG`
4. オプション `-k`

有効な言語: `C`, `en_US`, `ja_JP`  
有効な文字コード: `utf8(utf-8)`, `iso8859-1`, `sjis`, `eucJP`

## 環境変数

| 変数 | 説明 |
|---|---|
| `TECSPATH` | `tecsgen/tecs` ディレクトリへのパス。V1.2.1.4 以降は自動割出し（exerb 版を除く）。import・import_C のサーチパスに追加。 |
| `TECS_CPP` | C プリプロセッサコマンド。`-c` オプションと同等。 |
| `LANG`, `TECSGEN_LANG`, `TECSGEN_FILE_LANG` | 言語・文字コード決定に影響。 |
