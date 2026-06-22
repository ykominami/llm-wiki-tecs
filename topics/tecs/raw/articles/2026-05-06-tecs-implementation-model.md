---
title: "TECS コンポーネント実装モデルリファレンス"
source: "https://tecs-docs.readthedocs.io/ja/latest/tecs/IMPref_index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, implementation-model, celltype-code, cb, idx, macro, factory, allocator, foreach-cell, singleton, reception-port, call-port]
summary: "TECS コンポーネント実装モデルのリファレンス。セルタイプコードの記述方法（受け口関数・呼び口関数・CB取得・属性・変数）、非シングルトン/シングルトンの違い、マクロ一覧（短縮形・通常形）、ファクトリ、アロケータ、FOREACH_CELLマクロ、ファイル命名規則を網羅。"
---

# TECS コンポーネント実装モデルリファレンス

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/IMPref_index.html  
**対応バージョン**: TECS Generator V1.3.1.0

## 概要

TECS コンポーネント実装モデルは2つのモデルから成る:

| モデル | 内容 |
|--------|------|
| **ユーザー実装モデル** | TECS コンポーネントの振る舞いコードの実装方法 |
| **システム実装モデル** | TECS ジェネレータが生成するコードの仕様（※執筆中） |

---

## セルタイプコード（IMPref_ctc.html）

セルタイプコードはコンポーネントの振る舞いを記述するもの。受け口関数の実装が中心。

### 使用言語・ファイル構成

- **言語**: C（C++ も可。ただし外部名は C 言語規約に従うこと）
- **ファイル名**: `tCelltype.c`（非インライン）、`nNS_tCelltype_inline.h`（インライン）
- **必須インクルード**: `#include "tCelltype_tecsgen.h"`

### アクセス可能な要素

| 要素 | アクセス方法 |
|------|------------|
| 呼び口関数 | `cCall_func1(...)` |
| 属性 | `ATTR_属性名` |
| 内部変数 | `VAR_変数名` |

### 受け口関数の形式

#### 非シングルトン

```c
ER eEntry_func1(CELLIDX idx, int32_t inval, int32_t *outval)
```

CB ポインタの取得が必要:

```c
CELLCB *p_cellcb;
if (VALID_IDX(idx)) {
    p_cellcb = GET_CELLCB(idx);
} else {
    return(E_ID);
}
```

変数名 `p_cellcb`、型 `CELLCB`、マクロ `VALID_IDX()` / `GET_CELLCB()` は必須（変更不可）。

#### シングルトン

```c
ER eEntry_func1(int32_t inval, int32_t *outval)
```

`idx` 引数なし。CB ポインタ取得も不要。

#### 受け口配列

2番目の引数に配列の添数 `int_t subscript` が追加される:

```c
ER eEntry_func1(CELLIDX idx, int_t subscript, int32_t inval, int32_t *outval)
```

### 呼び口関数の形式

```c
ER cCall_func1(int32_t inval, int32_t *outval)        // 非配列
ER cCall_func1(int_t subscript, int32_t inval, ...)   // 配列
```

配列のサイズは `NCP_cCall` マクロで取得。

### 非シングルトン実装例

```c
ER eEntry_func1(CELLIDX idx, int32_t inval, int32_t *outval) {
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

### シングルトン実装例

```c
ER eEntry_func1(int32_t inval, int32_t *outval) {
    *outval = inval - ATTR_attribute;
    return E_OK;
}
```

---

## マクロ一覧（IMPref_macros.html）

### 短縮形マクロ（`p_cellcb` ポインタの定義が前提）

| マクロ | 用途 |
|--------|------|
| `VALID_IDX(idx)` | IDX の正当性チェック |
| `GET_CELLCB(idx)` | セル CB を得る |
| `ATTR_属性名` | 属性へのアクセス |
| `VAR_変数名` | 内部変数へのアクセス |
| `cCall_func(...)` | 呼び口関数の呼び出し |
| `eEntry_func(...)` | 受け口関数の呼び出し |
| `NCP_cCall` | 呼び口配列のサイズ取得 |
| `FOREACH_CELL(p_cellcb)` | 全セルの反復処理 |
| `TEST_OPTIONAL_CP_cCall()` | オプショナル呼び口の結合確認 |

### 通常形マクロ（セルタイプ名プレフィックス付き、他セルからのアクセス用）

| マクロ | 用途 |
|--------|------|
| `tCelltype_VALID_IDX(idx)` | IDX の正当性チェック |
| `tCelltype_GET_CELLCB(idx)` | セル CB を得る |
| `tCelltype_ATTR_属性名(p_cellcb)` | 属性へのアクセス |
| `tCelltype_VAR_変数名(p_cellcb)` | 内部変数へのアクセス |
| `tCelltype_eEntry_func(...)` | 受け口関数の呼び出し |
| `N_CP_cCall` | 呼び口配列のサイズ取得（通常形） |

---

## 初期化コード（IMPref_initialize.html）

セルの初期化処理。（詳細は別ページ）

---

## ファクトリ（IMPref_factory.html）

コンフィギュレーション生成用。設定ファイルとファクトリヘッダの生成。（詳細は CDL リファレンスの factory 記述を参照）

---

## FOREACH_CELL マクロ（IMPref_foreach.html）

全セルを反復処理するマクロ。複数 FOREACH_CELL の入れ子も可能。

---

## セルタイプコードでのアロケータ（IMPref_allocator.html）

| アロケータ種別 | 説明 |
|------------|------|
| アロケータ呼び口 | アロケータのインターフェース |
| 具体的なアロケータ使用例 | 実装パターン |
| リレーアロケータ | 中継アロケータの実装 |

---

## セクション構成（IMPref_index.html）

| セクション | サブページ |
|-----------|---------|
| ユーザー実装モデルとシステム実装モデル | IMPref.html |
| セルタイプコード | IMPref_ctc.html |
| 初期化コード | IMPref_initialize.html |
| ファクトリ | IMPref_factory.html |
| FOREACH_CELL マクロ | IMPref_foreach.html |
| セルタイプコードでのアロケータ | IMPref_allocator.html |
| マクロ | IMPref_macros.html |
| ファイルの一覧 | IMPref_files.html |
