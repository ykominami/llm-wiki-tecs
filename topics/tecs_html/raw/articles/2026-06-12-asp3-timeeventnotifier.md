---
title: "タイムイベント通知 (ASP3+TECS)"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\_build\\html-2\\asp3\\timeeventnotifier.html"
type: articles
ingested: 2026-06-12
tags: [tecs, asp3, time-event, cyclic-notifier, alarm-notifier, periodic, timer]
summary: "ASP3+TECSのタイムイベント通知（周期通知・アラーム通知）の仕様と使用方法。tCyclicNotifier・tAlarmNotifier・tCyclicHandler・tAlarmHandlerセルタイプと各種通知方法（変数設定・タスク起動・起床・セマフォ・イベントフラグ・データキュー・ハンドラ関数）を詳解。"
---

# タイムイベント通知 (ASP3+TECS)

タイムイベント通知は、時間の経過 (タイムイベントの発生) をアプリケーションに通知する機能です。

タイムイベント通知には以下の2種類があります:

- **周期通知** — 動作開始要求後、指定した周期で繰り返し通知。通知時刻 = 起動時刻 + 通知位相 + 通知周期×(n-1)。`TA_PHS` 属性指定時は生成時刻が基準。
- **アラーム通知** — サービスコールで指定した相対時間後に1回通知。

## 通知方法一覧

| 通知方法 | 対応する(疑似)コード |
|---------|-------------------|
| タイムイベントハンドラの呼出し | `handler.ciHandlerBody.main();` |
| 変数の設定 | `*setVariableAddress = setVariableValue;` |
| 変数のインクリメント | `++*incrementedVariableAddress;` |
| タスクの起動 | `er = act_tsk(handler.id);` |
| タスクの起床 | `er = wup_tsk(handler.id);` |
| セマフォの資源の返却 | `er = sig_sem(handler.id);` |
| イベントフラグのセット | `er = set_flg(handler.id, flagPattern);` |
| データキューへの送信 | `er = psnd_dtq(handler.id, dataqueueSentValue);` |

最後の5つはエラーを返す場合があります。エラー通知も別途設定可能 [NGKI3690]:

| エラー通知方法 | 対応する(疑似)コード |
|--------------|-------------------|
| なし | — |
| 変数の設定 | `*setVariableAddressForError = er;` |
| 変数のインクリメント | `++*incrementedVariableAddressForError;` |
| タスクの起動 | `act_tsk(errorHandler.id);` |
| タスクの起床 | `wup_tsk(errorHandler.id);` |
| セマフォの資源の返却 | `sig_sem(errorHandler.id);` |
| イベントフラグのセット | `set_flg(errorHandler.id, flagPatternForError);` |
| データキューへの送信 | `psnd_dtq(errorHandler.id, er);` |

エラー通知が失敗した場合はエラーが無視されます [NGKI3691]。

## 使用方法

### 周期通知・アラーム通知の生成

```tecs-cdl
// 周期通知
cell tCyclicNotifier Cyclic {
    attribute = C_EXP("TA_STA"); // 生成直後から動作開始
    cycleTime = 1000000; // 1,000,000 マイクロ秒 (1秒) 周期
};

// アラーム通知
cell tAlarmNotifier Alarm {
};
```

### 変数の設定・インクリメントによる通知

```c
// app.h
extern intptr_t foo_variable;
// app.c
intptr_t foo_variable;
```

```tecs-cdl
import_C("app.h");
cell tAlarmNotifier Alarm {
    setVariableAddress = C_EXP("&foo_variable");
    setVariableValue = 42;
};
```

インクリメントの場合:

```tecs-cdl
import_C("app.h");
cell tAlarmNotifier Alarm {
    incrementedVariableAddress = C_EXP("&foo_variable");
};
```

### タスクの起動・起床による通知

```tecs-cdl
cell tTask MyTask { /* 省略 */ };
cell tAlarmNotifier Alarm {
    ciNotificationHandler = MyTask.eiActivateNotificationHandler;  // 起動
    // または
    // ciNotificationHandler = MyTask.eiWakeUpNotificationHandler;  // 起床
};
```

### セマフォの返却による通知

```tecs-cdl
cell tSemaphore MySemaphore { /* 省略 */ };
cell tAlarmNotifier Alarm {
    ciNotificationHandler = MySemaphore.eiNotificationHandler;
};
```

### イベントフラグのセットによる通知

```tecs-cdl
cell tEventflag MyEventFlag { /* 省略 */ };
cell tAlarmNotifier Alarm {
    ciNotificationHandler = MyEventFlag.eiNotificationHandler;
    flagPattern = 1;
};
```

### データキューへの送信による通知

```tecs-cdl
cell tDataqueue MyDataqueue { /* 省略 */ };
cell tAlarmNotifier Alarm {
    ciNotificationHandler = MyDataqueue.eiNotificationHandler;
    dataqueueSentValue = 0xdeadbeef;
};
```

### ハンドラ関数による通知

`tAlarmNotifier`/`tCyclicNotifier` の代わりに `tAlarmHandler`/`tCyclicHandler` を使用します。

```c
// tMyCellType.c
void eiHandlerBody_main(CELLIDX idx)
{
    CELLCB  *p_cellcb = GET_CELLCB(idx);
    // ...
}
```

```tecs-cdl
celltype tMyCellType {
    entry siHandlerBody eiHandlerBody;
};

cell tMyCellType MyCell {};
cell tAlarmHandler Alarm {
    ciHandlerBody = MyCell.eiHandlerBody;
};
```

## セルタイプリファレンス

### tCyclicNotifier

周期通知を生成・制御するセルタイプ。`CRE_CYC` 静的APIによる生成。

主な属性:
- `attribute` — 周期通知属性（`TA_STA`: 生成直後から動作開始、`TA_PHS`: 位相基準を生成時刻に）
- `cycleTime` — 通知周期（マイクロ秒）
- `cyclePhase` — 通知位相（マイクロ秒）
- `setVariableAddress` / `setVariableValue` — 変数設定通知
- `incrementedVariableAddress` — 変数インクリメント通知
- `flagPattern` — イベントフラグパターン
- `dataqueueSentValue` — データキュー送信値

受け口: `eCyclicNotifier` (sCyclicNotifier)、`eiNotificationHandler` (siNotificationHandler)

呼び口: `ciNotificationHandler` (siNotificationHandler)

### tAlarmNotifier

アラーム通知を生成・制御するセルタイプ。`CRE_ALM` 静的APIによる生成。

属性・受け口・呼び口は `tCyclicNotifier` と同様（`cycleTime`/`cyclePhase`/`attribute` は除く）。

受け口: `eAlarmNotifier` (sAlarmNotifier)、`eiNotificationHandler` (siNotificationHandler)

### tCyclicHandler / tAlarmHandler

ハンドラ関数による通知用。`ciHandlerBody` (siHandlerBody) 呼び口を持つ。

### シグニチャ siNotificationHandler / siHandlerBody

- `siHandlerBody::main()` — タイムイベントハンドラのメインルーチン
- `siNotificationHandler` — タスク起動・起床などの通知ハンドラ用シグニチャ
