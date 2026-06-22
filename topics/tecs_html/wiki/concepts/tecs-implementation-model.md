---
title: "TECSコンポーネント実装モデル概要"
summary: "TECSコンポーネントをCコードで実装する方法の概要。ユーザー/システム実装モデル・セルタイプコード・マクロ体系・ファクトリ・初期化コードの役割。"
tags: [tecs, implementation, celltype-code, macros, factory, overview]
category: concept
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-imp-ref-index.md
  - raw/articles/2026-06-12-imp-ref-overview.md
  - raw/articles/2026-06-12-imp-ref-celltype-code.md
volatility: stable
---

# TECSコンポーネント実装モデル概要

TECSコンポーネント実装モデルは、CDLで宣言されたセルタイプをCコードで実装する方法を定義します。

## 実装モデルの種類

| モデル | 説明 |
|--------|------|
| **ユーザー実装モデル** | アプリケーション開発者が記述するセルタイプコード（受け口関数の実装） |
| **システム実装モデル** | tecsgenが自動生成するコード（呼び口関数・マクロ定義・初期化コード） |

## セルタイプコード

**セルタイプコード**はコンポーネントの振る舞いを記述するC言語ファイルです。

### ファイル構成

| ファイル | 内容 |
|---------|------|
| `tCelltype.c` | 非インライン受け口関数（セルタイプ名 + `.c`） |
| `tCelltype_inline.h` | インライン受け口関数（セルタイプ名 + `_inline.h`） |
| `tCelltype_tecsgen.h` | tecsgen生成セルタイプヘッダ（自動生成・インクルード対象） |

セルタイプコードは `#include "tCelltype_tecsgen.h"` からセルタイプヘッダをインクルードして使用します。

### 受け口関数の命名

```c
// 非シングルトンの場合
ER eEntry_funcName(CELLIDX idx) {
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // ...
}

// シングルトンの場合
ER eEntry_funcName(void) {
    // ...
}
```

## マクロ体系

| マクロ（短縮形） | 説明 |
|----------------|------|
| `GET_CELLCB(idx)` | セルCBポインタを得る |
| `ATTR_attributeName` | 属性値へのアクセス |
| `VAR_variableName` | 変数値へのアクセス |
| `VALID_IDX(idx)` | IDXの正当性チェック |
| `OPTIONAL_CALL_PORT_IS_JOINED(cPort)` | オプショナル呼び口の結合確認 |
| `cPort_funcName(args...)` | 呼び口関数の呼び出し |
| `N_CALL_ARRAY(cPortArray)` | 呼び口配列の大きさ |

## ファクトリ

**ファクトリ (factory)** はCDL内に記述し、tecsgenが静的API記述やコンフィギュレーションファイルへの出力を生成する仕組みです。

```cdl
factory {
    write("tecsgen.cfg",
      "CRE_TSK(%s, { %s, $cbp$, tTask_start, %s, %s, NULL });",
              id, attribute, priority, stackSize);
};
```

生成例（ASP3+TECS の tTask）:
```c
CRE_TSK(TSKID_tTask_MyTask, { TA_ACT, &tTask_CB_tab[0], tTask_start, 42, 1024, NULL });
```

## 初期化コード

`[call] sInitialize cInitialize` に対応する初期化受け口関数は、OS起動時に一度だけ呼ばれる初期化処理を記述します。

## アロケータ

アロケータは、呼び口から受け口へのポインタ受け渡しに使われるメモリ確保機構です。TLSFアロケータとの組み合わせで動的メモリ管理が可能になります。

## FOREACH_CELL マクロ

複数のセルを一括処理する際に使用します：

```c
FOREACH_CELL(idx, p_cellcb) {
    // セルごとの処理
} END_FOREACH_CELL;
```

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](tecs-overview.md)) — コンポーネントモデル全体
- [[cdl-language|CDL言語概要]] ([CDL言語概要](cdl-language.md)) — CDLの文法
- [[implementation-reference|実装モデル詳細リファレンス]] ([実装モデル詳細リファレンス](../topics/implementation-reference.md)) — 全仕様詳細
