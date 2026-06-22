# Wiki Articles Index

> Compiled articles synthesized from raw sources — concepts, topics, references, and theses

Last updated: 2026-06-08

## Contents

| File | Summary | Tags | Updated |
|------|---------|------|---------|
| [concepts/cdl-language.md](concepts/cdl-language.md) | CDL（Component Description Language）の構文体系。シグニチャ・セルタイプ・組上げ記述・パラメータ方向・ファクトリ・型システム・C_EXP等（シグニチャ記述例追加） | cdl, signature, celltype, example | 2026-06-08 |
| [concepts/implementation-model.md](concepts/implementation-model.md) | TECS セルタイプコードの実装パターン。CELLIDX/CELLCB パターン、非シングルトン/シングルトン、短縮形・通常形マクロ一覧 | implementation-model, macro | 2026-05-19 |
| [concepts/advanced-cdl-features.md](concepts/advanced-cdl-features.md) | CDL 高度機能。composite/namespace/region/restrict指定子/動的結合/Descriptor型/型システム/C_EXP制限/スコープルール | cdl, composite, namespace, region, restrict, dynamic-join | 2026-05-19 |
| [concepts/implementation-patterns.md](concepts/implementation-patterns.md) | TECS 実装発展パターン。INITIALIZE_TECS()/factory{}/FACTORY{}/FOREACH_CELL/アロケータ/ファイル構成 | implementation, initialize, factory, foreach-cell, allocator | 2026-05-19 |
| [topics/tecs-overview.md](topics/tecs-overview.md) | TECS の概要・アーキテクチャ・ドキュメント構成・バージョン履歴・WG 体制のまとめ | tecs, toppers, overview | 2026-05-19 |
| [topics/rtos-integration.md](topics/rtos-integration.md) | TOPPERS/ASP3 と ATK2（AUTOSAR OS）の TECS コンポーネント化まとめ | tecs, asp3, atk2, rtos | 2026-05-19 |
| [topics/asp3-kernel-objects.md](topics/asp3-kernel-objects.md) | ASP3+TECS 全カーネルオブジェクトリファレンス。tTask/tSemaphore/tEventflag/tDataqueue/tPDQ/tMPF/tISR/tTimeEventNotifier等10種 | tecs, asp3, task, semaphore, eventflag, kernel-object | 2026-05-19 |
| [topics/tcd-notation.md](topics/tcd-notation.md) | TECS コンポーネント図（TCD）の記法ガイド | tecs, tcd, notation | 2026-05-06 |
| [topics/mruby-integration.md](topics/mruby-integration.md) | mruby と TECS の連携まとめ（ev3rt / GR-PEACH） | tecs, mruby, ev3rt | 2026-05-06 |
| [topics/extended-components.md](topics/extended-components.md) | TLSF（O(1) 動的メモリアロケータ）と TINET（TCP/IP スタック）の TECS コンポーネント化 | tecs, tlsf, tinet | 2026-05-06 |
| [references/external-resources.md](references/external-resources.md) | TECS 関連の公式・参考リンク集（5リソース） | tecs, links, resources | 2026-05-06 |
| [references/plugins.md](references/plugins.md) | tecsgen プラグイン全リファレンス。C2TECSBridgePlugin/RepeatCellPlugin/RepeatJoinPlugin/MrubyInfoBridgePlugin 詳細含む | tecs, tecsgen, plugin | 2026-05-19 |
| [references/tecsgen-commands.md](references/tecsgen-commands.md) | TECS ツールチェーン3コマンドの完全リファレンス（全18オプション・環境変数・Makefile例） | tecs, tecsgen, cli | 2026-05-28 |
| [references/cdl-naming-conventions.md](references/cdl-naming-conventions.md) | CDL 命名規則。s/si/sn/t/c/e 接頭文字・キャメルケース・グローバル名生成規則 | tecs, cdl, naming | 2026-05-28 |
| [references/mruby-api.md](references/mruby-api.md) | MrubyBridgePlugin 生成クラス API。TECS::*Pointer（全19クラス）・TECS::StructTAG | tecs, mruby, api | 2026-05-28 |
| [references/cdl-signature-examples.md](references/cdl-signature-examples.md) | CDL シグニチャ完全構文例集。基本形・oneway・send/receive・callback・context・ASP3実例（sTask/sSemaphore）・セルタイプ組み合わせスニペット | tecs, cdl, signature, example | 2026-06-08 |

## Recent Changes

- 2026-06-08: Compiled — 1 source → 1 new article (cdl-signature-examples), 1 updated (cdl-language)
- 2026-05-29: Compiled — 9 sources → 2 new articles (cdl-naming-conventions, mruby-api), 4 updated (tecsgen-commands, cdl-language, plugins, mruby-integration)
- 2026-05-19: Compiled — 32 new sources → 3 new articles, 4 updated
- 2026-05-06: Compiled — 10 articles across concepts/, topics/, references/
