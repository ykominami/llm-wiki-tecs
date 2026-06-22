---
title: "ASP3+TECS カーネルオブジェクトリファレンス"
category: topics
tags: [tecs, asp3, toppers, rtos, task, semaphore, eventflag, dataqueue, priority-dataqueue, fixed-size-memory-pool, isr, initialize-routine, terminate-routine, alarm, cyclic, kernel-object]
aliases: [ASP3 カーネルオブジェクト, TOPPERS ASP3 TECS]
summary: "TOPPERS/ASP3 の全カーネルオブジェクトを TECS コンポーネントとして使う際の属性・受け口・シグニチャのリファレンス。tTask/tSemaphore/tEventflag/tDataqueue/tPriorityDataqueue/tFixedSizeMemoryPool/tISR/tInitializeRoutine/tTerminateRoutine/tAlarmNotifier/tCyclicNotifier の10種をまとめる。"
confidence: high
volatility: warm
verified: 2026-05-19
created: 2026-05-19
updated: 2026-05-19
sources:
  - raw/articles/2026-05-19-asp3-task.md
  - raw/articles/2026-05-19-asp3-semaphore.md
  - raw/articles/2026-05-19-asp3-eventflag.md
  - raw/articles/2026-05-19-asp3-dataqueue.md
  - raw/articles/2026-05-19-asp3-prioritydataqueue.md
  - raw/articles/2026-05-19-asp3-fixedsizememorypool.md
  - raw/articles/2026-05-19-asp3-isr.md
  - raw/articles/2026-05-19-asp3-initializeroutine.md
  - raw/articles/2026-05-19-asp3-terminateroutine.md
  - raw/articles/2026-05-19-asp3-timeeventnotifier.md
---

# ASP3+TECS カーネルオブジェクトリファレンス

TOPPERS/ASP3 カーネルの各オブジェクトが TECS セルタイプとして提供されている。セルを生成するとファクトリが `CRE_XXX` 静的 API を `tecsgen.cfg` に出力する。

## クイックリファレンス

| セルタイプ | 機能 | 受け口 | 主要シグニチャ | ファクトリ |
|-----------|------|--------|--------------|----------|
| `tTask` | タスク制御 | `eTask`/`eiTask`/`eTaskBody` | `sTask` (13関数) | `CRE_TSK` |
| `tSemaphore` | セマフォ | `eSemaphore`/`eiSemaphore` | `sSemaphore` (6関数) | `CRE_SEM` |
| `tEventflag` | イベントフラグ | `eEventflag`/`eiEventflag` | `sEventflag` (7関数) | `CRE_FLG` |
| `tDataqueue` | データキュー（FIFO） | `eDataqueue`/`eiDataqueue`/`eiNotificationHandler` | `sDataqueue` (9関数) | `CRE_DTQ` |
| `tPriorityDataqueue` | 優先度データキュー | `ePriorityDataqueue`/`eiPriorityDataqueue` | `sPriorityDataqueue` (8関数) | `CRE_PDQ` |
| `tFixedSizeMemoryPool` | 固定長メモリプール | `eFixedSizeMemoryPool`/`eiFixedSizeMemoryPool` | `sFixedSizeMemoryPool` (6関数) | `CRE_MPF` |
| `tISR` | 割込みサービスルーチン | `eISR`/`eiISR` | `siHandlerBody` (ラッパー) | `CRE_PDQ` |
| `tInitializeRoutine` | 初期化ルーチン | `eInitializeRoutine` | `sInitializeRoutineBody` | `CRE_PDQ` |
| `tTerminateRoutine` | 終了処理ルーチン | `eTerminateRoutine`/`eiTerminateRoutine` | `sTerminateRoutine` | `CRE_PDQ` |
| `tAlarmNotifier` | アラーム通知 | `eAlarm`/`eiAlarm` | `sAlarm` | `CRE_ALM` |
| `tCyclicNotifier` | 周期通知 | `eCyclic` | `sCyclic` | `CRE_CYC` |

---

## tTask — タスク

```tecs-cdl
cell tTask MyTask {
    attribute = C_EXP("TA_ACT");  // 生成直後に起動
    priority  = 10;
    stackSize = 512;
    cTaskBody = MyApp.eTaskBody;
};
```

**属性**: `id`/`attribute`(TA_ACT/TA_NOACTQUE/TA_RSTR)/`priority`/`stackSize`/`task`/`stk`

