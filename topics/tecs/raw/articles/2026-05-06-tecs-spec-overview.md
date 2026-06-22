---
title: "組込みコンポーネントシステム TECS 仕様"
source: "https://tecs-docs.readthedocs.io/ja/latest/tecs/TECSref.html"
type: articles
ingested: 2026-05-06
tags: [tecs, specification, component-model, cdl, tcd, tecsgen, version-history, dynamic-binding, restrict, mruby, hrp3, tlsf]
summary: "TECS 仕様リファレンスマニュアルの概要ページ。コンポーネントモデル・TCD・CDL・実装モデル・ジェネレータの構成と、V1.4.0〜V1.7.0 の新機能（動的結合、呼び口制限、マルチプラグイン、TECSInfo、mruby マルチVM対応等）を記載。"
---

# 組込みコンポーネントシステム TECS 仕様

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tecs/TECSref.html

## 概要

本書は TECS 仕様のリファレンスマニュアル。当初は別途の仕様書として作成されていたが更新が中断したため、本マニュアルに再編成された。

TECS 仕様は以下のドキュメントから構成される:

| ドキュメント | 状態 |
|-------------|------|
| TECS コンポーネントモデルリファレンスマニュアル | 開発中 |
| TECS コンポーネント図（TCD）リファレンスマニュアル | 公開済 |
| CDL（Component Description Language）リファレンスマニュアル | 公開済 |
| TECS コンポーネント実装モデルリファレンスマニュアル | 公開済 |
| ジェネレータコード出力リファレンスマニュアル | 開発中 |

マニュアルの他の部分は主に TECS V1.3.1.0（2016年1月）に対応している。

## バージョン別新機能

### TECS V1.7.0 の新機能

- **MrubyInfoBridgePlugin** プラグインリファレンス追加
- **tecsflow** コマンドリファレンス追加

### TECS V1.6.1 の新機能

- **TECSInfo** — 実行時情報機能
- **TOPPERS/HRP3 対応**
- ※ リファレンスマニュアルは未更新。TOPPERS/HRP3 関連資料は SlideShare を参照

### TECS V1.5.0 の新機能

- **マルチプラグイン** — 複数プラグインの同時使用サポート
- **新しいプラグイン指定方法** — プラグイン仕様の改訂
- **複合セルタイプ（composite）プラグイン** — 複合セルタイプに対するプラグイン機能
- **TLSF アロケータ** — mruby のマルチ VM 対応

### TECS V1.4.0 の新機能（2016年11月）

- **動的結合（Dynamic Binding）** — コンポーネント間の動的な接続
- **呼び口制限（restrict）** — 呼び口の使用制限機能

## 関連ドキュメント

- [CDL リファレンス](https://tecs-docs.readthedocs.io/ja/latest/tecs/CDLref.html)
- [コンポーネント図（TCD）](https://tecs-docs.readthedocs.io/ja/latest/tecs/TCDref_index.html)
- [実装モデル](https://tecs-docs.readthedocs.io/ja/latest/tecs/IMPref.html)
- [プラグインリファレンス](https://tecs-docs.readthedocs.io/ja/latest/tecs/Plugin.html)
- [コマンドリファレンス](https://tecs-docs.readthedocs.io/ja/latest/tecs/CMDref.html)
