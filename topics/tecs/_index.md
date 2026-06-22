# TECS Wiki Index

> TECS（TOPPERSコンポーネントシステム）の仕様・設計・実装に関するナレッジベース

Last updated: 2026-05-29

## Statistics

- Sources: 58 raw documents
- Articles: 16 compiled wiki articles (4 concepts, 6 topics, 6 references)
- Outputs: 0 generated artifacts
- Last compiled: 2026-06-08
- Last lint: 2026-06-11

## Quick Navigation

- [All Sources](raw/_index.md)
- [Concepts](wiki/concepts/_index.md)
- [Topics](wiki/topics/_index.md)
- [References](wiki/references/_index.md)
- [Outputs](output/_index.md)

## Contents

| File | Summary | Tags | Updated |
|------|---------|------|---------|
| [wiki/concepts/cdl-language.md](wiki/concepts/cdl-language.md) | CDL 構文体系の完全版。シグニチャ/セルタイプ/組上げ記述・指定子全覧・ファクトリ名前置換・型システム・C_EXP制限 | cdl, signature, celltype | 2026-05-19 |
| [wiki/concepts/implementation-model.md](wiki/concepts/implementation-model.md) | TECS セルタイプコードの実装ルール。CELLIDX/CELLCB/VALID_IDX/GET_CELLCB・受け口/呼び口命名規則・シングルトン/配列の違い | implementation-model, macro | 2026-05-19 |
| [wiki/concepts/advanced-cdl-features.md](wiki/concepts/advanced-cdl-features.md) | CDL 高度機能。composite（複合セルタイプ）・namespace・region（in/out_through）・restrict 指定子・動的結合（Descriptor型）・型システム・スコープルール | cdl, composite, namespace, region, restrict, dynamic-join | 2026-05-19 |
| [wiki/concepts/implementation-patterns.md](wiki/concepts/implementation-patterns.md) | TECS 実装発展パターン。INITIALIZE_TECS()/factory{}/FACTORY{}/FOREACH_CELL/send-receiveアロケータ/ファイル構成4種 | implementation, initialize, factory, foreach-cell, allocator | 2026-05-19 |
| [wiki/topics/tecs-overview.md](wiki/topics/tecs-overview.md) | TECS の概要・アーキテクチャ・ドキュメント構成・バージョン履歴・WG 体制 | tecs, toppers, overview | 2026-05-06 |
| [wiki/topics/rtos-integration.md](wiki/topics/rtos-integration.md) | TOPPERS/ASP3 と ATK2（AUTOSAR OS）の TECS コンポーネント化まとめ | tecs, asp3, atk2, rtos | 2026-05-06 |
| [wiki/topics/asp3-kernel-objects.md](wiki/topics/asp3-kernel-objects.md) | ASP3+TECS 全カーネルオブジェクトリファレンス。tTask/tSemaphore/tEventflag/tDataqueue/tPDQ/tMPF/tISR/tAlarmNotifier/tCyclicNotifier 10種 | tecs, asp3, task, semaphore, eventflag, kernel-object | 2026-05-19 |
| [wiki/topics/tcd-notation.md](wiki/topics/tcd-notation.md) | TECS コンポーネント図（TCD）の記法ガイド | tecs, tcd, notation | 2026-05-06 |
| [wiki/topics/mruby-integration.md](wiki/topics/mruby-integration.md) | mruby と TECS の連携まとめ（ev3rt / GR-PEACH） | tecs, mruby, ev3rt | 2026-05-06 |
| [wiki/topics/extended-components.md](wiki/topics/extended-components.md) | TLSF（O(1) 動的メモリアロケータ）と TINET（TCP/IP スタック）の TECS コンポーネント化 | tecs, tlsf, tinet | 2026-05-06 |
| [wiki/references/external-resources.md](wiki/references/external-resources.md) | TECS 関連の公式・参考リンク集（5リソース） | tecs, links, resources | 2026-05-06 |
| [wiki/references/plugins.md](wiki/references/plugins.md) | tecsgen プラグイン全リファレンス。C2TECSBridgePlugin/RepeatCellPlugin/RepeatJoinPlugin/MrubyInfoBridgePlugin 詳細含む | tecs, tecsgen, plugin | 2026-05-19 |
| [wiki/references/tecsgen-commands.md](wiki/references/tecsgen-commands.md) | TECS ツールチェーン3コマンドの完全リファレンス（全18オプション・環境変数・Makefile例） | tecs, tecsgen, cli | 2026-05-28 |
| [wiki/references/cdl-naming-conventions.md](wiki/references/cdl-naming-conventions.md) | CDL 命名規則（s/si/sn/t/c/e 接頭文字・キャメルケース・グローバル名生成） | tecs, cdl, naming | 2026-05-28 |
| [wiki/references/mruby-api.md](wiki/references/mruby-api.md) | MrubyBridgePlugin 生成クラス API（TECS::*Pointer 全19クラス / TECS::StructTAG） | tecs, mruby, api | 2026-05-28 |
| [wiki/references/cdl-signature-examples.md](wiki/references/cdl-signature-examples.md) | CDL シグニチャ完全構文例集（基本形・oneway・send/receive・callback・ASP3実例・セルタイプ組み合わせ） | tecs, cdl, signature, example | 2026-06-08 |

