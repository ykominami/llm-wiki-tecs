---
title: "TECS FOREACH_CELL マクロ — 全セルへの反復処理"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_foreach.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, implementation, foreach-cell, cellcb, loop, initialization]
summary: "セルタイプに属するすべてのセルをループ処理する FOREACH_CELL/END_FOREACH_CELL マクロの使い方。初期化コードで主に使用。CELLCB *p_cellcb と int i（ループ変数）を宣言してから FOREACH_CELL(i,p_cellcb) で開始。短縮形マクロは p_cellcb という名前のポインタにのみ機能するため、ネスト時は外側のループ変数を別名にして通常形マクロ（tCelltype_ATTR_a(p)形式）で参照する。"
---

# TECS FOREACH_CELL マクロ — 全セルへの反復処理

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_foreach.rst`

## 基本的な使い方

セルタイプに属するすべてのセルの変数・属性を操作する。主に初期化時に使用。

```c
#include "tCelltype_tecsgen.h"

void func()
{
    CELLCB  *p_cellcb;   /* 短縮形マクロのために p_cellcb という名前にする */
    int      i;          /* ループ変数（名前は任意） */

    FOREACH_CELL(i, p_cellcb)     /* ループ開始 */
        VAR_a0 = ATTR_a;          /* 短縮形で属性・変数参照できる */
        VAR_b0 = ATTR_b;
    END_FOREACH_CELL
}
```

## ネストした FOREACH_CELL

内側のループでは `p_cellcb` を別名にする必要がある（短縮形が使えなくなる）。外側の属性は別の自動変数に退避するか、通常形マクロを使う。

```c
FOREACH_CELL(i, p_cellcb)
    CELLCB  *p;   /* 別名にすると短縮形が使えない */
    int      j;
    FOREACH_CELL(j, p)
        /* 外側は短縮形 ATTR_a、内側は通常形 tCelltype_ATTR_a(p) を使う */
        if (ATTR_a == tCelltype_ATTR_a(p)) {
            ...
        }
    END_FOREACH_CELL
END_FOREACH_CELL
```
