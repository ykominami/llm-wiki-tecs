---
title: "TECSコンポーネント実装モデル リファレンス"
summary: "セルタイプコードの実装方法、ファイル構成、受け口関数の形式、マクロ体系（ATTR_/VAR_/GET_CELLCB）、ファクトリ、初期化コード、アロケータの完全リファレンス。"
tags: [tecs, implementation, celltype-code, macros, factory, allocator, foreach-cell]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# TECSコンポーネント実装モデル リファレンス

TECSジェネレータ V1.3.1.0 対応。セルタイプコードの記述方法とtecsgen生成コードの仕様。ソース: TECS Documentation Chapter 6。

## ユーザー実装モデル / システム実装モデル (6.1)

| 種類 | 記述者 | 内容 |
|------|--------|------|
| **ユーザー実装モデル** | アプリ開発者 | 受け口関数の実装（振る舞い） |
| **システム実装モデル** | tecsgenが自動生成 | 呼び口関数・マクロ・初期化コード |

ユーザー実装モデルの構成: セルタイプコード / 初期化コード / FOREACH_CELL マクロ / ファクトリ / アロケータ / マクロ

## セルタイプコード (6.2)

### ファイル構成 (6.2.3, 6.2.4)

| ファイル名 | 内容 |
|-----------|------|
| `tCelltype.c` | 非インライン受け口関数 |
| `tCelltype_inline.h` | インライン受け口関数 |
| `tCelltype_tecsgen.h` | tecsgen生成ヘッダ（自動生成・必須インクルード） |
| `tCelltype_tecsgen.c` | tecsgenが生成するセルCB定義・初期値 |

ネームスペース `nNS::tCelltype` の場合: `nNS_tCelltype.c`、`nNS_tCelltype_inline.h`

### ファイルの先頭 (6.2.6)

```c
#include "tCelltype_tecsgen.h"   // 必須
```

他のセルタイプのヘッダをインクルードすることは不可。

### 参照できるもの (6.2.7)

セルタイプコード内から参照できるもの（自セルタイプのもののみ）：
- **呼び口関数** (`cCall_funcName(args...)`)
- **属性** (`ATTR_attributeName`)
- **内部変数** (`VAR_variableName`)

## 受け口関数の実装

### 非シングルトンセルタイプ

```c
// CDL: celltype tCelltype { entry sSignature eEntry; };
// signature: ER func1([in] int32_t inval, [out] int32_t *outval);

ER eEntry_func1(CELLIDX idx, int32_t inval, int32_t *outval)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // ATTR_xxx、VAR_xxx でアクセス
    return E_OK;
}
```

### シングルトンセルタイプ

```c
// [singleton] celltype tCelltype { ... };
ER eEntry_func1(int32_t inval, int32_t *outval)
{
    // idx引数なし
    return E_OK;
}
```

## マクロ体系

| マクロ | 説明 |
|--------|------|
| `GET_CELLCB(idx)` | セルCBポインタを得る |
| `ATTR_name` | 属性へのアクセス（`p_cellcb->attr.name` 展開） |
| `VAR_name` | 変数へのアクセス |
| `VALID_IDX(idx)` | IDXの正当性チェック |
| `OPTIONAL_CALL_PORT_IS_JOINED(cPort)` | オプショナル呼び口の結合確認 |
| `cPort_funcName(args...)` | 呼び口関数の呼び出し |
| `cPortArray_funcName(subscript, args...)` | 呼び口配列の呼び出し |
| `N_CALL_ARRAY(cPortArray)` | 呼び口配列の大きさ |

## ファクトリ (CDL内)

ファクトリはCDL内に記述し、tecsgenが静的API記述を生成する仕組み：

```cdl
factory {
    write("tecsgen.cfg",
      "CRE_TSK(%s, { %s, $cbp$, tTask_start, %s, %s, NULL });",
              id, attribute, priority, stackSize);
};
```

変数: `id`（セルID）、`$id$`（識別子）、`$cell$`（セル名）、`$cbp$`（CBポインタ）

## 初期化コード

`[call] sInitialize cInitialize` のついた受け口関数はOS起動時に一度だけ呼ばれる：

```c
void eInitialize_main(CELLIDX idx) {
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // 初期化処理
}
```

## FOREACH_CELL マクロ

全セルを処理するマクロ：

```c
FOREACH_CELL(idx, p_cellcb) {
    // セルごとの処理
} END_FOREACH_CELL;
```

## アロケータ

send/receive 指定された引数のメモリ確保機構。TLSFアロケータとの組み合わせで動的メモリ管理が可能。

## tecsgen生成ファイル一覧

| ファイル | 説明 |
|---------|------|
| `gen/global_tecsgen.h` | グローバルヘッダ（`INITIALZE_TECS()`含む） |
| `gen/CELLTYPE_tecsgen.h` | セルタイプヘッダ（マクロ・型定義） |
| `gen/CELLTYPE_tecsgen.c` | セルCB定義・初期値 |
| `gen/SIGNATURE_tecsgen.h` | シグニチャヘッダ |
| `gen/CELLTYPE_templ.c` | セルタイプコードテンプレート |
| `gen/tecsgen.cfg` | ファクトリ出力（OS設定ファイル） |

## See Also

- [[tecs-implementation-model|実装モデル概要]] ([実装モデル概要](../concepts/tecs-implementation-model.md)) — 概要
- [[tecsgen-reference|tecsgenリファレンス]] ([tecsgenリファレンス](../references/tecsgen-reference.md)) — コマンドラインオプション
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL文法
