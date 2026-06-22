---
title: "TECS コンポーネント実装モデル"
category: concepts
tags: [tecs, implementation-model, celltype-code, cb, cellidx, macro, singleton, foreach-cell, allocator]
summary: "TECS コンポーネント実装モデルのガイド。受け口関数・呼び口関数の記述形式、CELLIDX / CELLCB パターン、非シングルトン / シングルトンの違い、短縮形マクロと通常形マクロの一覧を含む。"
confidence: high
volatility: cold
verified: 2026-05-19
created: 2026-05-06
updated: 2026-05-19
sources:
  - raw/articles/2026-05-06-tecs-implementation-model.md
  - raw/articles/2026-05-19-imp-celltype-code-detail.md
  - raw/articles/2026-05-19-imp-macros-detail.md
---

# TECS コンポーネント実装モデル

セルタイプコードはコンポーネントの振る舞いを記述する C（または C++）ファイル。受け口関数の実装が中心。

## ファイル構成

| ファイル | 内容 |
|---------|------|
| `tCelltype.c` | 非インライン実装 |
| `nNS_tCelltype_inline.h` | インライン実装 |
| `tCelltype_tecsgen.h` | 自動生成ヘッダ（必須インクルード） |

## 受け口関数の形式

### 非シングルトン

```c
ER eEntry_func1(CELLIDX idx, int32_t inval, int32_t *outval)
{
    CELLCB *p_cellcb;
    if (VALID_IDX(idx)) {
        p_cellcb = GET_CELLCB(idx);
    } else {
        return(E_ID);
    }
    *outval = inval - ATTR_attribute;
    return E_OK;
}
```

- `CELLIDX idx` — 第1引数（必須）
- `CELLCB *p_cellcb` — CB ポインタ（変数名・型ともに固定）
- `VALID_IDX()` / `GET_CELLCB()` — マクロ名も固定

### シングルトン

```c
ER eEntry_func1(int32_t inval, int32_t *outval)
{
    *outval = inval - ATTR_attribute;
    return E_OK;
}
```

`idx` 引数なし。CB ポインタ取得も不要。

### 受け口配列

2番目の引数に添数 `int_t subscript` が追加される:

```c
ER eEntry_func1(CELLIDX idx, int_t subscript, int32_t inval, int32_t *outval)
```

## 呼び口関数の形式

```c
ER cCall_func1(int32_t inval, int32_t *outval)      // 非配列
ER cCall_func1(int_t subscript, int32_t inval, ...)  // 配列
```

配列のサイズは `NCP_cCall` マクロで取得。

## アクセス可能な要素

| 要素 | 記述 |
|------|------|
| 呼び口関数 | `cCall_func1(...)` |
| 属性 | `ATTR_属性名` |
| 内部変数 | `VAR_変数名` |

## マクロ一覧

### 短縮形マクロ（`p_cellcb` 定義が前提）

| マクロ | 用途 |
|--------|------|
| `VALID_IDX(idx)` | IDX の正当性チェック |
| `GET_CELLCB(idx)` | セル CB を得る |
| `ATTR_属性名` | 属性へのアクセス |
| `VAR_変数名` | 内部変数へのアクセス |
| `cCall_func(...)` | 呼び口関数の呼び出し |
| `eEntry_func(...)` | 受け口関数の呼び出し |
| `NCP_cCall` | 呼び口配列のサイズ |
| `FOREACH_CELL(p_cellcb)` | 全セルの反復処理 |
| `TEST_OPTIONAL_CP_cCall()` | オプショナル呼び口の結合確認 |

### 通常形マクロ（他セルからのアクセス用）

セルタイプ名プレフィックス付き:

| マクロ | 用途 |
|--------|------|
| `tCelltype_VALID_IDX(idx)` | IDX の正当性チェック |
| `tCelltype_GET_CELLCB(idx)` | セル CB を得る |
| `tCelltype_ATTR_属性名(p_cellcb)` | 属性へのアクセス |
| `tCelltype_VAR_変数名(p_cellcb)` | 内部変数へのアクセス |
| `tCelltype_eEntry_func(...)` | 受け口関数の呼び出し |
| `N_CP_cCall` | 呼び口配列のサイズ（通常形） |

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — CDL の構文（セルタイプ定義）
- [[implementation-patterns]] ([実装パターン](concepts/implementation-patterns.md)) — INITIALIZE_TECS/factory/FOREACH/アロケータ/ファイル構成の詳細
- [[advanced-cdl-features]] ([CDL 高度機能](concepts/advanced-cdl-features.md)) — restrict/動的結合の実装側コード
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS のコンポーネントモデル・バージョン履歴
- [[cdl-naming-conventions]] ([CDL 命名規則](references/cdl-naming-conventions.md)) — ATTR_/VAR_/NCP_ マクロ名の命名規則（接頭文字・キャメルケース）
- [[tecsgen-commands]] ([tecsgen コマンド](references/tecsgen-commands.md)) — tecsgen / tecsmerge コマンド
