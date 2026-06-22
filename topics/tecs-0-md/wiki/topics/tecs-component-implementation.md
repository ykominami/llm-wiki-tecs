---
title: "TECSコンポーネント実装"
category: topic
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, implementation, celltype-code, c-language, entry-function, call-function]
aliases: [TECS Component Implementation, コンポーネント実装, セルタイプコード]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSにおけるコンポーネント実装（セルタイプコード）の記述規則。C言語で受け口関数・呼び口関数呼び出しを実装する。CBポインタ・FOREACH_CELLマクロ・初期化コード・ファクトリヘッダの使い方を規定する。"
---

# TECSコンポーネント実装

> TECSコンポーネント実装は、**セルの振る舞いをC言語で記述する規則**を定める。振る舞いのコードはセルタイプコードと呼ばれ、セルタイプごとに記述する。tecsgenがCDLから生成したテンプレートを元に実装する。

## 基本定義

| 用語 | 説明 |
|------|------|
| **セルタイプコード** | セルの振る舞いを実装するCファイル。セルタイプごとに1ファイル |
| **セルタイプヘッダ** | セルタイプコードが参照するヘッダ（tecsgenが生成） |
| **グローバル名** | セルタイプのグローバルシンボル名（TECSジェネレータが命名規則に従い生成） |
| **インライン受け口関数** | ヘッダに記述されるインライン実装の受け口関数 |

## セルタイプコードの記述規則

### ファイル名規則
- 非シングルトンセルタイプ: `<セルタイプ名>.c`
- シングルトンセルタイプ: `<セルタイプ名>_s.c`（慣例）
- インラインのセルタイプコード: ヘッダファイルに記述

### 受け口関数の形式

非シングルトンセルタイプの場合（セルごとにCBが存在）：
```c
ER tMyCell_eEntry_func(CELLIDX idx, int32_t val)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // p_cellcb 経由で属性・変数にアクセス
    int32_t limit = ATTR_limit;   // 属性アクセスマクロ
    VAR_count++;                  // 内部変数アクセスマクロ
    return E_OK;
}
```

受け口配列の場合は `CELLIDX idx` に加えて添数 `id_x` も引数に取る。

### CBポインタ (p_cellcb)

- **CB (Control Block)**: セル管理ブロック。属性・変数を保持する構造体
- **INIB (Initialization Block)**: ROM化時の初期値ブロック（ROMに配置）
- `GET_CELLCB(idx)` マクロで idx からポインタを取得
- シングルトンの場合は idx 不要

### 呼び口関数の呼び出し

```c
// 呼び口 cCall のシグニチャ関数を呼ぶ
ER ret = cCall_func(arg1);       // 非シングルトン
// または
ER ret = cCall_func(idx, arg1);  // 受け口関数内（idx引き継ぎ）
```

呼び口配列の場合は添数も指定する。

## 初期化コード

tecsgenは各セルタイプのセルを初期化するコードを自動生成する。初期化コードは：
- CBの初期化（INIB→CBのコピーまたは個別初期化）
- アロケータの初期化等

## FOREACH_CELLマクロ

シングルトンでないセルタイプにおいて、そのセルタイプに属するすべてのセルに対して処理を行うためのマクロ。多重使用も可能（ネスト可）。

```c
FOREACH_CELL(idx, tMyCell)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // 各セルへの処理
}
END_FOREACH_CELL;
```

## 名前付け規則

[[tecs-naming-conventions|名前付け規則]] ([名前付け規則](../references/tecs-naming-conventions.md)) に従い：
- 接頭文字でスコープや型を表す（`p_` = ポインタ, `ATTR_` = 属性, `VAR_` = 変数等）
- セルタイプ名は `t` 接頭辞が推奨

## See Also

- [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) — セルタイプコードの対象
- [[tecs-port|呼び口・受け口]] ([呼び口・受け口](../concepts/tecs-port.md)) — 受け口関数・呼び口関数
- [[tecs-factory|ファクトリ]] ([ファクトリ](../concepts/tecs-factory.md)) — ファクトリヘッダの記述
- [[tecs-naming-conventions|名前付け規則]] ([名前付け規則](../references/tecs-naming-conventions.md)) — グローバル名の命名規則
- [[tecs-cdl|TECS CDL]] ([TECS CDL](tecs-cdl.md)) — 実装のベースとなるCDL
- [[tecs-overview|TECSの概要]] ([TECSの概要](tecs-overview.md)) — 開発手順における実装の位置づけ

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — 第5章「TECSコンポーネント実装」（pp.129–142）付録A「名前付け規則」付録D「TECSジェネレータの出力」