**シグニチャ `sTask`** (全13関数):

| 関数 | サービスコール |
|------|--------------|
| `activate()` | `act_tsk` |
| `cancelActivate()` | `can_act` |
| `getState(p_tskstat)` | `get_tst` |
| `changePriority(tskpri)` | `chg_pri` |
| `getPriority(p_tskpri)` | `get_pri` |
| `refer(pk_rtsk)` | `ref_tsk` |
| `suspend()` | `sus_tsk` |
| `resume()` | `rsm_tsk` |
| `forceTerminate()` | `fter_tsk` |
| `terminate()` | `ter_tsk` |
| `migrate(prcid)` | `mig_tsk` |
| `wakeUp()` | `wup_tsk` |
| `cancelWakeUp()` | `can_wup` |

非タスクコンテキスト用 `siTask`: `activate`/`wakeUp`/`cancelWakeUp`のみ。

---

## tSemaphore — セマフォ

```tecs-cdl
cell tSemaphore MySem {
    attribute = C_EXP("TA_NULL");
    count = 0;   // 初期資源数
    max   = 1;   // 最大資源数
};
```

**シグニチャ `sSemaphore`**:

| 関数 | サービスコール |
|------|--------------|
| `signal()` | `sig_sem` |
| `wait()` | `wai_sem` |
| `waitPolling()` | `pol_sem` |
| `waitTimeout(timeout)` | `twai_sem` |
| `initialize()` | `ini_sem` |
| `refer(pk_rsem)` | `ref_sem` |

`siSemaphore`（非タスクコンテキスト）: `signal` のみ。

---

## tEventflag — イベントフラグ

```tecs-cdl
cell tEventflag MyFlag {
    attribute    = C_EXP("TA_WMUL");  // 複数タスク待ちを許可
    flagPattern  = 0;
};
```

**属性**: `attribute`(TA_NULL/TA_TPRI/TA_WMUL/TA_CLR)/`flagPattern`

**シグニチャ `sEventflag`**:

| 関数 | サービスコール |
|------|--------------|
| `set(setPattern)` | `set_flg` |
| `clear(clearPattern)` | `clr_flg` |
| `wait(waitPattern, waitMode, p_flagPattern)` | `wai_flg` |
| `waitPolling(...)` | `pol_flg` |
| `waitTimeout(..., timeout)` | `twai_flg` |
| `initialize()` | `ini_flg` |
| `refer(pk_rflg)` | `ref_flg` |

`siEventflag`（非タスクコンテキスト）: `set` のみ。

---

## tDataqueue — データキュー（FIFO）

1ワードのデータを FIFO 順で送受信。大きなデータはポインタ渡しが一般的。

```tecs-cdl
cell tDataqueue MyQueue {
    dataCount = 16;
};
```

**シグニチャ `sDataqueue`**:

| 関数 | サービスコール |
|------|--------------|
| `send(data)` | `snd_dtq` |
| `sendPolling(data)` | `psnd_dtq` |
| `sendTimeout(data, timeout)` | `tsnd_dtq` |
| `sendForce(data)` | `fsnd_dtq` |
| `receive(p_data)` | `rcv_dtq` |
| `receivePolling(p_data)` | `prcv_dtq` |
| `receiveTimeout(p_data, timeout)` | `trcv_dtq` |
| `initialize()` | `ini_dtq` |
| `refer(pk_rdtq)` | `ref_dtq` |

`eiNotificationHandler` 受け口: `tAlarmNotifier`/`tCyclicNotifier` から通知先として使用。

---

## tPriorityDataqueue — 優先度データキュー

`dataPriority` で優先度を指定して送信。高優先度のデータが先に受信される。

```tecs-cdl
cell tPriorityDataqueue MyPDQ {
    count           = 10;
    maxDataPriority = C_EXP("TMAX_DPRI");
};
```

**シグニチャ `sPriorityDataqueue`**:

| 関数 | サービスコール |
|------|--------------|
| `send(data, dataPriority)` | `snd_pdq` |
| `sendPolling(data, dataPriority)` | `psnd_pdq` |
| `sendTimeout(data, dataPriority, timeout)` | `tsnd_pdq` |
| `receive(p_data, p_dataPriority)` | `rcv_pdq` |
| `receivePolling(...)` | `prcv_pdq` |
| `receiveTimeout(..., timeout)` | `trcv_pdq` |
| `initialize()` | `ini_pdq` |
| `refer(pk_rpdq)` | `ref_pdq` |

