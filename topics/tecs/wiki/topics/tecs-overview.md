---
title: "TECS（TOPPERSコンポーネントシステム）概要"
category: topics
tags: [tecs, toppers, component-model, overview, version-history, tecs-wg, cdl, tecsgen, rtos]
summary: "TECS の概要・アーキテクチャ・ドキュメント構成・バージョン履歴・WG 体制のまとめ。コンポーネントモデル・TCD・CDL・実装モデル・ジェネレータの5要素と V1.4.0〜V1.7.0 の主要変更点を含む。"
confidence: high
volatility: warm
verified: 2026-05-19
created: 2026-05-06
updated: 2026-05-19
sources: [raw/articles/2026-05-06-tecs-spec-overview.md, raw/articles/2026-05-06-tecs-license-and-wg.md, raw/articles/2026-05-06-tecs-readthedocs-index.md, raw/articles/2026-05-06-tecs-reference-manual-index.md]
---

# TECS（TOPPERSコンポーネントシステム）概要

TECS（TOPPERS Component System）は組み込みシステム向けのコンポーネントフレームワーク。TOPPERS プロジェクトの TECS WG が開発・維持管理している。

## 主要コンセプト

TECS はコンポーネント間の接続を **CDL（Component Description Language）** で記述し、**tecsgen** がセルタイプ実装用の C コードを生成する。

| 要素 | 説明 |
|------|------|
| **コンポーネント（セル）** | 機能の実装単位。セルタイプのインスタンス |
| **セルタイプ** | コンポーネントの型定義。属性・変数・ポートを持つ |
| **呼び口（Call Port）** | 機能を要求するポート |
| **受け口（Receptacle）** | 機能を提供するポート |
| **シグニチャ** | 呼び口・受け口のインターフェース定義（関数ヘッダ集合） |
| **CDL** | コンポーネント構造を記述する言語 |
| **tecsgen** | CDL を読み込み C コードを生成するツール |

## ドキュメント構成

| ドキュメント | 状態 |
|-------------|------|
| TECS コンポーネントモデルリファレンスマニュアル | 開発中 |
| TECS コンポーネント図（TCD）リファレンスマニュアル | 公開済 |
| CDL リファレンスマニュアル | 公開済 |
| TECS コンポーネント実装モデルリファレンスマニュアル | 公開済 |
| ジェネレータコード出力リファレンスマニュアル | 開発中 |

ベース仕様: TECS Generator V1.3.1.0（2016年1月）。各バージョンの新機能は以下を参照。

## バージョン履歴

### V1.7.0
- **MrubyInfoBridgePlugin** — mruby インタプリタへの TECS コンポーネント情報ブリッジ
- **tecsflow** コマンド — アクティブセルの呼出しフロー解析ツール

### V1.6.1
- **TECSInfo** — 実行時情報機能
- **TOPPERS/HRP3 対応**

### V1.5.0
- **マルチプラグイン** — 複数プラグインの同時使用
- **複合セルタイプ（composite）プラグイン**
- **TLSF アロケータ** — mruby マルチ VM 対応

### V1.4.0（2016年11月）
- **動的結合（Dynamic Binding）** — コンポーネント間の動的な接続
- **呼び口制限（restrict）** — 呼び口の使用制限

## RTOS 連携

| RTOS | コンポーネント数 | 備考 |
|------|--------------|------|
| TOPPERS/ASP3（μITRON） | 11 | tTask, tSemaphore, tEventflag, tISR 等 |
| ATK2（AUTOSAR OS） | 6 | tKernel, tTask, tISR, tCounter, tAlarm, tResource |
| mruby on ev3rt | 13 | LEGO EV3: モータ・センサ・RTOS・バランサ等 |
| mruby on GR-PEACH | 4 | Renesas GR-PEACH: マルチVM・RTOS・LED |
| TINET（TCP/IP） | — | 開発中、未リリース |
| TLSF（メモリアロケータ） | 1 | O(1) 動的メモリ管理 |

## TECS WG

TOPPERS プロジェクト内の TECS ワーキンググループ。主要メンバー:

| 氏名 | 所属 |
|------|------|
| 高田 広章 | 名古屋大学（TOPPERS プロジェクト会長） |
| 尾山 宏 | 大熊電機株式会社（TECS WG 主査） |
| 小南 泰夫 | フリーエンジニア |
| 他メンバー多数 | 大阪大学・立命館大学・産業技術総合研究所等 |

ライセンス: 3条項 BSD ライセンス（Copyright (C) 2016-2019 TOPPERS Project TECS WG）

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — CDL の構文リファレンス
- [[advanced-cdl-features]] ([CDL 高度機能](concepts/advanced-cdl-features.md)) — composite/namespace/region/restrict/動的結合（V1.4〜V1.7 の新機能）
- [[tcd-notation]] ([TCD 記法](topics/tcd-notation.md)) — コンポーネント図の記法
- [[implementation-model]] ([実装モデル](concepts/implementation-model.md)) — セルタイプコードの実装方法
- [[implementation-patterns]] ([実装パターン](concepts/implementation-patterns.md)) — factory/FOREACH/アロケータ等の発展パターン
- [[rtos-integration]] ([RTOS 連携](topics/rtos-integration.md)) — RTOS（ASP3 / ATK2）との連携
- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](topics/asp3-kernel-objects.md)) — ASP3 全カーネルオブジェクトのリファレンス
- [[mruby-integration]] ([mruby 連携](topics/mruby-integration.md)) — mruby との連携
- [[tecsgen-commands]] ([tecsgen コマンド](references/tecsgen-commands.md)) — tecsgen / tecsmerge / tecsflow コマンド
