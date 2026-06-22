---
title: "TECSコンポーネント実装モデル リファレンス"
summary: "セルタイプコードの実装方法、ファイル構成、受け口関数の形式、マクロ体系（ATTR_/VAR_/GET_CELLCB）、ファクトリ、初期化コード、アロケータの完全リファレンス。"
tags: [tecs, implementation, celltype-code, macros, factory, allocator, foreach-cell]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-imp-ref-index.md
  - raw/articles/2026-06-12-imp-ref-overview.md
  - raw/articles/2026-06-12-imp-ref-celltype-code.md
  - raw/articles/2026-06-12-imp-ref-initialize.md
  - raw/articles/2026-06-12-imp-ref-factory.md
  - raw/articles/2026-06-12-imp-ref-foreach.md
  - raw/articles/2026-06-12-imp-ref-allocator.md
  - raw/articles/2026-06-12-imp-ref-macros.md
  - raw/articles/2026-06-12-imp-ref-files.md
volatility: stable
---

# TECSコンポーネント実装モデル リファレンス

TECSジェネレータ V1.3.1.0 対応。セルタイプコードの記述方法とtecsgen生成コードの仕様。

## ユーザー実装モデル / システム実装モデル

| 種類 | 記述者 | 内容 |
|------|--------|------|
| **ユーザー実装モデル** | アプリ開発者 | 受け口関数の実装（振る舞い） |
| **システム実装モデル** | tecsgenが自動生成 | 呼び口関数・マクロ・初期化コード |

## セルタイプコード

### ファイル構成

| ファイル名 | 内容 |
|-----------|------|
| `tCelltype.c` | 非インライン受け口関数 |
| `tCelltype_inline.h` | インライン受け口関数 |
| `tCelltype_tecsgen.h` | tecsgen生成ヘッダ（自動生成・必須インクルード） |

ネームスペース `nNS::tCelltype` の場合: `nNS_tCelltype.c`、`nNS_tCelltype_inline.h`

### ファイルの先頭

```c
#include "tCelltype_tecsgen.h"   // 必須
```

### 参照できるもの

セルタイプコード内から参照できるもの（自セルタイプのもののみ）：
- **呼び口関数** (`cCall_funcName(args...)`)
- **属性** (`ATTR_attributeName`)
- **内部変数** (`VAR_variableName`)

## 受け口関数の実装

### 非シングルトンセルタイプ

```cdl
// CDL
signature sSignature {
    ER func1([in] int32_t inval, [out] int32_t *outval);
};
celltype tCelltype {
    entry sSignature eEntry;
};
```

```c
// セルタイプコード
ER eEntry_func1(CELLIDX idx, int32_t inval, int32_t *outval)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // ATTR_xxx、VAR_xxx でアクセス
}
```

### シングルトンセルタイプ

```c
ER eEntry_func1(int32_t inval, int32_t *outval)
{
    // CELLIDX 引数なし
}
```

### 受け口配列

```cdl
entry sSignature eArray[];  // 受け口配列
```

```c
ER eArray_func1(CELLIDX idx, int32_t subscript, int32_t inval)
// subscript が2番目の引数として挿入される
```

## マクロ一覧

| 短縮形マクロ | 通常形 | 説明 |
|-------------|--------|------|
| `VALID_IDX(idx)` | `tCelltype_VALID_IDX(idx)` | IDXの正当性チェック |
| `GET_CELLCB(idx)` | `tCelltype_GET_CELLCB(idx)` | セルCBポインタ取得 |
| `ATTR_attrName` | `tCelltype_ATTR_attrName` | 属性値アクセス |
| `VAR_varName` | `tCelltype_VAR_varName` | 変数値アクセス |
| `cCall_funcName(args)` | — | 呼び口関数呼び出し |
| `N_CALL_ARRAY(cArr)` | `tCelltype_N_CALL_ARRAY(cArr)` | 呼び口配列の大きさ |
| `IS_JOINED(cOpt)` | `tCelltype_IS_JOINED(cOpt)` | オプショナル呼び口の結合確認 |

`ATTR_` は `p_cellcb->attr.attrName` 相当。非シングルトンでは `p_cellcb` が必要なため `GET_CELLCB(idx)` を先に呼ぶこと。

## CBポインタ

```c
CELLCB *p_cellcb = GET_CELLCB(idx);  // セルコントロールブロック取得
// 以降、ATTR_xxx, VAR_xxx, cCall_xxx が使用可能
```

## ファクトリ (Factory)

ファクトリはCDL内に記述し、tecsgenがコンフィギュレーションファイルへ出力を生成します。

```cdl
factory {
    write("tecsgen.cfg",
      "CRE_TSK(%s, { %s, $cbp$, tTask_start, %s, %s, NULL });",
              id, attribute, priority, stackSize);
};
```

### 名前置換

| プレースホルダ | 置換内容 |
|--------------|---------|
| `%s` | 属性名（文字列化） |
| `$cbp$` | セルのCBポインタ |
| `$id$` | セルのID番号 |

ファクトリヘッダ（`FACTORY` 大文字キーワード）はヘッダファイルへの出力に使用。

## 初期化コード

`[call] sInitialize cInitialize` 呼び口に対応する初期化受け口関数（`eInitialize_initialize`）は、OS初期化時に一度呼ばれます。

```c
void eInitialize_initialize(CELLIDX idx)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // 初期化処理
}
```

## FOREACH_CELL マクロ

全セルを一括処理する場合に使用：

```c
FOREACH_CELL(idx, p_cellcb) {
    // p_cellcb: 現在のセルCBポインタ
    // idx: 現在のCELLIDX
} END_FOREACH_CELL;
```

多重使用時は inner/outer 区別が必要（詳細は IMPref_foreach 参照）。

## アロケータ

アロケータは、ポインタ引数のメモリ確保を抽象化するメカニズムです。

```cdl
celltype tAlloc {
    entry sAlloc eAlloc;  // アロケータ受け口
};
celltype tUser {
    [allocator(cService::getBuffer = cAllocator)]
    call sService cService;
    call sAlloc   cAllocator;  // アロケータ呼び口
};
```

### リレーアロケータ

アロケータを透過的に転送する場合: `[allocator(eService::getBuffer = cAllocator)]`（受け口でアロケータを受け取り呼び口で転送）

## tecsgen生成ファイル一覧

| ファイル | 内容 |
|---------|------|
| `tCelltype_tecsgen.h` | セルタイプヘッダ（マクロ・型定義） |
| `tCelltype_tecsgen.c` | セルCB定義・初期値 |
| `tecsgen.cfg` | OS設定ファイル（ファクトリ出力） |
| `tCelltype.h` | 外部公開型（必要な場合） |

## See Also

- [[tecs-implementation-model|実装モデル概要]] ([実装モデル概要](../concepts/tecs-implementation-model.md)) — 実装モデルの概要
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL文法詳細
- [[asp3-tecs-reference|ASP3+TECSリファレンス]] ([ASP3+TECSリファレンス](asp3-tecs-reference.md)) — 実装例（tTask等）
