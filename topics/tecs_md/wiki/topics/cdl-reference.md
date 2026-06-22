---
title: "TECS CDL言語リファレンス"
summary: "TECS CDL（コンポーネント記述言語）の完全リファレンス。字句・型・式・名前有効範囲・シグニチャ・セルタイプ・複合セルタイプ・セル記述・ネームスペース・リージョンの全仕様。"
tags: [tecs, cdl, reference, signature, celltype, cell, namespace, region, lexer]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# TECS CDL言語リファレンス

TECS CDL（Component Description Language）V1.3.1.0 対応の完全リファレンス。ソース: TECS Documentation Chapter 5。V1.4.0以降の動的結合・restrictは [[spc-reference|SPCリファレンス]] ([SPCリファレンス](spc-reference.md)) を参照。

## 字句 (5.6)

CDLの字句には: **キーワード** / **指定子キーワード** / **識別子** / **リテラル** / **型名** / **記号**

### キーワード一覧

```
attr  bool_t  C_EXP  call  cell  celltype  char  char_t  composite
const  Descriptor  double64_t  entry  enum  enum16  enum32  enum64
enum8  factory  FACTORY  false  float32_t  generate  import  import_C
int  int128_t  int16_t  int32_t  int64_t  int8_t  long  namespace
region  require  schar_t  short  signature  signed  struct  true
typedef  uchar_t  uint128_t  uint16_t  uint32_t  uint64_t  uint8_t
unsigned  var  void  volatile
```

### 指定子キーワード（`[...]` 内のみ）

```
active  allocator  choice  class  context  count_is  deviate  domain
dynamic  id  idx_is_id  in  inline  omit  optional  out  receive
ref_desc  send  size_is  through
```

### 識別子

英字または `_` で始まり、英数字・`_` の列。大文字/小文字は区別。

### コメント

`//` 行コメントと `/* */` ブロックコメントを使用可。

## 型 (5.7)

### 組込み型

| 型名 | サイズ | 備考 |
|------|--------|------|
| `int8_t` / `uint8_t` | 8bit 符号あり/なし | |
| `int16_t` / `uint16_t` | 16bit | |
| `int32_t` / `uint32_t` | 32bit | |
| `int64_t` / `uint64_t` | 64bit | |
| `int128_t` / `uint128_t` | 128bit | |
| `float32_t` / `double64_t` | 浮動小数 | |
| `bool_t` | 真偽値 | `true` / `false` |
| `char_t` / `schar_t` / `uchar_t` | 文字型 | |
| `void` | 戻り値なし | |

`Descriptor(sSignature)` — 動的結合用ディスクリプタ型（関数引数のみ）

### typedef

```cdl
typedef int32_t TICK_TYPE;
```

## シグニチャ記述

シグニチャはコンポーネント間インタフェースの関数頭部集合を定義します。

### 引数指定子

| 指定子 | 意味 |
|--------|------|
| `[in]` | 入力引数（値渡し） |
| `[out]` | 出力引数（ポインタ経由で返す） |
| `[in, out]` または `[inout]` | 入出力引数 |
| `[send(allocator)]` | 送信引数（メモリ転送） |
| `[receive(allocator)]` | 受信引数（メモリ転送） |
| `[size_is(n)]` | 可変長配列のサイズ指定子 |
| `[count_is(n)]` | 可変長配列の個数指定子 |
| `[string]` | ヌル終端文字列 |

```cdl
signature sInputOutput {
    ER setOutput( [in]int8_t val );
    ER getInput( [out]int8_t *val );
    ER noParameter( void );
};
```

## セルタイプ記述

### セルタイプ指定子

| 指定子 | 意味 |
|--------|------|
| `[singleton]` | インスタンスが1個のみ |
| `[active]` | アクティブセルタイプ（タスクを含む） |
| `[idx_is_id]` | セルIDをそのままインデックスとして使用 |

### 受け口指定子

| 指定子 | 意味 |
|--------|------|
| `[inline]` | インライン受け口関数 |
| `[optional]` | 結合しなくてもよい呼び口 |
| `[dynamic]` | 動的呼び口（V1.4.0） |
| `[ref_desc]` | ディスクリプタ参照呼び口（V1.4.0） |

```cdl
[singleton]
celltype tCelltype {
    entry sSignature eEntry;
    [optional] call sSignature cOptional;
    attr {
        int16_t len = 256;
    };
    var {
        [size_is(len)] int8_t *buf;
    };
    factory {
        write("tecsgen.cfg", "...", id, len);
    };
};
```

## 複合セルタイプ記述

内部に複数のセルを持つ複合コンポーネント（composite）：

```cdl
composite tComposite {
    entry sSignature eEntry;
    call  sOther cOther;
    
    cell tInner InnerCell {
        cFunc = MyHelper.eFunc;
    };
    
    // 内部の受け口をそのままバインド
    eEntry => InnerCell.eEntry;
    InnerCell.cOther => cOther;
};
```

## セル記述（組上げ）

```cdl
cell tTask MyTask {
    attribute = C_EXP("TA_ACT");
    stackSize = 1024;
    priority  = 42;
    cTaskBody = MyCell.eTaskBody;
};
```

セル指定子 `[allocator(...)]`、`[through(...)]`、`[restrict(...)]` を付加可能。

## ネームスペース

名前衝突防止のための名前空間：

```cdl
namespace nMyNS {
    signature sMySignature { /* ... */ };
    celltype tMyCell { /* ... */ };
};
// 参照: nMyNS::tMyCell
```

## リージョン

セルのレイアウトと保護ドメインの管理：

```cdl
region rApp {
    cell tTask AppTask { /* ... */ };
};
```

## See Also

- [[cdl-language|CDL言語概要]] ([CDL言語概要](../concepts/cdl-language.md)) — CDLの概要
- [[spc-reference|SPCリファレンス]] ([SPCリファレンス](spc-reference.md)) — V1.4.0新機能（動的結合・restrict）
- [[tcd-reference|TCDリファレンス]] ([TCDリファレンス](tcd-reference.md)) — コンポーネント図記法
- [[implementation-reference|実装モデルリファレンス]] ([実装モデルリファレンス](implementation-reference.md)) — Cコード実装方法
