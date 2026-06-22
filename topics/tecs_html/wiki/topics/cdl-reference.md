---
title: "TECS CDL言語リファレンス"
summary: "TECS CDL（コンポーネント記述言語）の完全リファレンス。字句・型・式・名前有効範囲・シグニチャ・セルタイプ・複合セルタイプ・セル記述・ネームスペース・リージョンの全仕様。"
tags: [tecs, cdl, reference, signature, celltype, cell, namespace, region, lexer]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-cdl-ref-overview.md
  - raw/articles/2026-06-12-cdl-ref-index.md
  - raw/articles/2026-06-12-cdl-ref-lex.md
  - raw/articles/2026-06-12-cdl-ref-type.md
  - raw/articles/2026-06-12-cdl-ref-expression.md
  - raw/articles/2026-06-12-cdl-ref-scope.md
  - raw/articles/2026-06-12-cdl-ref-names.md
  - raw/articles/2026-06-12-cdl-ref-preface.md
  - raw/articles/2026-06-12-cdl-ref-signature.md
  - raw/articles/2026-06-12-cdl-ref-celltype.md
  - raw/articles/2026-06-12-cdl-ref-composite.md
  - raw/articles/2026-06-12-cdl-ref-cell.md
  - raw/articles/2026-06-12-cdl-ref-namespace.md
  - raw/articles/2026-06-12-cdl-ref-region.md
  - raw/articles/2026-06-12-cdl-ref-undoc.md
volatility: stable
---

# TECS CDL言語リファレンス

TECS CDL（Component Description Language）V1.3.1.0 対応の完全リファレンス。V1.4.0以降の動的結合・restrictは [[spc-reference|SPCリファレンス]] ([SPCリファレンス](spc-reference.md)) を参照。

## 字句

CDLの字句には: **キーワード** / **指定子キーワード** / **識別子** / **リテラル** / **型名** / **記号**

### キーワード一覧

```
attr bool_t C_EXP call cell celltype char char_t composite
const Descriptor double64_t entry enum enum16 enum32 enum64
enum8 factory FACTORY false float32_t generate import import_C
int int128_t int16_t int32_t int64_t int8_t long namespace
region require schar_t short signature signed struct true
typedef uchar_t uint128_t uint16_t uint32_t uint64_t uint8_t
unsigned var void volatile
```

### 識別子

英字または `_` で始まり、英数字・`_` の列。大文字/小文字は区別。

### コメント

`//` 行コメントと `/* */` ブロックコメントを使用可。

## 型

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
| `intptr_t` / `uintptr_t` | ポインタサイズ整数 | tecs.h経由 |
| `ER` / `ER_UINT` / `ID` / `ATR` / `PRI` etc. | ITRON型 | t_stddef.h経由 |

`Descriptor(sSignature)` — 動的結合用ディスクリプタ型（関数引数のみ）

### typedef

```cdl
typedef int32_t TICK_TYPE;
```

## 式

| 種類 | 構文 |
|------|------|
| 整数リテラル | `42`, `0x1F`, `0b1010` |
| 文字列リテラル | `"string"` |
| `C_EXP(...)` | C言語の定数式を埋め込む: `C_EXP("TA_ACT")` |
| 文字列リテラルリスト | `["str1", "str2"]` — プラグイン引数 |

## 名前有効範囲

- **一般名前有効範囲**: シグニチャ・セルタイプ名などのグローバル有効範囲
- **シグニチャ関数名前有効範囲**: シグニチャ内の関数名
- **仮引数名前有効範囲**: 関数の仮引数名
- **セル属性名前有効範囲**: セル記述内の属性名（セルタイプ定義で解決）

## 名前付けの慣習

| 接頭辞 | 対象 | 例 |
|--------|------|-----|
| `s` | シグニチャ名 | `sTask`, `sInputOutput` |
| `t` | セルタイプ名 | `tTask`, `tEventflag` |
| `e` | 受け口名 | `eTask`, `eiTask` |
| `c` | 呼び口名 | `cTask`, `cTaskBody` |
| `r` | リージョン名 | `rServer`, `rClient` |
| `n` | ネームスペース識別子 | `nKernel` |
| 大文字始まり | セル名 | `MyTask`, `MyCell` |

型情報を接頭辞の後に付加する慣習: `i` = 割込みコンテキスト (`eiTask`, `siTask`)

## 前置部 (Preface)

```cdl
import_C("kernel.h");           // Cヘッダをインポート
import("other.cdl");            // CDLファイルをインポート
typedef int32_t MY_TYPE;        // 型定義
struct MY_STRUCT { int32_t x; int32_t y; };
enum { VAL_A, VAL_B };
const int32_t MAX = 100;
```

## シグニチャ記述

```cdl
[context(task)]                 // コンテキスト指定子（task/non-task/any）
signature sMySignature {
    ER  funcA([in] int32_t x, [out] int32_t *p);  // 引数方向指定子
    ER  funcB([in, size_is(n)] int8_t *buf, [in] int32_t n);
    void funcC(void);
};

[callback]                      // コールバック指定子
signature sCallback { /* ... */ };
```

