---
title: "TECS 初期化コード — INITIALIZE_TECS() マクロ"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_initialize.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, implementation, initialize, startup, macro]
summary: "TECS コード実行前に呼ぶ必要がある INITIALIZE_TECS() マクロの説明。内部変数の初期化と CB→INIB ポインタ設定を行う。V1.2 以前は INITIALIZE_TECSGEN だったが V1.3 以降 INITIALIZE_TECS に変更（互換マクロで旧コードも動作）。V1.3.0.1 以降は -R オプション不要で常に生成される（内容が空のケースあり）。"
---

# TECS 初期化コード — INITIALIZE_TECS() マクロ

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_initialize.rst`

## 使い方

TECS のコードが実行される前に、必ず以下のマクロを呼び出す:

```c
INITIALIZE_TECS()
```

## 処理内容

- 内部変数の初期化
- CB から INIB へのポインタ設定

初期化前に TECS のコードを呼び出した場合の動作は **未定義**。

## バージョン注意

| バージョン | 変更点 |
|-----------|--------|
| V1.2.* 以前 | `INITIALIZE_TECSGEN` という名前だった |
| V1.3.0.0 以降 | `INITIALIZE_TECS` に変更（`INITIALIZE_TECSGEN` も互換マクロで動作） |
| V1.3.0.1 以降 | `-R` オプション不要で常に生成される（-R なしの場合は内容空） |
