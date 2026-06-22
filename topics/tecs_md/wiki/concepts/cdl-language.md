---
title: "TECS CDL（コンポーネント記述言語）概要"
summary: "TECS CDLの言語構造・ファイル形式・記述内容の概要。シグニチャ・セルタイプ・複合セルタイプ・セル記述の役割と構成。"
tags: [tecs, cdl, language, overview, celltype, signature, cell]
category: concept
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# TECS CDL（コンポーネント記述言語）概要

TECS CDL（Component Description Language）は、TECSコンポーネントの構造を宣言的に記述する言語です。C言語の文法と親和性があり、CDLファイル（拡張子 `.cdl`）に格納します。対応バージョンは TECS ジェネレータ V1.3.1.0。

## ファイル形式

- 拡張子: `.cdl`
- 文字コード: 通常UTF-8（7bit ASCIIを含む文字コードであれば他も可能）
- 注意: sjisのようなマルチバイト文字コードは扱えないことがある

## CDLの記述内容

CDLファイルには以下の内容を**この順序で**記述します（前方参照制約のため）：

| 記述 | 内容 |
|------|------|
| **前置部 (preface)** | `import_C`（Cヘッダのインポート）、`import`（CDLインポート）、`typedef`、`struct`、`enum`、`const` |
| **シグニチャ記述** | コンポーネント間インタフェースの関数頭部集合を定義 |
| **セルタイプ記述** | コンポーネント型を定義（受け口・呼び口・属性・変数・ファクトリ） |
| **複合セルタイプ記述** | 内部セルを持つ複合コンポーネントを定義 |
| **組上げ記述（セル記述）** | セルの生成と結合を宣言 |
| **ネームスペース** | 名前衝突防止のための名前空間 |
| **リージョン** | セルのレイアウト・名前衝突防止・ドメイン/クラス分類 |

## キーワード

CDL V1.3.1.0 の予約キーワード（一部）：

```
attr  bool_t  C_EXP  call  cell  celltype  composite  const  Descriptor
entry  enum  factory  generate  import  import_C  namespace  region
require  signature  struct  typedef  var  void  volatile
```

## 指定子キーワード

`[...]` 内でのみキーワードとして扱われるもの：

```
active  allocator  choice  class  context  count_is  deviate  dynamic
id  idx_is_id  in  inline  omit  optional  out  receive  send  size_is  through
```

## 命名慣習

TECSではコード要素に以下の接頭辞を使います：

| 接頭辞 | 対象 |
|--------|------|
| `s` | シグニチャ名（例: `sTask`, `sInputOutput`） |
| `t` | セルタイプ名（例: `tTask`, `tEventflag`） |
| `e` | 受け口名（例: `eTask`, `eiTask`） |
| `c` | 呼び口名（例: `cTask`, `cTaskBody`） |
| `n` | ネームスペース識別子 |
| `C_EXP(...)` | C言語の定数式を埋め込む際の関数マクロ |

属性・変数名はキャメルケース（`stackSize`, `priority`）。

## シグニチャの例

```cdl
signature sInputOutput {
    ER setOutput( [in]int8_t val );   // in 基本指定子
    ER getInput( [out]int8_t *val );  // out 基本指定子
    ER noParameter( void );           // 引数なし
};
```

## セルタイプの例

```cdl
[singleton]                        // セルタイプ指定子
celltype tCelltype {
    entry sSignature eEntry;        // 受け口
    call  sSignature cCall;         // 呼び口
    attr {
        int16_t len = 256;          // 初期値あり属性
        char *bufName;              // 初期値なし属性
    };
    var {
        [size_is(len)] int8_t *buf; // 変数（属性で大きさ指定）
        int16_t rdPoint;
    };
};
```

## セル記述（組上げ）の例

```cdl
cell tMyCellType MyCell {};

cell tTask MyTask {
    attribute = C_EXP("TA_ACT");
    stackSize = 1024;
    priority  = 42;
    cTaskBody = MyCell.eTaskBody;  // 呼び口 = 他のセルの受け口
};
```

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](tecs-overview.md)) — コンポーネントモデル全体
- [[tecs-implementation-model|実装モデル]] ([実装モデル](tecs-implementation-model.md)) — CDL→Cコードへの実装
- [[cdl-reference|CDL詳細リファレンス]] ([CDL詳細リファレンス](../topics/cdl-reference.md)) — 全文法仕様
