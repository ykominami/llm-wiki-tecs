---
title: "セルタイプ（celltype）"
category: concept
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, celltype, cell-type, component-type, singleton, active]
aliases: [celltype, セルタイプ, TECS celltype]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSにおけるソフトウェア部品の型式（セルタイプ）の定義。セルが属する型式であり、呼び口・受け口・属性・内部変数のシグニチャや型を定義する。セルタイプコードによって振る舞いを実装する。"
---

# セルタイプ（celltype）

> セルタイプは、**ソフトウェア部品の型式**を定義するものである。セルタイプはセルタイプ名を持ち、セルが持つ各要素（呼び口・受け口・属性・内部変数）のシグニチャや型を定義する。セルの動作を実装するコード（セルタイプコード）はセルタイプごとに記述される。

## セルタイプとセルの関係

- **セルタイプ** = ソフトウェア部品の型（クラスに相当）
- **セル** = そのセルタイプのインスタンス（コンポーネントインスタンス）
- 同じセルタイプに属するセルは、同じ口・属性・変数・機能を持つ

## セルタイプが定義するもの

| 要素 | 内容 |
|------|------|
| 受け口 | 名前・対応シグニチャ |
| 呼び口 | 名前・対応シグニチャ・optional指定 |
| 属性 | 名前・型・初期値・指定子（omit等） |
| 内部変数 | 名前・型 |
| セルタイプコード | C言語による振る舞いの実装 |

## セルタイプコード

セルタイプコードはC言語で記述し、以下を含む：
- **受け口関数**: 受け口に対応する関数の実装（セルタイプ独自の処理）
- **呼び口関数呼び出し**: 呼び口を通じた他セルの機能利用
- **CBポインタ (p_cellcb)**: セル管理ブロック（CB）へのポインタ経由で属性・変数にアクセス

ファイル名は `<セルタイプ名>.c` (非シングルトン) または `<セルタイプ名>_s.c` (シングルトン) が慣例。

## 指定子

セルタイプには以下の指定子を付与できる：

| 指定子 | 意味 |
|--------|------|
| `singleton` | セルを1つに制限 |
| `active` | タスク等CPU資源割付けを伴う能動的セル |
| `prototype` | プロトタイプ宣言（実体は別で定義） |

## 複合セルタイプとの関係

[[tecs-composite-celltype|複合セルタイプ]] ([複合セルタイプ](tecs-composite-celltype.md)) は複数のセルタイプを組み合わせて新しいセルタイプを構成するもの。複合セルタイプの構成セルのいずれかがシングルトン→複合セルタイプもシングルトン、アクティブ→複合セルタイプもアクティブとなる。

## CDLでの記述

TECS CDLでのセルタイプ記述例（概念）：
```
celltype tMyCell {
    entry  tSig  eEntry;
    call   tSig  cCall;
    attr {
        int32_t count = 0;
    };
    var {
        int32_t state;
    };
};
```

## See Also

- [[tecs-cell|セル]] ([セル](tecs-cell.md)) — セルタイプのインスタンス
- [[tecs-signature|シグニチャ]] ([シグニチャ](tecs-signature.md)) — 口に対応付けられるインタフェース定義
- [[tecs-port|呼び口・受け口]] ([呼び口・受け口](tecs-port.md)) — セルタイプが定義する口
- [[tecs-composite-celltype|複合セルタイプ]] ([複合セルタイプ](tecs-composite-celltype.md)) — セルタイプの組み合わせ
- [[tecs-component-implementation|TECSコンポーネント実装]] ([TECSコンポーネント実装](../topics/tecs-component-implementation.md)) — セルタイプコードの記述規則
- [[tecs-region|リージョン]] ([リージョン](tecs-region.md)) — シングルトン属性とリージョン分割
- [[tecs-allocator|アロケータ]] ([アロケータ](tecs-allocator.md)) — アロケータの受け口側定義
- [[tecs-factory|ファクトリ]] ([ファクトリ](tecs-factory.md)) — ファクトリを定義する型式
- [[tecs-plugin|プラグイン]] ([プラグイン](tecs-plugin.md)) — スルーセルのセルタイプ
- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](../topics/tecs-component-model.md)) — モデル全体
- [[tecs-naming-conventions|名前付け規則]] ([名前付け規則](../references/tecs-naming-conventions.md)) — セルタイプ名の命名規則

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — §2.1.3「セルタイプ」§4.18「セルタイプ（CDL）」§5章「TECSコンポーネント実装」