---

## tFixedSizeMemoryPool — 固定長メモリプール

```tecs-cdl
cell tFixedSizeMemoryPool MyMPF {
    attribute  = C_EXP("TA_NULL");
    blockCount = 10;
    blockSize  = 64;
    mpf   = C_EXP("NULL");  // NULL = 自動確保
    mpfmb = C_EXP("NULL");
};
```

**シグニチャ `sFixedSizeMemoryPool`**:

| 関数 | サービスコール |
|------|--------------|
| `get(p_block)` | `get_mpf` |
| `getPolling(p_block)` | `pget_mpf` |
| `getTimeout(p_block, timeout)` | `tget_mpf` |
| `release(block)` | `rls_mpf` |
| `initialize()` | `ini_mpf` |
| `refer(pk_rmpf)` | `ref_mpf` |

---

## tISR / tInitializeRoutine / tTerminateRoutine — 内部 CRE_PDQ 型

これら3つは内部的に優先度データキュー（CRE_PDQ）を使って実装されている。

| セルタイプ | 用途 | 受け口 |
|-----------|------|--------|
| `tISR` | 割込みサービスルーチン本体 | `eISR`(`siHandlerBody`) / `eiISR` |
| `tInitializeRoutine` | カーネル動作開始直前の初期化 | `eInitializeRoutine`(`sInitializeRoutineBody`) |
| `tTerminateRoutine` | カーネル終了時の後処理 | `eTerminateRoutine` / `eiTerminateRoutine` |

**共通シグニチャ（send/receive ラッパー）**:

```tecs-cdl
cell tISR MyISR {
    attribute       = C_EXP("TA_NULL");
    interruptNumber = C_EXP("IRQ_NUM");
    priority        = 1;
};
```

---

## tAlarmNotifier / tCyclicNotifier — タイムイベント通知

タイムイベント（時間経過）をアプリケーションに通知するコンポーネント。

| セルタイプ | 用途 |
|-----------|------|
| `tAlarmNotifier` | 指定した相対時間後に1回通知（CRE_ALM） |
| `tCyclicNotifier` | 指定した周期で繰り返し通知（CRE_CYC） |

### 通知方法（8種類）

| 方法 | 結合先 or 属性 |
|------|--------------|
| タイムイベントハンドラ呼び出し | `tTimeEventHandler::eiNotificationHandler` |
| 変数の設定 | `setVariableAddress`/`setVariableValue` |
| 変数のインクリメント | `incrementedVariableAddress` |
| タスクの起動 | `tTask::eiActivateNotificationHandler` |
| タスクの起床 | `tTask::eiWakeUpNotificationHandler` |
| セマフォの資源返却 | `tSemaphore::eiNotificationHandler` |
| イベントフラグのセット | `tEventflag::eiNotificationHandler` |
| データキューへの送信 | `tDataqueue::eiNotificationHandler` |

通知に失敗した場合のエラー通知も8種類から選択可能（`ciErrorNotificationHandler` で接続）。

```tecs-cdl
// 1秒周期でイベントフラグをセットする例
cell tCyclicNotifier Cyclic {
    attribute             = C_EXP("TA_STA");
    cycleTime             = 1000000;
    flagPattern           = C_EXP("0x01");
    ciNotificationHandler = MyFlag.eiNotificationHandler;
};
```

---

## 共通パターン

### タスクコンテキスト / 非タスクコンテキスト

すべてのカーネルオブジェクトは `eXxx`（タスクコンテキスト用）と `eiXxx`（非タスクコンテキスト用、`ei` プレフィックス）の2種類の受け口を持つ。非タスクコンテキストでは待ちを伴わない操作のみ可能（ポーリング・signal 等）。

### idx_is_id

ASP3 のカーネルオブジェクトは `idx_is_id` 指定子を使うため、`CELLIDX idx` がそのままカーネルの ID として使われる。

## See Also

- [[rtos-integration]] ([RTOS 連携](topics/rtos-integration.md)) — ASP3/ATK2 連携の全体像
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS のアーキテクチャ・バージョン履歴
- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — セル記述の構文
- [[implementation-patterns]] ([実装パターン](concepts/implementation-patterns.md)) — factory による CRE_XXX 生成の仕組み
- [[plugins]] ([プラグイン](references/plugins.md)) — NotifierPlugin 等カーネル対応プラグイン
