---
title: "TINET+TECS / TLSF+TECS 概要"
summary: "TINET（TCP/IPプロトコルスタック）とTLSF（動的メモリアロケータ）をTECSでコンポーネント化した実装の概要。各コンポーネント構成と使用方法。"
tags: [tecs, tinet, tlsf, tcp-ip, memory-allocator, network]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: moderate
---

# TINET+TECS / TLSF+TECS 概要

ソース: TECS Documentation Chapter 11 (TINET) / Chapter 12 (TLSF)。

---

## TINET+TECS (Chapter 11)

### 概要

TINET+TECS は「TINET」を TECS でコンポーネント化した組込み向け TCP/IP プロトコルスタックです。コンポーネント化することで、TINET のコンフィグラビリティを向上させています。

TCP/IP プロトコルの各層をコンポーネント化しており、コンポーネントをそれぞれ結合することでコンフィグレーションを行います。

> **開発状況**: 開発中（未リリース）

### コンポーネント構成

TCP/IP 各層が TECS コンポーネントとして定義されています：

- **ネットワーク層コンポーネント** — IP 処理
- **トランスポート層コンポーネント** — TCP/UDP 処理
- **ソケットコンポーネント** — アプリケーションインタフェース

### 使用目的

- TINET のコンフィグラビリティ向上
- コンポーネント結合によるプロトコルスタックのカスタマイズ

---

## TLSF+TECS (Chapter 12)

### 概要

TLSF+TECS は「TLSF」（Two-Level Segregated Fit）を TECS でコンポーネント化した動的メモリアロケータです。

TLSF コンポーネントは、内部変数として独自のヒープ領域を保持しているため、**タスクごとに独立してメモリ管理**を行えます。

### 特徴

- タスクごとに独立したヒープ領域
- TECS セルとして管理されるため、コンポーネント指向でメモリ管理が可能
- TLSFアロケータはアロケータとして mruby のマルチ VM 対応にも使用（V1.5.0 以降）

### コンポーネント構成例

```cdl
cell tTLSFMemoryPool MyPool {
    heapSize = 4096;
};
```

---

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
- [[asp3-tecs-reference|ASP3+TECSリファレンス]] ([ASP3+TECSリファレンス](asp3-tecs-reference.md)) — カーネルオブジェクト
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL文法
