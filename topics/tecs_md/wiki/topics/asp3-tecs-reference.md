---
title: "ASP3+TECS リファレンス"
summary: "TOPPERS/ASP3とTECSを組み合わせたカーネルオブジェクトの完全リファレンス。tTask・tEventflag・tDataqueue・タイムイベント通知・tSemaphore・tPriorityDataqueue・tFixedSizeMemoryPool・tInitializeRoutine・tTerminateRoutine・tISRの各セルタイプ。"
tags: [tecs, asp3, task, eventflag, dataqueue, semaphore, isr, time-event, kernel-object]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: moderate
---

# ASP3+TECS リファレンス

TOPPERS/ASP3 カーネルと TECS を組み合わせた場合のコンポーネントリファレンス。ソース: TECS Documentation Chapter 7。

## カーネルオブジェクトのID番号

μITRON準拠OSでは、カーネルオブジェクトを**ID番号**で識別します。ASP3+TECSでは、`attr ID id = C_EXP("TSKID_$id$")` のように識別子を指定するとtecsgenがID番号を自動割付します。

---

## tTask — タスク (7.2)

タスクはプログラムの並行実行の単位です。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sTaskBody eTaskBody;
};
cell tMyCellType MyCell {};

cell tTask MyTask {
    attribute = C_EXP("TA_ACT");
    stackSize = 1024;
    priority  = 42;
    cTaskBody = MyCell.eTaskBody;
};
```

### セルタイプコード

```c
void eTaskBody_main(CELLIDX idx)
{
    CELLCB *p_cellcb = GET_CELLCB(idx);
    // ...
}
```

### 属性

| 属性 | デフォルト | 説明 |
|------|-----------|------|
| `ID id` | `C_EXP("TSKID_$id$")` | タスクID識別子 |
| `ATR attribute` | `C_EXP("TA_NULL")` | タスク属性（`TA_ACT`, `TA_NOACTQUE`, `TA_RSTR`） |
| `PRI priority` | — | 起動時優先度 |
| `size_t stackSize` | — | スタックサイズ（バイト） |

### 受け口 / 呼び口

| ポート | シグニチャ | 説明 |
|--------|-----------|------|
| `eTask` | `sTask` | タスク制御・状態取得（タスクコンテキスト用） |
| `eiTask` | `siTask` | タスク制御（非タスクコンテキスト用） |
| `eiActivateNotificationHandler` | `siNotificationHandler` | タイムイベント通知：タスク起動 |
| `eiWakeUpNotificationHandler` | `siNotificationHandler` | タイムイベント通知：タスク起床 |
| `cTaskBody` | `sTaskBody` | タスク本体（呼び口） |

### sTask シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `activate()` | `act_tsk` | 起動要求 |
| `cancelActivate()` | `can_act` | 起動要求キャンセル |
| `getTaskState(*p_tskstat)` | `get_tst` | 状態参照 |
| `changePriority(priority)` | `chg_pri` | 優先度変更 |
| `getPriority(*p_priority)` | `get_pri` | 優先度参照 |
| `refer(*pk_rtsk)` | `ref_tsk` | タスク状態参照 |
| `sleep()` | `slp_tsk` | 起床待ち |
| `sleepTimeout(timeout)` | `tslp_tsk` | タイムアウト付き起床待ち |
| `wakeup()` | `wup_tsk` | 起床要求 |
| `suspend()` | `sus_tsk` | 強制待ち |
| `resume()` | `rsm_tsk` | 強制待ち解除 |
| `raiseTerminate()` | `ras_ter` | 終了要求 |
| `terminate()` | `ter_tsk` | 強制終了 |

---

## tEventflag — イベントフラグ (7.3)

### 属性 / 受け口

| 属性 | 説明 |
|------|------|
| `ID id` | イベントフラグID |
| `ATR attribute` | フラグ属性 |
| `FLGPTN flagPattern` | 初期ビットパターン |

| 受け口 | シグニチャ | 説明 |
|--------|-----------|------|
| `eEventflag` | `sEventflag` | イベントフラグ制御（タスクコンテキスト） |
| `eiEventflag` | `siEventflag` | イベントフラグ制御（非タスクコンテキスト） |

---

## tDataqueue — データキュー (7.4)

### 属性 / 受け口

| 属性 | 説明 |
|------|------|
| `ID id` | データキューID |
| `ATR attribute` | キュー属性 |
| `uint_t count` | 容量（データ数） |

| 受け口 | シグニチャ |
|--------|-----------|
| `eDataqueue` | `sDataqueue` |
| `eiDataqueue` | `siDataqueue` |

---

## tCyclicHandler — 周期ハンドラ (7.5)

### 属性

| 属性 | 説明 |
|------|------|
| `ID id` | 周期ハンドラID |
| `ATR attribute` | ハンドラ属性 |
| `RELTIM cycleTime` | 周期（μs） |
| `RELTIM cyclePhase` | 位相（μs） |

---

## tSemaphore — セマフォ (7.7)

### 属性

| 属性 | 説明 |
|------|------|
| `ID id` | セマフォID |
| `ATR attribute` | セマフォ属性 |
| `uint_t count` | 初期カウント値 |
| `uint_t maxCount` | 最大カウント値 |

---

## tFixedSizeMemoryPool — 固定長メモリプール (7.9)

### 属性

| 属性 | 説明 |
|------|------|
| `ID id` | メモリプールID |
| `ATR attribute` | プール属性 |
| `uint_t blockCount` | ブロック数 |
| `uint_t blockSize` | ブロックサイズ（バイト） |

---

## tInitializeRoutine — 初期化ルーチン (7.10)

OS起動時に一度だけ呼ばれる初期化処理。

---

## tTerminateRoutine — 終了処理ルーチン (7.11)

OS終了時に呼ばれる終了処理。

---

## tISR — 割込みサービスルーチン (7.12)

割込みサービスルーチンを TECS コンポーネントとして管理。

---

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL文法
- [[atk2-tecs-reference|ATK2+TECSリファレンス]] ([ATK2+TECSリファレンス](atk2-tecs-reference.md)) — AUTOSAR OS版
