---
title: "TECS セルタイプコード実装リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_ctc.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, implementation, celltype-code, cellidx, cellcb, valid_idx, get_cellcb, attr, var, entry-function, call-function, singleton]
summary: "セルタイプコードの実装ルール完全版。受け口関数・呼び口関数の命名規則（eEntry_func / cCall_func）、CELLIDX/CELLCB/VALID_IDX/GET_CELLCB パターン、ATTR_/VAR_ 属性・変数参照マクロ。シングルトン（idx引数なし）と非シングルトン（idx + CB ポインタ取得）の違い。受け口配列・呼び口配列時の subscript 引数追加ルール。完全なコード例付き。"
---

# TECS セルタイプコード実装リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_ctc.rst`

## ファイル構成

| ファイル名 | 内容 |
|-----------|------|
| `tCelltype.c` | 非インライン受け口関数（セルタイプグローバル名 + `.c`）|
| `nNS_tCelltype_inline.h` | インライン受け口関数（グローバル名 + `_inline.h`）|

- 複数のセルタイプを1ファイルにまとめることは不可
- インラインと非インラインはファイルを分ける

## 受け口関数の命名規則

```
受け口関数名 = 受け口名 + '_' + シグニチャで定義された関数名
```

### 非シングルトンの場合

```tecs-cdl
celltype tCelltype {
  entry sSignature eEntry;
};
```

```c
ER eEntry_func1( CELLIDX idx, int32_t inval, int32_t *outval )
ER eEntry_func2( CELLIDX idx, const int8_t *buf, int32_t size )
```

第一引数に `CELLIDX idx` が挿入される。

### シングルトンの場合

```c
ER eEntry_func1( int32_t inval, int32_t *outval )
```

`idx` 引数なし。

### 受け口配列の場合

```tecs-cdl
entry sSignature eEntry[2];
```

```c
ER eEntry_func1( CELLIDX idx, int_t subscript, int32_t inval, int32_t *outval )
```

第二引数に `subscript` が追加される。

## CB ポインタの取得（非シングルトン必須）

```c
CELLCB   *p_cellcb;   /* 変数名は必ず p_cellcb */
if (VALID_IDX(idx)) {
  p_cellcb = GET_CELLCB(idx);
}
else {
  return(E_ID);
}
```

**必須要件:**
- 変数名: `p_cellcb`（変更不可）
- 型: `CELLCB *`
- idx 検査: `VALID_IDX` マクロを使用
- CB 取得: `GET_CELLCB` マクロを使用

## 属性・変数の参照

```
属性参照名 = 'ATTR_' + 属性名
変数参照名 = 'VAR_'  + 変数名
```

```c
ATTR_attribute    // 左辺値として使用可能
VAR_variable      // 左辺値として使用可能
```

## 呼び口関数の命名規則

```
呼び口関数名 = 呼び口名 + '_' + シグニチャで定義された関数名
```

```c
ER cCall_func1( int32_t inval, int32_t *outval )  // 非配列
ER cCall_func1( int_t subscript, int32_t inval, ... )  // 配列
```

- 受け口関数と異なり idx 引数は挿入されない
- 呼び口配列の場合、第一引数に `subscript` が追加
- 配列サイズ取得: `NCP_cCall` マクロ

## 完全な実装例（非シングルトン）

```c
ER eEntry_func1( CELLIDX idx, int32_t inval, int32_t *outval )
{
  CELLCB *p_cellcb;
  if (VALID_IDX(idx)) {
    p_cellcb = GET_CELLCB(idx);
  }
  else {
    return(E_ID);
  }
  *out_val = inval - ATTR_attribute;
  return E_OK;
}
```
