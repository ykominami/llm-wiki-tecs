---
title: "TECS マニュアル — ReadTheDocs 目次 (tecs-docs.readthedocs.io)"
source: "http://tecs-docs.readthedocs.io/ja/latest/"
type: articles
ingested: 2026-05-06
tags: [tecs, tecsgen, cdl, tecscde, asp3, atk2, mruby, tinet, toppers, embedded, component-system, reference-manual, readthedocs]
summary: "TECS（組込みコンポーネントシステム）の公式マニュアル全体の目次ページ（ReadTheDocs版）。CDLリファレンス・実装モデル・RTOS連携（ASP3, ATK2, mruby, TINET, TLSF）・プラグインリファレンス・コマンドリファレンスの全セクション構成を網羅する。"
---

# TECS マニュアル — ReadTheDocs 目次

**URL**: http://tecs-docs.readthedocs.io/ja/latest/  
**言語**: 日本語  
**GitHub**: Edit on GitHub リンクあり（コミュニティ貢献可能）

## ドキュメント構成

### ライセンス・組織

| セクション | パス |
|-----------|------|
| TECS マニュアルのライセンス | `/ja/tecs/License.html` |
| TECS WG — TECS の開発母体 | `/ja/tecs/License.html#tecs-wg-tecs` |

### 仕様・新機能

| セクション | パス |
|-----------|------|
| 組込みコンポーネントシステム TECS 仕様 | `/ja/tecs/TECSref.html` |
| TECS V1.4.0 ～ V1.7.0 の新機能 | `/ja/tecs/TECSref.html#tecs-v1-4-0-v1-7-0` |
| — V1.7.0 新機能 | `#tecs-v1-7-0` |
| — V1.6.1 新機能 | `#tecs-v1-6-1` |
| — V1.5.0 新機能 | `#tecs-v1-5-0` |
| — V1.4.0 新機能 | `#tecs-v1-4-0` |

### TECS コンポーネント図

| セクション | パス |
|-----------|------|
| TECS コンポーネント図（概要） | `/ja/tecs/TCDref_index.html` |
| TECS コンポーネント図の書き方 | `/ja/tecs/TCDref.html` |

### CDL（Component Description Language）リファレンス

| セクション | パス |
|-----------|------|
| CDL 概要・対応バージョン・共通事項 | `/ja/tecs/CDLref.html` |
| 未記載事項 | `/CDLref_undoc.html` |
| 字句 (Lexicon) | `/CDLref_lex.html` |
| 型 (Types) | `/CDLref_type.html` |
| 式 (Expressions) | `/CDLref_expression.html` |
| 名前有効範囲 (Name Scope) | `/CDLref_scope.html` |
| 名前付けの慣習 (Naming Convention) | `/CDLref_names.html` |
| 前置部 (Preamble) | `/CDLref_preface.html` |
| シグニチャ記述 | `/CDLref_signature.html` |
| セルタイプ記述 | `/CDLref_celltype.html` |
| 複合セルタイプ記述 | `/CDLref_composite.html` |
| 組上げ記述/セル記述 | `/CDLref_cell.html` |
| ネームスペース | `/CDLref_namespace.html` |
| リージョン | `/CDLref_region.html` |

### 実装モデル

| セクション | パス |
|-----------|------|
| ユーザー実装モデルとシステム実装モデル | `/ja/tecs/IMPref.html` |
| セルタイプコード | `/IMPref_ctc.html` |
| 初期化コード | `/IMPref_initialize.html` |
| ファクトリ | `/IMPref_factory.html` |
| FOREACH_CELL マクロ | `/IMPref_foreach.html` |
| セルタイプコードでのアロケータ | `/IMPref_allocator.html` |
| マクロ | `/IMPref_macros.html` |
| ファイルの一覧 | `/IMPref_files.html` |

### RTOS 連携

| システム | インデックスパス | 主要セクション |
|---------|----------------|--------------|
| **ASP3+TECS** | `/ja/asp3/index.html` | Tasks, Event Flags, Data Queues, Time Events, Semaphores, Memory Pools, Routines, ISR |
| **ATK2+TECS** | `/ja/atk2+tecs/index.html` | Kernel, Tasks, ISR, Counters, Alarms, Resources |
| **mruby on ev3rt+TECS** | `/ja/mruby-on-ev3rt+tecs/index.html` | Battery, Button, LED, Speaker, LCD, Motor, RTOS, Sensors, Shared Memory, Balancer |
| **mruby on GR-PEACH+TECS** | `/ja/mruby-on-gr-peach+tecs/index.html` | — |
| **TINET+TECS** | `/ja/tinet+tecs/index.html` | — |
| **TLSF+TECS** | `/ja/tlsf+tecs/index.html` | — |

### リファレンス

| セクション | パス |
|-----------|------|
| プラグインリファレンスマニュアル | `/ja/tecs/Plugin.html` |
| コマンドリファレンスマニュアル (tecsgen 等) | `/ja/tecs/CMDref.html` |
| 参考リンク | `/ja/tecs/Ref.html` |
| 索引 | `/ja/genindex.html` |
| 検索 | `/ja/search.html` |

## 補足

- 本マニュアルは 2017年6月以降、Trac (`dev.toppers.jp/trac_user/tecs/`) から ReadTheDocs に移行済み
- 最新バージョンは V1.7.0（各バージョンの新機能は `TECSref.html` に記載）
- GitHub 上でコミュニティ貢献可能
