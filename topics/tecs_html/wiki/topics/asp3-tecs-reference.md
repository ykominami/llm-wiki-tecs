---
title: "ASP3+TECS リファレンス"
summary: "TOPPERS/ASP3とTECSを組み合わせたカーネルオブジェクトの完全リファレンス。tTask・tEventflag・tDataqueue・タイムイベント通知・tSemaphore・tPriorityDataqueue・tFixedSizeMemoryPool・tInitializeRoutine・tTerminateRoutine・tISRの各セルタイプ。"
tags: [tecs, asp3, task, eventflag, dataqueue, semaphore, isr, time-event, kernel-object]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-asp3-index.md
  - raw/articles/2026-06-12-asp3-basic.md
  - raw/articles/2026-06-12-asp3-task.md
  - raw/articles/2026-06-12-asp3-eventflag.md
  - raw/articles/2026-06-12-asp3-dataqueue.md
  - raw/articles/2026-06-12-asp3-timeeventnotifier.md
  - raw/articles/2026-06-12-asp3-semaphore.md
  - raw/articles/2026-06-12-asp3-priority-dqueue.md
  - raw/articles/2026-06-12-asp3-fixed-mempool.md
  - raw/articles/2026-06-12-asp3-init-routine.md
  - raw/articles/2026-06-12-asp3-terminate-routine.md
  - raw/articles/2026-06-12-asp3-isr.md
volatility: moderate
---

# ASP3+TECS リファレンス

TOPPERS/ASP3 カーネルと TECS を組み合わせた場合のコンポーネントリファレンス。各カーネルオブジェクトを TECS セルタイプとして使用する方法を記述します。

## カーネルオブジェクトのID番号

μITRON準拠OSでは、カーネルオブジェクトを**ID番号**で識別します。ASP3+TECSでは、`attr ID id = C_EXP("TSKID_$id$")` のように識別子を指定するとtecsgenがID番号を自動割付します。

---

## tTask — タスク

タスクはプログラムの並行実行の単位です。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sTaskBody eTaskBody;
};
cell tMyCellType MyCell {};

cell tTask MyTask {
    attribute = C_EXP("TA_ACT");  // 生成時に起動
    stackSize = 1024;
    priority  = 42;
    cTaskBody = MyCell.eTaskBody;
};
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

### sTask シグニチャ（タスクコンテキスト用）

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `activate()` | `act_tsk` | 起動要求 |
| `cancelActivate()` | `can_act` | 起動要求キャンセル（返値: キュー数） |
| `getTaskState(*p_tskstat)` | `get_tst` | 状態参照 |
| `changePriority(priority)` | `chg_pri` | 優先度変更 |
| `getPriority(*p_priority)` | `get_pri` | 優先度参照 |
| `refer(*pk_taskStatus)` | `ref_tsk` | 現在状態参照 |
| `wakeup()` | `wup_tsk` | 起床 |
| `cancelWakeup()` | `can_wup` | 起床要求キャンセル |
| `releaseWait()` | `rel_wai` | 強制待ち解除 |
| `suspend()` | `sus_tsk` | 強制待ち |
| `resume()` | `rsm_tsk` | 強制待ちから再開 |
| `raiseTerminate()` | `ras_ter` | 終了要求 |
| `terminate()` | `ter_tsk` | 強制終了 |

---

## tEventflag — イベントフラグ

ビットごとのフラグで同期を行うオブジェクト。

### CDL記述例

```cdl
cell tEventflag MyEventflag {
    attribute   = C_EXP("TA_NULL");
    flagPattern = 0;
};
// 使用側: cEventflag = MyEventflag.eEventflag;
```

### 主な属性

| 属性 | 説明 |
|------|------|
| `ATR attribute` | イベントフラグ属性（`TA_WMUL`: 複数タスク待ち可） |
| `FLGPTN flagPattern` | 初期フラグパターン |

### sEventflag シグニチャ（主要関数）

| 関数 | サービスコール |
|------|--------------|
| `set(flagPattern)` | `set_flg` |
| `clear(flagPattern)` | `clr_flg` |
| `wait(waiptn, wfmode, *p_flgptn)` | `wai_flg` |
| `poll(waiptn, wfmode, *p_flgptn)` | `pol_flg` |
| `refer(*pk_eventflagStatus)` | `ref_flg` |

---

## tDataqueue — データキュー

固定長データ（1ワード）を送受信するFIFOキュー。

### CDL記述例

```cdl
cell tDataqueue MyDataqueue {
    attribute = C_EXP("TA_NULL");
    count = 10;  // キュー容量
};
```

