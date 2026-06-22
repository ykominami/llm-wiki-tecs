---
title: "TECS セルタイプコード マクロ リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_macros.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, implementation, macros, cellcb, valid-idx, get-cellcb, attr, var, ncp, foreach-cell, optional-call]
summary: "tecsgen が生成するマクロの完全一覧。短縮形（VALID_IDX/GET_CELLCB/ATTR_x/VAR_x/NCP_cCall）と通常形（tCelltype_VALID_IDX 等）の対応表。短縮形は p_cellcb という名前の CELLCB ポインタが定義されていることを前提とする。is_cCall_joined で optional 呼び口の結合有無をテスト。呼び口配列サイズは NCP_cCall（旧仕様の N_CP_cCall は廃止）。"
---

# TECS セルタイプコード マクロ リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_macros.rst`

## マクロ一覧

| マクロ | 短縮形 | 通常形 |
|--------|--------|--------|
| IDX の正当性チェック | `VALID_IDX` | `tCelltype_VALID_IDX` |
| セル CB を得る | `GET_CELLCB` | `tCelltype_GET_CELLCB` |
| 属性アクセス | `ATTR_attribute` | `tCelltype_ATTR_attribute` |
| 内部変数アクセス | `VAR_variable` | `tCelltype_VAR_variable` |
| 呼び口関数 | `cCall_func` | — |
| 受け口関数 | `eEntry_func` | `tCelltype_eEntry_func` |
| 呼び口配列サイズ | `NCP_cCall` | `N_CP_cCall`（旧） |
| FOREACH_CELL | `FOREACH_CELL` | — |

各名前の `attribute`/`variable`/`func`/`cCall`/`eEntry`/`tCelltype` は実際の名前に置き換える。

## 短縮形マクロの前提

**短縮形マクロは `p_cellcb` という名前で `CELLCB *` が定義されていることを前提とする。**  
テンプレートコードは短縮形の使用を意図して生成される。

```c
// 短縮形マクロ定義例（tecsgen 生成）
#define VALID_IDX(IDX)   tCelltype_VALID_IDX(IDX)
#define GET_CELLCB(idx)  tCelltype_GET_CELLCB(idx)
#define ATTR_size        ((p_cellcb)->_inib->size)
#define VAR_sz_array     ((p_cellcb)->sz_array)
#define NCP_carray       (2)
#define is_cCall_joined  ((p_cellcb)->_inib->cCall!=0)
```

## 通常形マクロ（他セル参照用）

他のセルの属性・変数を参照する場合に使用する。`p_that` に対象セルの CB ポインタを渡す。

```c
#define tAttribute_ATTR_size(p_that)        ((p_that)->_inib->size)
#define tAttribute_GET_size(p_that)         ((p_that)->_inib->size)
#define tAttribute_VAR_sz_array             ((p_cellcb)->sz_array)
#define tAttribute_GET_sz_array(p_that)     ((p_that)->sz_array)
#define tAttribute_SET_sz_array(p_that,val) ((p_that)->sz_array=(val))
#define tCelltype_is_cCall_joined(p_that)   ((p_that)->_inib->cCall!=0)
```

## is_cCall_joined（optional 呼び口テスト）

`optional` 指定の呼び口が結合されているかチェックする。  
呼び口が配列の場合、先にサイズ（`NCP_cCall`）が 1 以上であることを確認してから使う。

## NCP_cCall（呼び口配列サイズ）

旧仕様では `N_CP_cCall` だったが、現在は `NCP_cCall` が正式。  
tecsgen のテンプレートは以前から `NCP_cCall` 形式を生成している。
