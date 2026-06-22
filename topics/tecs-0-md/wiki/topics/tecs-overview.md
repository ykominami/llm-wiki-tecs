---
title: "TECSの概要"
category: topic
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, toppers, embedded, component-system, overview]
aliases: [TECS Overview, TECSとは, TOPPERS Embedded Component System]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECS（TOPPERSエンベデッドコンポーネントシステム）の目的・設計方針・開発手順・設計領域の概要。組込みシステム向けコンポーネントシステムとして設計され、静的結合と関数結合を基本とする。"
---

# TECSの概要

> TECS（TOPPERS Embedded Component System）は、組込みシステムに最適なソフトウェア部品化の仕組みを提供するコンポーネントシステムである。NPO法人TOPPERSプロジェクトのコンポーネント仕様ワーキンググループが開発した。静的な生成・結合、関数結合のみ、C言語による実装を基本設計方針とし、組込みシステムの大規模化・複雑化への対処とソフトウェア部品流通の促進を主目的とする。

## 名称と由来

TECSは **TOPPERS Embedded Component System** の頭文字。「テクス」と発音する。

## 開発目的

TECS開発の動機・目的は3つ：

1. **大規模・複雑化する組込みソフトのコンポーネント構造化** — システムの見通しをよくし、検証性を高める
2. **コンポーネントモデルの規定によるソフトウェア部品仕様定義の容易化** — 部品の流通促進
3. **組込み向き分散フレームワーク等のフレームワーク実現** — マルチプロセッサ・マルチコア対応

## 想定ユーザ

- 大規模組込みシステムの開発者
- ソフトウェア部品提供者
- マルチプロセッサシステム開発者

## 設計方針

| 分野 | 方針 |
|------|------|
| コンポーネントモデル | 静的な生成と結合、関数結合のみ、すべてをコンポーネント化 |
| コンポーネント記述言語 | TECS CDL として仕様定義（インタフェース・コンポーネント定義・組上げ） |
| 実装言語 | C言語を基本、オブジェクト指向を直接は取り込まない |
| ジェネレータ | 組上げ記述からインタフェースコードを自動生成、ROM/RAM最適化 |
| フレームワーク実現 | プラグインによる分散フレームワーク・テスト支援機能 |
| 型 | サイズ明確な型（int8_t等）を推奨、C言語型との互換性確保 |

## 仕様の構成

TECS仕様は以下の4要素で構成される：

- **[[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](tecs-component-model.md))** — コンポーネントの構成と使い方を規定
- **TECSコンポーネント図** — コンポーネントモデルを図により表現
- **[[tecs-cdl|TECS CDL]] ([TECS CDL](tecs-cdl.md))** — コンポーネントの定義と組上げを正確に記述
- **[[tecs-component-implementation|TECSコンポーネント実装]] ([TECSコンポーネント実装](tecs-component-implementation.md))** — C言語による振る舞いコードの書き方

## 開発手順

標準的なTECS開発手順：

1. TECSコンポーネント図でソフトウェア構造を表現
2. [[tecs-signature|シグニチャ]] ([シグニチャ](../concepts/tecs-signature.md)) を記述
3. [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) を記述
4. 組上げ記述（セルの配置と[[tecs-join|結合]] ([結合](../concepts/tecs-join.md))）
5. TECS CDLをTECSジェネレータ（tecsgen）に通す
6. 生成されたインタフェースコード・テンプレートコードとセルタイプコードをコンパイル・リンク

## 設計領域

TECSは開発の**中流段階**（分析・設計の末期から実装・検証）で用いられる。C言語やアセンブラがシステム全体をカバーするのに対し、TECSはソフトウェア構造（コンポーネントと結合）を表すことに特化する。

UML等で分析・設計を行った後、TECSコンポーネント図→TECS CDL→実装という流れで使用する。

## 対応バージョン

TECS仕様書V1.3.0.1は、tecsgen V1.3.0.0に対応する（差異がある箇所は仕様書内に注記あり）。

## See Also

- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](tecs-component-model.md)) — コンポーネントモデルの詳細
- [[tecs-cdl|TECS CDL]] ([TECS CDL](tecs-cdl.md)) — コンポーネント記述言語の仕様
- [[tecs-cell|セル]] ([セル](../concepts/tecs-cell.md)) — TECS最小単位の定義
- [[tecs-component-implementation|TECSコンポーネント実装]] ([TECSコンポーネント実装](tecs-component-implementation.md)) — 実装規則

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — 第1章「TECSの概要」（pp.7–16）
