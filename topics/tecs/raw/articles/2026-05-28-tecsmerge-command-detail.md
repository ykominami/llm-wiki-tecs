---
title: "tecsmerge コマンド詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\tecsmerge.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, tecsmerge, cli, template, merge, reference]
summary: "tecsmerge のコマンドリファレンス。tecsgen 生成テンプレートファイルから初版セルタイプコードを生成し、既存コードにマージするツール。オプション・マージキーワード・制限事項の完全解説。"
---

# tecsmerge コマンド詳細リファレンス

## 使用方法

```
tecsmerge [OPTION] gen_dir src_dir
tecsmerge [OPTION] template_templ.c [template2_templ.c ...] src_dir
```

第1形式: `gen_dir` の `*_templ.c`, `*_templ.h` を `src_dir` にマージ。  
第2形式: 個々のファイルを指定してマージ。

## オプション

| オプション | 説明 |
|---|---|
| `-e, --exist-only` | `src_dir` にマージ後のファイルが存在する場合のみマージ実行。誤ってテンプレートがコピーされるのを防ぐ。 |
| `-p, --port=port_name` | ポート名指定。`old:new` 形式で置換も可。 |
| `-f, --func=old:new` | 関数名置換（`-p` によるポート名指定が先に必要）。 |
| `-s, --show_change_set` | 名前変更結果を表示。 |
| `-o, --old-mode` | 旧モード（`{` ではなく ` * #[</ENTRY_FUNC>]#` を区切りとする）。後方互換性のみ。 |

## マージキーワード

```c
"/* #[<PREAMBLE>]#"
" * #[</PREAMBLE>]#"

"/* #[<ENTRY_PORT>]# entry_port_name"
"   #[</ENTRY_PORT>]#"

"/* #[<ENTRY_FUNC>]# entry_function_name"
"{"

"/* #[<POSTAMBLE>]#"
" * #[</POSTAMBLE>]#"
```

- キーワードの出現順は検査される
- `#[<ENTRY_FUNC>]#` の終端は `{`（関数ヘッダ変更時に置換）
- 非受け口関数は `#[</POSTAMBLE>]#` より後か、PREAMBLE と最初の ENTRY_PORT の間に記述

## 制限事項

- セルタイプに受け口を追加した場合や、シグニチャに関数が追加された場合に使用する想定。`tecsgen` 実行ごとに実行することは想定外。
- 他ディレクトリに一部セルタイプコードがある場合、誤って `src_dir` に作成される可能性あり → `-e` オプションで防止
- リネーム機能はコメント部の変更のみ（関数頭部等のコメント外は変更しない）
- 1バイト文字を前提（EUC・SJIS・UTF-8 の本文は問題なし、ただし同一文字コード間）
- `Makefile.templ` はマージ対象外
- `#[<POSTAMBLE>]#` は V1.0.0.7 以降の出力に存在

## 終了ステータス

- `0`: 正常終了
- `1`: エラー（キーワード不整合 / ファイル読み込み失敗 / 出力ファイル作成失敗）