### 引数指定子

| 指定子 | 意味 |
|--------|------|
| `[in]` | 入力 |
| `[out]` | 出力 |
| `[inout]` | 入出力 |
| `[size_is(expr)]` | 配列サイズ |
| `[count_is(expr)]` | 配列要素数 |
| `[string]` | ヌル終端文字列 |

### シグニチャ指定子

| 指定子 | 意味 |
|--------|------|
| `[callback]` | コールバック用シグニチャ（逆結合可能） |
| `[context(ctx)]` | コンテキスト（task/non-task/any） |
| `[deviate]` | 逸脱（tecsgenの検査をスキップ） |
| `[oneway]` | 一方向（戻り値なし、ブロッキングなし） |

## セルタイプ記述

```cdl
[active]                        // アクティブ指定子
[singleton]                     // シングルトン指定子
[idx_is_id]                     // idx == id 指定子
[generate(PluginName, "opt")]   // セルタイププラグイン適用
celltype tMyCelltype {
    entry sSignature eEntry;    // 受け口
    call  sSignature cCall;     // 呼び口
    [optional] call sSignature cOptCall;  // オプション呼び口
    [omit] call sSignature cOmitCall;     // 省略可能呼び口

    // 呼び口配列（静的）
    call sSignature cArray[];
    // 呼び口配列（固定サイズ）
    call[3] sSignature cFixedArray;

    attr {
        [choice("VAL_A","VAL_B")] int32_t mode = 0;  // 選択肢属性
        [omit] int32_t omitAttr;                      // 省略属性
        [size_is(bufLen)] int8_t *bufPtr;
    };
    var {
        [size_is(len)] int8_t *buf;   // 変数
    };
    factory {
        write("output.cfg", "MACRO(%s);", id);        // ファクトリ出力
    };
    require sRequire rPort;           // リクワイア
};
```

### セルタイプ指定子

| 指定子 | 意味 |
|--------|------|
| `[active]` | アクティブセルタイプ（タスク・ハンドラ含む） |
| `[singleton]` | シングルトン（セルが1つのみ） |
| `[idx_is_id]` | idx をそのまま ID として使用 |
| `[generate(Plugin, opt)]` | セルタイププラグインを適用 |

## 複合セルタイプ記述 (Composite)

```cdl
[singleton]
composite tComposite {
    entry sSignature eExported;     // 受け口エクスポート
    call  sSignature cExported;     // 呼び口エクスポート
    attr {
        int32_t param;              // 属性エクスポート（内部セルに伝達）
    };
    cell tInner inner {             // 内部セル
        [allocator()] cPort = eExported;  // アロケータ指定子
    };
};
```

## 組上げ記述 (セル記述)

```cdl
[id(1)]                          // ID指定子（省略時自動割当）
[prototype]                      // プロトタイプ宣言（定義なし）
[allocator(cPort::funcName = eAlloc)]  // アロケータ指定
cell tCelltype CellName {
    attr1 = 42;
    attr2 = C_EXP("MACRO_VAL");
    cPort = OtherCell.ePort;     // 通常結合
    cArr[0] = Cell0.ePort;       // 呼び口配列結合
    cCallback <= eCallbackPort;  // 逆結合（callbackシグニチャのみ）
    [through(PluginName, opt)]   // スルー結合
    cThrough = Cell.ePort;
};
```

### 組上げ指定子

| 指定子 | 意味 |
|--------|------|
| `[id(n)]` | IDを指定（省略時tecsgenが自動割当） |
| `[allocator(c::f = e)]` | アロケータを指定 |
| `[generate(Plugin)]` | セル生成時プラグイン適用 |
| `[prototype]` | プロトタイプ宣言 |

## ネームスペース

```cdl
namespace nMyNamespace {
    signature sMySignature { /* ... */ };
    celltype tMyCelltype { /* ... */ };
};
// 参照: nMyNamespace::tMyCelltype
```

## リージョン

```cdl
[linkunit]                        // リンク単位属性
region rServer {
    cell tSysLog ServerSysLog {};
    [in_through(GuardPlugin, )]   // スループラグイン（入方向）
    [out_through()]               // スループラグイン（出方向）
    region rGuardedRegion {
        cell tGuarded GuardedCell {
            cSysLog = ServerSysLog.eSysLog;  // 外側リージョンのセル参照
        };
    };
};
```

### リージョン属性

| 属性 | 意味 |
|------|------|
| `[node]` | ノード（マルチプロセッサ用） |
| `[linkunit]` | リンク単位（別リンクになる） |
| `[domain]` | ドメイン（アクセス制御境界） |
| `[class]` | クラス（ランタイム保護クラス） |

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
- [[cdl-language|CDL言語概要]] ([CDL言語概要](../concepts/cdl-language.md)) — CDL構造の概要
- [[spc-reference|SPCリファレンス]] ([SPCリファレンス](spc-reference.md)) — 動的結合・restrict
- [[implementation-reference|実装モデルリファレンス]] ([実装モデルリファレンス](implementation-reference.md)) — セルタイプコード実装
