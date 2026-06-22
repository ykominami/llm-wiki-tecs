---
title: "複合セルタイプ（composite celltype）"
category: concept
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, composite-celltype, composite, celltype, inner-cell]
aliases: [composite celltype, 複合セルタイプ, composite]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSにおける複合セルタイプの定義。複数のセルを組み合わせた新しいセルタイプを生成する。内部セルを持ち、属性・呼び口・受け口を外部に公開して内部セルと結合する。"
---

# 複合セルタイプ（composite celltype）

> 複合セルタイプは、**複数のセルを組み合わせて複合機能を備えた新しいセルタイプを生成**するものである。複合セルタイプの内部のセルを**内部セル**と呼び、複合セルタイプから生成されるセルを**複合セル**と呼ぶ。

## 構成

複合セルタイプは以下を持つ：

| 要素 | 説明 |
|------|------|
| 属性 | 外部から設定可能な定数値。内部セルに結合 |
| 呼び口 | 外部公開の呼び口。内部セルの呼び口または受け口に結合 |
| 受け口 | 外部公開の受け口。内部セルの受け口に接続 |
| 内部セル | 複合セルを構成するセルのインスタンス |

複合セルタイプに属するセルは、複合セルタイプを構成するセルのコピーとして展開される。

## シングルトンとアクティブの伝播

| 条件 | 結果 |
|------|------|
| 内部セルのいずれかがシングルトンセルタイプに属する | 複合セルタイプもシングルトン |
| 内部セルのいずれかがアクティブセルタイプに属する | 複合セルタイプもアクティブ |
| アクティブな複合セルタイプに1つもアクティブな内部セルがない | 誤り |

## 外部結合と内部結合

- **外部結合**: 複合セルタイプの外部から、その複合セルの呼び口を別のセルの受け口に結合する
- **内部結合**: 複合セルタイプ内部で、内部セル間または内部セルと外部口の間を結合する

アロケータを複合セルタイプ内で利用する場合も、外部結合と内部結合の別で扱いが異なる。

## CDLでの記述

```
composite tMyComposite {
    entry tSig eSig;
    call  tSig cSig;
    attr  { int32_t val = 0; };
    
    cell tInner1 cInner1 {
        cCall = cInner2.eEntry;
    };
    cell tInner2 cInner2 {};
    
    composite.cSig = cInner1.cSig;   // 外部呼び口を内部セルに接続
    cInner2.eSig => composite.eSig;  // 外部受け口を内部セルに接続
};
```

## See Also

- [[tecs-celltype|セルタイプ]] ([セルタイプ](tecs-celltype.md)) — 複合セルタイプの基礎
- [[tecs-cell|セル]] ([セル](tecs-cell.md)) — 内部セルの単位
- [[tecs-join|結合]] ([結合](tecs-join.md)) — 内部・外部の結合
- [[tecs-region|リージョン]] ([リージョン](tecs-region.md)) — 複数シングルトンとの関連
- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](../topics/tecs-component-model.md)) — モデル全体
- [[tecs-allocator|アロケータ]] ([アロケータ](tecs-allocator.md)) — 複合セルタイプ内のアロケータ

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — §2.8「複合セルタイプのモデル」§4.26–4.29「複合セルタイプ（CDL）」
