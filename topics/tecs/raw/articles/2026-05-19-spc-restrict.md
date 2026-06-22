---
title: "TECS 呼出し制限 (restrict) — 受け口アクセス制御"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\SPCref_restrict.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, restrict, region, domain-plugin, hrp3, access-control, security]
summary: "restrict 指定子によるセルの受け口アクセス制御。[restrict{eEntry={rRegion1,rRegion2}}] の構文でリージョン単位の呼び出し許可を定義。ドメインプラグインがスループラグインを挿入して実際の制御を実現（tecsgen 本体では実現しない）。TOPPERS/HRP3 等の保護機能付き OS を想定。受け口全体指定と受け口関数個別指定の2通りの文法。"
---

# TECS 呼出し制限 (restrict) — 受け口アクセス制御

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\SPCref_restrict.rst`

## 概要

受け口の関数への結合を個別に制御する。TOPPERS/HRP3 カーネルのアクセス許可ベクタに相当する機能をユーザー定義の関数にも適用するためのもの。

**実現方法**: tecsgen 本体では実現しない。ドメインプラグインがリージョン間の結合にスループラグインセルを挿入し、動的検査で実現する。

**想定 OS**: TOPPERS/HRP3（保護機能付き OS）。将来的には TOPPERS/ASP3 にも適用予定。

## 文法

セルの指定子として記述する。

```tecs-cdl
[restrict{eEntry={rRegion1,rRegion2}},   // 受け口全体を指定
 restrict{eEntry.func1={rRegion3}}]      // 受け口関数を個別に指定
cell tCelltype Cell {
    attribute = 1;
};
```

## ルール

- `{`, `}` でリージョンのリストを囲む
- リージョンはセルの名前有効範囲（スコープ）内で参照可能でなければならない（他ノードのドメインへの参照は不可）
- 指定されたリージョンが同じドメインに属する場合は無視される（tecsgen は警告を出す）
- 呼び元セルが指定リージョン **または** その子リージョンに属する場合のみ呼び出し可能
- リージョン間のアクセス制限も同時に適用される（両方の許可が必要）
