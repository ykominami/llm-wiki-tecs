---
title: "TECSコンポーネントモデル"
category: topic
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, component-model, cell, signature, celltype, join, allocator]
aliases: [TECS Component Model, コンポーネントモデル]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSコンポーネントモデルの全体構造。セル・シグニチャ・セルタイプ・結合を基本とし、静的生成・静的結合・関数結合のみを原則とする。複合セルタイプ・リージョン・分散フレームワーク等の拡張モデルも含む。"
---

# TECSコンポーネントモデル

> TECSコンポーネントモデルは、TECSによるソフトウェア部品の構成と使い方を規定する。**静的生成・静的結合・関数結合のみ**を原則とし、セル（コンポーネントインスタンス）をシグニチャで定義された呼び口・受け口によって結合する。ROM化組込みシステムへの最適化を強く意識した設計である。

## 基本構成要素

TECSコンポーネントモデルの基本要素：

| 要素 | 英語 | 概要 |
|------|------|------|
| [[tecs-cell|セル]] ([セル](../concepts/tecs-cell.md)) | cell | コンポーネントインスタンス。受け口・呼び口・属性・内部変数を持つ |
| [[tecs-signature|シグニチャ]] ([シグニチャ](../concepts/tecs-signature.md)) | signature | 関数ヘッダの集合。セル間インタフェースを規定 |
| [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) | celltype | ソフトウェア部品の型式。セルの属性・口・動作を定義 |
| [[tecs-port|受け口]] ([受け口](../concepts/tecs-port.md)) | entry port | セルが機能を提供する口 |
| [[tecs-port|呼び口]] ([呼び口](../concepts/tecs-port.md)) | call port | セルが他セルの機能を利用する口 |
| [[tecs-join|結合]] ([結合](../concepts/tecs-join.md)) | join | 呼び口と受け口をつなぐ。呼び元セルで指定 |
| 属性 (attr) | attribute | ROM化可能な定数。セル生成後変更不可 |
| 内部変数 (var) | variable | 動的に変更可能なRAM変数 |

## 静的生成と静的結合

TECSは**静的**を基本とする：
- セルはコンパイル時に生成され実行モジュールに格納
- 結合はコンパイル時に確定し、実行モジュールのデータとして格納
- 現バージョンでは動的生成は未対応（将来の拡張予定）

## 拡張モデル

基本モデルの上に構築される拡張モデル：

| 拡張 | 概要 |
|------|------|
| シングルトン | セルタイプに属するセルを1つに制限 |
| アクティブ | タスク・ハンドラ等CPU資源割付けを伴うセル |
| [[tecs-composite-celltype|複合セルタイプ]] ([複合セルタイプ](../concepts/tecs-composite-celltype.md)) | 複数セルを組み合わせた新セルタイプ |
| [[tecs-factory|ファクトリ]] ([ファクトリ](../concepts/tecs-factory.md)) | セル生成時に静的APIコードを生成 |
| [[tecs-allocator|アロケータ]] ([アロケータ](../concepts/tecs-allocator.md)) | メモリ確保・解放の責任を明示 |
| [[tecs-plugin|プラグイン]] ([プラグイン](../concepts/tecs-plugin.md)) | 結合に挿入するスループラグイン機構 |
| [[tecs-region|リージョン]] ([リージョン](../concepts/tecs-region.md)) | マルチプロセッサ対応のセル配置分割 |
| [[tecs-rpc|分散フレームワーク]] ([分散フレームワーク](../concepts/tecs-rpc.md)) | RPC（リモートプロシージャコール） |

## 一対多の結合モデル

- **呼び口配列**: 配列化された呼び口。添数で呼び先セルを切替え（分流の代替）
- **受け口配列**: 配列化された受け口。添数で呼び元セルを識別
- **合流**: 複数の呼び口から1つの受け口への結合は可能
- **分流**: 1つの呼び口から複数の受け口は不可（呼び口配列で代替）

## コールバックの扱い

TECSは明示的なコールバック機構を持たない。コールバックは、受け口配列と呼び口配列を対にして実現する。動的な関数ポインタ受け渡しによるコールバック（ITRON仕様流）は動的結合に位置づけられ、現バージョンでは非対応。

## データ型とメモリ管理

- **データ型**: C言語型に直接対応。`int8_t`, `float32_t` 等サイズ明確な型を推奨
- **引数方向**: `in`, `out`, `inout`, `send`, `receive` で明示。send/receiveはアロケータ管理メモリ
- **一方向関数（oneway）**: 戻り値・出力引数なし。RPC時に非同期呼び出し可能

## See Also

- [[tecs-overview|TECSの概要]] ([TECSの概要](tecs-overview.md)) — 目的・設計方針
- [[tecs-cdl|TECS CDL]] ([TECS CDL](tecs-cdl.md)) — モデルを記述する言語
- [[tecs-cell|セル]] ([セル](../concepts/tecs-cell.md)) — コンポーネントインスタンスの詳細
- [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) — 部品型式の詳細

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — 第2章「TECSコンポーネントモデル」（pp.17–32）
