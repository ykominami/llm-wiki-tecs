# Topics Index

> Deep-dive articles on specific areas — tecsgen architecture, TECSCDE design, tool workflows

Last updated: 2026-05-06

## Contents

| File | Summary | Tags | Updated |
|------|---------|------|---------|
| [tecs-overview.md](tecs-overview.md) | TECS の概要・アーキテクチャ・ドキュメント構成・バージョン履歴・WG 体制のまとめ。コンポーネントモデル・TCD・CDL・実装モデル・ジェネレータの5要素と V1.4.0〜V1.7.0 の主要変更点を含む。 | tecs, toppers, component-model, overview, version-history, tecs-wg | 2026-05-06 |
| [rtos-integration.md](rtos-integration.md) | TOPPERS/ASP3（μITRON）と ATK2（AUTOSAR OS）の TECS コンポーネント化まとめ。ASP3 は11カーネルオブジェクト（tTask・tSemaphore・tISR等）、ATK2 は6コンポーネント（tKernel・tTask・tAlarm・tResource等）を提供。 | tecs, asp3, atk2, rtos, toppers, autosar | 2026-05-19 |
| [asp3-kernel-objects.md](asp3-kernel-objects.md) | ASP3+TECS 全カーネルオブジェクトリファレンス。tTask/tSemaphore/tEventflag/tDataqueue/tPDQ/tMPF/tISR/tInitializeRoutine/tTerminateRoutine/tAlarmNotifier/tCyclicNotifier の10種。属性・シグニチャ・ファクトリを網羅。 | tecs, asp3, task, semaphore, eventflag, isr, kernel-object | 2026-05-19 |
| [tcd-notation.md](tcd-notation.md) | TECS コンポーネント図（TCD）の記法ガイド。セル・ポート・接続の基本表記から、アクティブセル・複合セル・コールバック・RPC・アロケータ・多段リレーモデルまでの全記法。CDL 組上げ記述と1対1に対応する。 | tecs, tcd, component-diagram, notation, rpc, allocator | 2026-05-06 |
| [mruby-integration.md](mruby-integration.md) | mruby（軽量 Ruby）と TECS の連携まとめ。ev3rt（LEGO EV3 ロボット：13コンポーネント）と GR-PEACH（Renesas マイコンボード：マルチVM対応）の2プラットフォームを解説。 | tecs, mruby, ruby, ev3rt, gr-peach, renesas | 2026-05-06 |
| [extended-components.md](extended-components.md) | TLSF（O(1) 動的メモリアロケータ）と TINET（TCP/IP スタック）の TECS コンポーネント化まとめ。TLSF は mruby マルチVM での独立ヒープ管理に使用。TINET は開発中・未リリース。 | tecs, tlsf, tinet, memory-allocator, tcp-ip | 2026-05-06 |

## Recent Changes

- 2026-05-19: Created — asp3-kernel-objects.md; Updated — rtos-integration.md, tecs-overview.md
- 2026-05-06: Created — tecs-overview.md
- 2026-05-06: Created — rtos-integration.md
- 2026-05-06: Created — tcd-notation.md
- 2026-05-06: Created — mruby-integration.md
- 2026-05-06: Created — extended-components.md
