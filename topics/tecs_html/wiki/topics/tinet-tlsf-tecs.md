---
title: "TINET+TECS / TLSF+TECS"
summary: "TINETをTECSでコンポーネント化した組込み向けTCP/IPプロトコルスタックと、TLSFをTECSでコンポーネント化した動的メモリアロケータの概要。"
tags: [tecs, tinet, tlsf, networking, memory-allocator, tcp-ip]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-tinet-index.md
  - raw/articles/2026-06-12-tlsf-index.md
volatility: stable
---

# TINET+TECS / TLSF+TECS

---

## TINET+TECS — TCP/IPプロトコルスタック

**TINET+TECS** は、組込み向けTCP/IPスタック「TINET」をTECSでコンポーネント化したライブラリです。

### 概要

- TCP/IPプロトコルの各層をTECSコンポーネントとして実装
- コンポーネントを結合することでネットワーク構成を設定
- TINETのコンフィグラビリティをコンポーネント化により向上

> **注意**: 本リリース時点（2016-2018）では開発中・未リリース状態です。詳細な仕様は未公開。

---

## TLSF+TECS — 動的メモリアロケータ

**TLSF+TECS** は、Two-Level Segregated Fit（TLSF）アルゴリズムによる動的メモリアロケータをTECSコンポーネントとして提供します。

### 特徴

- **タスク独立メモリ管理**: TLSFセルが内部変数として独自ヒープ領域を保持するため、タスクごとに独立したメモリ管理が可能
- **排他制御が必要**: 複数タスクで同一TLSFセルを共有する場合は排他制御を実装すること
- **実用例**: mruby on EV3RT+TECS のマルチVM機能（V2.0.1以降）

### CDL記述例（概念）

```cdl
cell tTLSF MyHeap {
    heapSize = 4096;   // ヒープサイズ（バイト）
};

celltype tMyApp {
    call sTLSF cHeap;  // TLSFアロケータ呼び口
};
cell tMyApp MyApp {
    cHeap = MyHeap.eHeap;
};
```

---

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECSコンポーネントモデル
- [[mruby-ev3rt-tecs-reference|mruby on EV3RT+TECSリファレンス]] ([EV3RTリファレンス](mruby-ev3rt-tecs-reference.md)) — TLSF使用例（マルチVM機能）
- [[implementation-reference|実装モデルリファレンス]] ([実装モデルリファレンス](implementation-reference.md)) — アロケータパターンの詳細