### sDataqueue シグニチャ（主要関数）

| 関数 | サービスコール |
|------|--------------|
| `send(data)` | `snd_dtq` |
| `sendPolling(data)` | `psnd_dtq` |
| `sendTimeout(data, timeout)` | `tsnd_dtq` |
| `receive(*p_data)` | `rcv_dtq` |
| `receivePolling(*p_data)` | `prcv_dtq` |
| `refer(*pk_dataqueStatus)` | `ref_dtq` |

---

## タイムイベント通知（tCyclicNotifier / tAlarmNotifier）

時間経過をアプリに通知する周期・アラーム機能。詳細は別記事参照。

### CDL記述例

```cdl
// 周期通知（1秒周期、生成直後から動作）
cell tCyclicNotifier Cyclic {
    attribute = C_EXP("TA_STA");
    cycleTime = 1000000;  // マイクロ秒
    ciNotificationHandler = MySemaphore.eiNotificationHandler;
};

// アラーム通知
cell tAlarmNotifier Alarm {
    ciNotificationHandler = MyTask.eiActivateNotificationHandler;
};
```

### 通知方法（ciNotificationHandler の結合先）

| 通知方法 | 結合先 |
|---------|--------|
| タスク起動 | `tTask.eiActivateNotificationHandler` |
| タスク起床 | `tTask.eiWakeUpNotificationHandler` |
| セマフォ返却 | `tSemaphore.eiNotificationHandler` |
| イベントフラグセット | `tEventflag.eiNotificationHandler`（+ `flagPattern` 属性）|
| データキュー送信 | `tDataqueue.eiNotificationHandler`（+ `dataqueueSentValue` 属性）|
| ハンドラ関数呼出し | `tCyclicHandler`/`tAlarmHandler` の `ciHandlerBody = CellType.eHandlerBody` |

---

## tSemaphore — セマフォ

資源の排他制御・同期オブジェクト。

### CDL記述例

```cdl
cell tSemaphore MySemaphore {
    attribute = C_EXP("TA_NULL");
    count = 0;   // 初期資源数
    max   = 1;   // 最大資源数
};
```

### sSemaphore シグニチャ（主要関数）

| 関数 | サービスコール |
|------|--------------|
| `signal()` | `sig_sem` |
| `wait()` | `wai_sem` |
| `waitPolling()` | `pol_sem` |
| `waitTimeout(timeout)` | `twai_sem` |
| `refer(*pk_semaphoreStatus)` | `ref_sem` |

---

## tPriorityDataqueue — 優先度データキュー

優先度付きデータ（1ワード）を送受信するキュー。

```cdl
cell tPriorityDataqueue MyPDQ {
    attribute = C_EXP("TA_NULL");
    count     = 10;
};
```

---

## tFixedSizeMemoryPool — 固定長メモリプール

固定サイズのメモリブロックを管理するプール。

```cdl
cell tFixedSizeMemoryPool MyMemPool {
    attribute  = C_EXP("TA_NULL");
    count      = 10;       // ブロック数
    blockSize  = 64;       // ブロックサイズ（バイト）
};
```

---

## tInitializeRoutine — 初期化ルーチン

OS起動時に一度だけ呼ばれる初期化処理。

```cdl
cell tInitializeRoutine MyInit {
    attribute = C_EXP("TA_NULL");
    order     = 1;  // 実行順序
    cInitializeBody = MyCell.eInitialize;
};
```

---

## tTerminateRoutine — 終了処理ルーチン

OS終了時に呼ばれる後処理。

```cdl
cell tTerminateRoutine MyTerm {
    attribute = C_EXP("TA_NULL");
    order     = 1;
    cTerminateBody = MyCell.eTerminate;
};
```

---

## tISR — 割込みサブルーチン

カーネルが実行を制御する割込みハンドラ。割込みサブルーチンIDで識別 [NGKI2947]。

```cdl
cell tISR MyISR {
    attribute       = C_EXP("TA_NULL");
    interruptNumber = C_EXP("INTNO_SIO");  // 割込み番号
    priority        = 1;
    cISRBody        = MyCell.eISRBody;
};
```

## See Also

- [[tecs-implementation-model|実装モデル概要]] ([実装モデル概要](../concepts/tecs-implementation-model.md)) — ファクトリによる静的API生成の仕組み
- [[atk2-tecs-reference|ATK2+TECSリファレンス]] ([ATK2+TECSリファレンス](atk2-tecs-reference.md)) — ATK2カーネルオブジェクト