## Recent Changes

- 2026-05-06: Wiki initialized
- 2026-05-06: Ingested — TECS Reference Manual Index (raw/articles/)
- 2026-05-06: Ingested — TECS マニュアル ReadTheDocs 目次 (raw/articles/)
- 2026-05-06: Ingested — TECS マニュアルのライセンスと TECS WG (raw/articles/)
- 2026-05-06: Ingested — 組込みコンポーネントシステム TECS 仕様 (raw/articles/)
- 2026-05-06: Ingested — TECS コンポーネント図（TCD）リファレンス (raw/articles/)
- 2026-05-06: Ingested — TECS CDL リファレンス (raw/articles/)
- 2026-05-06: Ingested — TECS コンポーネント実装モデルリファレンス (raw/articles/)
- 2026-05-06: Ingested — ASP3+TECS ドキュメント概要 (raw/articles/)
- 2026-05-06: Ingested — ATK2+TECS ドキュメント概要 (raw/articles/)
- 2026-05-06: Ingested — mruby on ev3rt+TECS 概要 (raw/articles/)
- 2026-05-06: Ingested — mruby on GR-PEACH+TECS 概要 (raw/articles/)
- 2026-05-06: Ingested — TINET+TECS 概要 (raw/articles/)
- 2026-05-06: Ingested — TLSF+TECS 概要 (raw/articles/)
- 2026-05-06: Ingested — TECS プラグインリファレンス (raw/articles/)
- 2026-05-06: Ingested — TECS コマンドリファレンス (raw/articles/)
- 2026-05-06: Ingested — TECS 参考リンク集 (raw/articles/)
- 2026-05-28: Ingested — tecsgen コマンド詳細リファレンス (raw/articles/)
- 2026-05-28: Ingested — tecsmerge コマンド詳細リファレンス (raw/articles/)
- 2026-05-28: Ingested — tecsflow コマンド詳細リファレンス (raw/articles/)
- 2026-05-28: Ingested — CDL 名前付けの慣習 (raw/articles/)
- 2026-05-28: Ingested — CDL 前置部（import_C・import・typedef・struct・const）(raw/articles/)
- 2026-05-28: Ingested — MrubyBridgePlugin 詳細リファレンス (raw/articles/)
- 2026-05-28: Ingested — TECS::*Pointer クラスリファレンス（mruby）(raw/articles/)
- 2026-05-28: Ingested — TECS::StructTAG クラスリファレンス（mruby）(raw/articles/)
- 2026-05-28: Ingested — CDL 未記載事項 (raw/articles/)
- 2026-05-29: Compiled — 9 sources → 2 new articles (cdl-naming-conventions, mruby-api), 4 updated (tecsgen-commands, cdl-language, plugins, mruby-integration)
- 2026-06-08: Compiled — 1 source → 1 new article (cdl-signature-examples), 1 updated (cdl-language)
