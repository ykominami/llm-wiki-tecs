---
title: "TECS プラグインリファレンス"
source: "https://tecs-docs.readthedocs.io/ja/latest/tecs/Plugin.html"
type: articles
ingested: 2026-05-06
tags: [tecs, tecsgen, plugin, rpc, mruby, trace, kernel, c-interface, autosar]
summary: "tecsgen プラグイン一覧。カーネル対応（ATK1/HRP2/ASP3）、mruby ブリッジ（MrubyBridgePlugin 等3種）、トレース（TracePlugin/TLVTracePlugin）、RPC（Transparent/Opaque/Shared RPC 4種）、C インタフェース（C2TECS/TECS2C）の5カテゴリ17プラグイン。大部分は未記載（to be written）。MrubyInfoBridgePlugin のみ別ページで詳細ドキュメントあり。"
---

# TECS プラグインリファレンス

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/Plugin.html

## 概要

tecsgen が提供するプラグイン一覧。プラグインは CDL `[plugin]` 指定子で呼び出し、セルタイプやセルのコード生成を拡張する仕組み。

## プラグインカテゴリと一覧

### 1. カーネル対応プラグイン（Kernel Support Plugins）

| プラグイン名 | 説明 | 状態 |
|---|---|---|
| **ATK1Plugin** | AUTOSAR OS (ATK1) 対応プラグイン | ドキュメント未記載 |
| **HRP2Plugin** | TOPPERS/HRP2 カーネル対応プラグイン | ドキュメント未記載 |
| **ASP3 NotifierPlugin** | ASP3 通知機能対応プラグイン | ドキュメント未記載 |

### 2. mruby ブリッジプラグイン（mruby Bridge Plugins）

| プラグイン名 | 説明 | 状態 |
|---|---|---|
| **MrubyBridgePlugin** | mruby ↔ TECS ブリッジ | ドキュメント未記載 |
| **Mruby2CBridgePlugin** | mruby → C ブリッジ | ドキュメント未記載 |
| **MrubyInfoBridgePlugin** | mruby 情報ブリッジ（詳細ドキュメントあり） | [別ページ参照](https://tecs-docs.readthedocs.io/ja/latest/tecs/MrubyInfoBridgePlugin.html) |

MrubyInfoBridgePlugin は TECS V1.7.0 で追加された新機能。mruby インタプリタに対して TECS コンポーネント情報を提供するブリッジプラグイン。

### 3. トレースプラグイン（Trace Plugins）

| プラグイン名 | 説明 | 状態 |
|---|---|---|
| **TracePlugin** | 通常トレース | ドキュメント未記載 |
| **TLVTracePlugin** | TLV（Tag-Length-Value）形式トレース | ドキュメント未記載 |

### 4. RPC プラグイン（RPC Plugins）

| プラグイン名 | 説明 | 状態 |
|---|---|---|
| **TransparentRPCPlugin** | 透過的 RPC（呼び出し元・先コードに変更なし） | ドキュメント未記載 |
| **OpaqueRPCPlugin** | 不透過 RPC | ドキュメント未記載 |
| **SharedRPCPlugin** | 共有メモリ経由 RPC | ドキュメント未記載 |
| **SharedOpaqueRPCPlugin** | 共有メモリ経由・不透過 RPC | ドキュメント未記載 |

### 5. C インタフェースプラグイン（C Interface Plugins）

| プラグイン名 | 説明 | 状態 |
|---|---|---|
| **C2TECSPlugin** | C コード → TECS セル変換プラグイン | ドキュメント未記載 |
| **TECS2CPlugin** | TECS セル → C コード変換プラグイン | ドキュメント未記載 |

## まとめ

| カテゴリ | プラグイン数 | ドキュメント済み |
|---|---|---|
| カーネル対応 | 3 | 0 |
| mruby ブリッジ | 3 | 1（MrubyInfoBridgePlugin のみ） |
| トレース | 2 | 0 |
| RPC | 4 | 0 |
| C インタフェース | 2 | 0 |
| **合計** | **14** | **1** |

※ 実際には ATK1Plugin, HRP2Plugin, ASP3 NotifierPlugin を含めると 17 プラグイン。ほとんどのプラグインは "to be written" 状態。

## 備考

- MrubyInfoBridgePlugin の詳細: https://tecs-docs.readthedocs.io/ja/latest/tecs/MrubyInfoBridgePlugin.html
- RPC プラグインは TCD（TECS コンポーネント図）の RPC 記法（二重線接続）と密接に関連
- C インタフェースプラグインは既存 C コードの TECS 統合に使用
