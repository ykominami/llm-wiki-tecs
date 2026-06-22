---
title: "tecsmerge コマンドリファレンス"
summary: "TECS テンプレートマージャー tecsmerge の完全リファレンス。tecsgen 生成テンプレートとセルタイプコードのマージ手順・オプション・制限事項。"
tags: [tecs, tecsmerge, cli, reference, template-merge]
category: reference
created: 2026-06-13
updated: 2026-06-13
sources:
  - raw/articles/2026-06-12-tecsmerge-ref.md
  - raw/articles/2026-06-12-cmd-ref.md
volatility: stable
---

# tecsmerge コマンドリファレンス

## 名前

`tecsmerge` — TECS テンプレートマージャー

tecsgen が生成したテンプレートファイルから初版のセルタイプコードを生成するか、既存のセルタイプコードにマージするツールです。

## 使用方法

```
tecsmerge [OPTION] gen_dir src_dir
tecsmerge [OPTION] template_templ.c [template2_templ.c ...] src_dir
```

**第1形式**: `gen_dir` 内の `*_templ.c` / `*_templ.h` を自動検出し `src_dir` とマージ。

**第2形式**: 個別ファイルを指定してマージ。

## 説明

セルタイプコードとインラインヘッダをマージ対象とします。`src_dir` に対応ファイルがなければ、ファイル名から `_templ` を除去したファイル名でコピーします。

## オプション一覧

| オプション | 説明 |
|-----------|------|
| `-e` / `--exist-only` | `src_dir` にマージ後ファイルが存在する場合のみ実行。他ディレクトリのセルタイプコードが誤って `src_dir` にコピーされるのを防止 |
| `-p` / `--port=port_name` | ポート名を指定。置換する場合は `old:new` 形式 |
| `-f` / `--func=old:new` | 関数名の置換を指定。`-p` による事前のポート名指定が必要 |
| `-s` / `--show_change_set` | 名前変更の結果を表示 |
| `-o` / `--old-mode` | 関数の後区切りを `{` の代わりに `* #[</ENTRY_FUNC>]#` とする（従来互換、通常は不使用） |

## マージキーワード

tecsmerge は `#[<...>]#` / `#[</...>]#` で囲まれたコメントキーワードを手がかりにマージを行います。**このコメントは変更してはなりません**（マージ時にテンプレート側のものが採用されます）。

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

キーワード出現順は検査されます（例: `#[<ENTRY_PORT>]#` は `#[</PREAMBLE>]#` または `#[</ENTRY_FUNC>]#` の直後にのみ出現可能）。

## 制限事項

- テンプレートマージャーはセルタイプへの受け口追加・シグニチャへの関数追加時の利用を想定。毎 `tecsgen` 実行ごとの利用は非推奨（意図しない変換リスク）。バックアップファイルは自動保持。
- 他ディレクトリにセルタイプコードがある場合は `-e` を使用（`vpath` 指定時の誤り防止）。
- リネーム機能はコメント部のみ対応。関数頭部等コメント外の名前変更は行わない。
- 文字コードは 1 バイト文字前提（ASCII キーワード以外を評価しないため EUC/SJIS/UTF-8 は動作するが、マージ元・先の文字コード一致が必要）。
- `Makefile.templ` はマージ対象外。
- `#[<POSTAMBLE>]#` は V1.0.0.7 以降で出力。旧版テンプレートには含まれないため、マージ後にキーワード位置の調整が必要。

## 終了ステータス

| コード | 意味 |
|--------|------|
| 0 | 正常終了 |
| 1 | エラー（キーワード不整合、ファイル読み書き失敗等） |

## See Also

- [[tecsgen-reference|tecsgen コマンドリファレンス]] ([tecsgen-reference](tecsgen-reference.md)) — セルタイプコードを生成するジェネレータ
- [[tecsflow-reference|tecsflow コマンドリファレンス]] ([tecsflow-reference](tecsflow-reference.md)) — 呼出しフロー解析ツール
- [[implementation-reference|実装モデルリファレンス]] ([実装モデルリファレンス](../topics/implementation-reference.md)) — セルタイプコードの実装規則
