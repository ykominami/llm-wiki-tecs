---
title: "TECS 実装パターン — 初期化・ファクトリ・FOREACH・アロケータ・ファイル構成"
category: concepts
tags: [tecs, implementation, initialize, factory, foreach-cell, allocator, files, tecsgen]
aliases: [INITIALIZE_TECS, FOREACH_CELL, TECS ファクトリ, テクスジェン生成コード]
summary: "TECS セルタイプコード実装の発展的パターン。INITIALIZE_TECS() 初期化マクロ、factory{}/FACTORY{} によるコンフィグ生成、FOREACH_CELL マクロによる全セル反復、send/receive アロケータ、自動生成ファイルの役割分担を解説。"
confidence: high
volatility: cold
verified: 2026-05-19
created: 2026-05-19
updated: 2026-05-19
sources:
  - raw/articles/2026-05-19-imp-initialize.md
  - raw/articles/2026-05-19-imp-factory.md
  - raw/articles/2026-05-19-imp-foreach.md
  - raw/articles/2026-05-19-imp-allocator.md
  - raw/articles/2026-05-19-imp-files.md
  - raw/articles/2026-05-19-imp-macros-detail.md
---

# TECS 実装パターン — 初期化・ファクトリ・FOREACH・アロケータ・ファイル構成

基本的なセルタイプコード記法（CELLIDX/CELLCB/ATTR_/VAR_）の先にある、発展的な実装パターン。

## INITIALIZE_TECS() — 必須初期化

TECS コードを実行する前に必ず呼び出すマクロ。V1.3 以降は常に生成される。

```c
void main(void)
{
    INITIALIZE_TECS();   // TECS 実行前の初期化
    // ...
}
```

`INITIALIZE_TECS()` を呼ばずに TECS コンポーネントを使用すると未定義動作になる。active セルタイプ（タスク等）を持つシステムでも呼び出しが必要。

## ファクトリ（Factory）— コンフィグ生成

セルタイプに `factory {}` を記述すると、tecsgen がセルごとに `write()` を実行し、設定ファイル（`tecsgen.cfg`）へ静的 API を出力する。

```tecs-cdl
celltype tMyKernelObject {
    attr ID id = C_EXP("OBJID_$id$");
    attr ATR attribute;
    attr uint32_t count = 1;

    factory {
        write("tecsgen.cfg", "CRE_OBJ(%s, {%s, %s});",
              id, attribute, count);
    };
};
```

### factory{} と FACTORY{} の違い

| キーワード | 小文字 `factory{}` | 大文字 `FACTORY{}` |
|-----------|-------------------|-------------------|
| 実行タイミング | セルごとに実行 | セルタイプごとに1回 |
| 用途 | インスタンス単位の設定 | 共通ヘッダ・初期化コード |

### $id$ 置換

ファクトリ内の `$id$` は `セルタイプ名_セル名` に展開される（`SEMID_tSemaphore_MySem` 等）。composite 内のセルでは composite セル名が使われる。

## FOREACH_CELL — 全セルの反復処理

セルタイプの全セルを走査する。タスク ID の一括管理・診断等に使用。

```c
void eControl_iterate(CELLIDX idx)
{
    CELLCB *p_cellcb;
    FOREACH_CELL(i, p_cellcb) {
        // p_cellcb でそのセルの属性・変数にアクセス
        do_something(ATTR_id, VAR_state);
    }
    END_FOREACH_CELL
}
```

### ネストした FOREACH_CELL

外側のループ内で内側のループを使う場合、**短縮形マクロが外側の `p_cellcb` と衝突する**ため、内側では通常形マクロ（`tCelltype_ATTR_...`）を使う必要がある。

```c
FOREACH_CELL(i, p_cellcb_outer) {
    // 内側: 通常形マクロで別のセルタイプを参照
    tOtherType_ATTR_value(p_other_cellcb);
}
END_FOREACH_CELL
```

## アロケータ（Allocator）— send/receive 引数のメモリ管理

`[send]` / `[receive]` 引数を持つシグニチャ関数では、呼び出し側と呼び出された側でメモリの受け渡し責任が分かれる。tecsgen はアロケータポートを自動生成する。

### 自動生成されるアロケータ呼び口

呼び口名は `(port)_(func)_(arg)_alloc` の形式で自動生成される:

```c
// シグニチャに send 引数がある場合
void *cDataStream_send_pData_alloc(size_t size);   // 送信用アロケータ
void  cDataStream_send_pData_dealloc(void *p);     // 解放用
```

呼び口側（送信元）が `alloc` でメモリを確保し、受け口側が処理後に暗黙的に解放する。

### リレーアロケータ

呼び口が受け取った `receive` 引数をさらに別の呼び口に渡す場合、`<=` 演算子でアロケータをリレーする:

```tecs-cdl
entry sBuffer eInput {
    cOutput.receive_pData <= eInput.receive_pData;  // アロケータのリレー
};
```

## ファイル構成

tecsgen が関与する4ファイルの役割:

| ファイル | 種類 | 説明 |
|---------|------|------|
| `tCELLTYPE.c` | **手書き** テンプレート | 受け口関数の実装。tecsmerge でスケルトン生成 |
| `tCELLTYPE_inline.h` | **手書き** テンプレート | inline 関数の実装。`tCELLTYPE_tecsgen.h` でインクルード |
| `tCELLTYPE_tecsgen.h` | **自動生成** | CB 型定義・マクロ定義・inline.h のインクルード |
| `tCELLTYPE_factory.h` | **自動生成** | ファクトリ記述から生成した静的変数・初期化コード |

`tCELLTYPE.c` の先頭で必ず `#include "tCELLTYPE_tecsgen.h"` をインクルードする。手書きファイルは tecsgen が上書きしないため、`tecsmerge` コマンドで差分マージを行う。

## マクロ形式の詳細

### 短縮形（同一セルタイプコード内）

`p_cellcb` が定義されている文脈で使用:

```c
ATTR_属性名           // → p_cellcb->tCELLTYPE_attrname
VAR_変数名            // → p_cellcb->tCELLTYPE_varname
cCall_func(args)      // 呼び口関数呼び出し
NCP_cCall             // 呼び口配列のサイズ
```

### 通常形（他セルタイプからのアクセス）

セルタイプ名プレフィックスが付く:

```c
tCELLTYPE_ATTR_属性名(p_cellcb)
tCELLTYPE_VAR_変数名(p_cellcb)
tCELLTYPE_GET_CELLCB(idx)
tCELLTYPE_VALID_IDX(idx)
```

## See Also

- [[implementation-model]] ([実装モデル](concepts/implementation-model.md)) — CELLIDX/CELLCB パターンの基礎
- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — factory{} の CDL 記述
- [[advanced-cdl-features]] ([CDL 高度機能](concepts/advanced-cdl-features.md)) — composite/region/restrict
- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](topics/asp3-kernel-objects.md)) — factory を使うカーネルオブジェクト実装例
