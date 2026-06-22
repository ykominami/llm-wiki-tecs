---
title: "TECS × RTOS 連携（ASP3 / ATK2）"
category: topics
tags: [tecs, asp3, atk2, rtos, toppers, autosar, task, semaphore, eventflag, isr, alarm, resource, kernel-component]
summary: "TOPPERS/ASP3（μITRON）と ATK2（AUTOSAR OS）の TECS コンポーネント化まとめ。ASP3 は11カーネルオブジェクト（tTask・tSemaphore・tISR等）、ATK2 は6コンポーネント（tKernel・tTask・tAlarm・tResource等）を提供。"
confidence: high
volatility: warm
verified: 2026-05-19
created: 2026-05-06
updated: 2026-05-19
sources:
  - raw/articles/2026-05-06-asp3-tecs-index.md
  - raw/articles/2026-05-06-atk2-tecs-index.md
---

# TECS × RTOS 連携（ASP3 / ATK2）

TECS は TOPPERS プロジェクトの RTOS と密接に統合されており、カーネルオブジェクトを TECS コンポーネントとして提供する。

## TOPPERS/ASP3 + TECS

**ベース**: μITRON 仕様に準拠した TOPPERS/ASP3 カーネル

### 提供コンポーネント一覧（11種）

| コンポーネント | 機能 |
|-------------|------|
| **tTask** | タスクの生成・制御・サービスコール |
| **tEventflag** | イベントフラグの操作 |
| **tDataqueue** | データキューの操作 |
| **tSemaphore** | セマフォによる同期 |
| **tPriorityDataqueue** | 優先度付きデータキュー |
| **tFixedSizeMemoryPool** | 固定長メモリプールの確保・解放 |
| **tInitializeRoutine** | 初期化ルーティン |
| **tTerminateRoutine** | 終了処理ルーティン |
| **tISR** | 割り込みサービスルーティン |
| **tTimeEventNotifier（周期）** | 周期的なタイムイベント通知 |
| **tTimeEventNotifier（アラーム）** | 一回限りのタイムイベント通知 |

### 時間イベント通知（tTimeEventNotifier）の通知方法

| 方法 | 内容 |
|------|------|
| 変数操作 | 指定変数へのインクリメント等 |
| タスク起動 | タスクを起床させる |
| セマフォ返却 | セマフォをシグナル |
| イベントフラグ | イベントフラグをセット |
| データキュー送信 | データキューに送信 |
| ハンドラ関数 | 任意のコールバック関数を呼び出す |
| エラー通知 | エラー処理通知 |

### ドキュメント構成

各コンポーネントは以下の3セクション構成:

1. **使用方法** — セルの生成方法・制御方法
2. **リファレンス** — セルタイプ定義・シグニチャ定義
3. **実装の詳細** — 生成コードの構造・サービスコール

## ATK2 + TECS

**ベース**: AUTOSAR OS（スケジュール・割り込み・タイマ管理）に準拠した TOPPERS/ATK2 カーネル

### 提供コンポーネント一覧（6種）

| コンポーネント | 機能 | ASP3 相当 |
|-------------|------|----------|
| **tKernel** | OS 制御（起動・停止） | — |
| **tTask** | タスク管理 | tTask |
| **tISR** | 割り込みサービスルーティン | tISR |
| **tCounter** | タイマカウンタ管理 | — |
| **tAlarm** | アラーム（tCounter ベースの通知） | tTimeEventNotifier |
| **tResource** | 共有リソース管理（優先度逆転防止） | — |

### ASP3 vs ATK2 の比較

| 機能 | ASP3 | ATK2 |
|------|------|------|
| タスク同期 | tSemaphore, tEventflag | tResource（優先度上限プロトコル） |
| 通知メカニズム | tTimeEventNotifier（7方法） | tAlarm（固定） |
| タイマ | 内部タイマ | tCounter（外部タイマ接続可） |
| 準拠仕様 | μITRON | AUTOSAR OS |

## 共通パターン

### CDL での典型的なタスク定義（ASP3）

```cdl
cell tTask MyTask {
    /* タスク属性 */
    attribute = C_EXP("TA_ACT");
    priority  = 10;
    stackSize = 512;
    /* エントリポイント */
    cTaskBody = MyApp.eTaskBody;
};
```

### カーネルオブジェクト ID

ASP3 では各オブジェクトに整数 ID が割り当てられる。`idx_is_id` 指定子を持つセルタイプでは `CELLIDX idx` がそのまま RTOS の ID として使用される。

## See Also

- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](topics/asp3-kernel-objects.md)) — 各オブジェクトの属性・シグニチャ・ファクトリの詳細
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS の全体概要と RTOS 連携一覧
- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — CDL の構文（セルタイプ・組上げ記述）
- [[mruby-integration]] ([mruby 連携](topics/mruby-integration.md)) — mruby on RTOS との連携
- [[extended-components]] ([拡張コンポーネント](topics/extended-components.md)) — TINET（TCP/IP）・TLSF（メモリ）連携
