---
title: "TECS（組込みコンポーネントシステム）概要"
summary: "TECSのコンポーネントモデル・基本構成要素（セル・セルタイプ・シグニチャ・呼び口・受け口）と仕様体系の概要"
tags: [tecs, overview, component-model, celltype, signature]
category: concept
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-tecs-ref-overview.md
  - raw/articles/2026-06-12-tecs-ref-index.md
  - raw/articles/2026-06-12-tecs-docs-index.md
volatility: stable
---

# TECS（組込みコンポーネントシステム）概要

TECS（TOPPERS Embedded Component System）は、組込みソフトウェアをコンポーネント指向で設計・実装するためのフレームワークです。TOPPERSプロジェクトが開発し、TECS WGが維持しています。

## コンポーネントモデル

TECSは以下の基本要素からなるコンポーネントモデルを持ちます：

| 要素 | 説明 |
|------|------|
| **セル (Cell)** | コンポーネントのインスタンス。実行時の実体。 |
| **セルタイプ (Celltype)** | コンポーネントの型定義。属性・受け口・呼び口を宣言。 |
| **シグニチャ (Signature)** | コンポーネント間インタフェースの関数頭部集合。 |
| **受け口 (Entry)** | シグニチャを実装して外部に提供するポート（提供側）。 |
| **呼び口 (Call)** | シグニチャに対応する外部サービスを利用するポート（利用側）。 |
| **属性 (Attribute)** | セルの静的パラメータ（設定時に値が決まる）。 |
| **変数 (Variable)** | セルの動的状態（実行時に変化する内部状態）。 |

**結合**: 呼び口と受け口を接続することでコンポーネント間の依存関係を宣言します。一つの受け口に複数の呼び口を結合できますが、一つの呼び口が接続できる受け口は一つです。

## TECS仕様の構成

TECS仕様は以下の要素から構成されます：

1. **TECS CDL（コンポーネント記述言語）** — セルタイプ・シグニチャ・セルの構成を記述する言語
2. **TECS コンポーネント図（TCD）** — CDL組上げ記述と一対一に対応するビジュアル表記法
3. **TECS コンポーネント実装モデル** — セルタイプコードの記述方法・ファイル構成・マクロ体系
4. **tecsgen** — CDLファイルからインタフェースコードを生成するジェネレータツール

## バージョン履歴（主要新機能）

| バージョン | 新機能 |
|-----------|--------|
| V1.7.0 | MrubyInfoBridgePlugin、tecsflowコマンド |
| V1.6.1 | 実行時情報機能TECSInfo、TOPPERS/HRP3対応 |
| V1.5.0 | マルチプラグイン、新しいプラグイン指定方法、TLSFアロケータ・mrubyマルチVM対応 |
| V1.4.0 | 動的結合（SPCref_dynamic_join）、呼出し制限（restrict） |

## アクティブ / パッシブ

- **アクティブセルタイプ** (`[active]`): 受け口関数が呼ばれなくても自律的に動作（タスク、ハンドラを含む）
- **パッシブセルタイプ**: 呼び口から呼ばれたときのみ動作

## 参考リンク

- TECS WG ホームページ: https://www.toppers.jp/tecs.html
- 組込みコンポーネントシステムTECS (CodeZine): http://codezine.jp/article/detail/3805

## ライセンス

本ウィキの情報源は TECS マニュアル（Copyright (C) 2016-2019 by TOPPERS Project TECS WG）に基づきます。利用条件は TOPPERS ライセンスに準拠。詳細: `raw/articles/2026-06-12-tecs-license.md`。

## See Also

- [[cdl-language|CDL言語概要]] ([CDL言語概要](cdl-language.md)) — CDLの文法・構造
- [[tecs-implementation-model|実装モデル]] ([実装モデル](tecs-implementation-model.md)) — セルタイプコードの記述方法
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](../topics/cdl-reference.md)) — CDL詳細仕様
- [[tcd-reference|TCDリファレンス]] ([TCDリファレンス](../topics/tcd-reference.md)) — コンポーネント図記法
