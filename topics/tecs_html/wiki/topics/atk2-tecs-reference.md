---
title: "ATK2+TECS リファレンス"
summary: "TOPPERS/ATK2（AUTOSAR準拠OS）とTECSを組み合わせたカーネルオブジェクトのリファレンス。tKernel・tTask・tISR・tCounter・tAlarm・tResourceの各セルタイプ。"
tags: [tecs, atk2, autosar, task, isr, counter, alarm, resource, kernel-object]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-atk2-tecs-index.md
  - raw/articles/2026-06-12-atk2-basic.md
  - raw/articles/2026-06-12-atk2-tecs-kernel.md
  - raw/articles/2026-06-12-atk2-tecs-task.md
  - raw/articles/2026-06-12-atk2-tecs-isr.md
  - raw/articles/2026-06-12-atk2-counter.md
  - raw/articles/2026-06-12-atk2-alarm.md
  - raw/articles/2026-06-12-atk2-tecs-resource.md
  - raw/articles/2026-06-12-atk2-tecs-event.md
volatility: moderate
---

# ATK2+TECS リファレンス

TOPPERS/ATK2（AUTOSAR準拠OS）とTECSを組み合わせた場合のコンポーネントリファレンス。AUTOSAR OSのカーネルオブジェクトをTECSセルタイプとして扱います。

ATK2はスケーラビリティクラス（SC1〜SC4）をサポートし、クラスによって利用可能な機能が異なります。

---

## tKernel — カーネル制御

カーネル全体の制御・状態取得を行うセルタイプです。

### CDL記述例

```cdl
cell tKernel Kernel {
    stackSize        = 512;
    ScalabilityClass = SC1;
};
```

### sKernelTask シグニチャ（タスクコンテキスト用）

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `schedule()` | `Schedule` | スケジューラ呼び出し |
| `enableAllInterrupts()` | `EnableAllInterrupts` | 全割込み許可 |
| `disableAllInterrupts()` | `DisableAllInterrupts` | 全割込み禁止 |
| `resumeAllInterrupts()` | `ResumeAllInterrupts` | 全割込み再開 |
| `resumeOsInterrupts()` | `ResumeOSInterrupts` | OSマスク割込み再開 |
| `suspendOsInterrupts()` | `SuspendOSInterrupts` | OSマスク割込み停止 |
| `getActiveApplicationMode()` | `GetActiveApplicationMode` | 現在アプリモード取得 |
| `shutdownOs(error)` | `ShutdownOS` | OS停止 |
| `startOs(mode)` | `StartOS` | OS起動 |

---

## tTask — タスク

プログラムの並行実行の単位。AUTOSAR OSではBasic Task（非待ち）とExtended Task（待ち可能）の2種類があります。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sTaskBody eTaskBody;
};
cell tMyCellType MyCell {};

cell tTask MyTask {
    stackSize  = 1024;
    priority   = 42;
    activation = 1;
    schedule   = "Full";   // フルプリエンプティブ
    cBody      = MyCell.eTaskBody;
};
```

### 属性

| 属性 | デフォルト | 説明 |
|------|-----------|------|
| `TaskType idx` | `C_EXP($cell$)` | タスクID識別子 |
| `bool_t autoStart` | — | 自動起動の有無 |
| `char_t* appMode[]` | — | 自動起動するアプリケーションモード（複数可） |
| `uint32_t priority` | — | 起動時優先度 |
| `uint32_t activation` | — | 最大起動要求回数 |
| `char_t* schedule` | — | スケジューリングポリシ（`Full`=フルプリエンプティブ, `Non`=ノンプリエンプティブ） |
| `char_t* event[]` | — | タスクが持つイベント（複数可） |
| `char_t* resource[]` | — | タスクが獲得するリソース（複数可） |
| `uint32_t stackSize` | — | スタックサイズ（バイト） |

### 受け口 / 呼び口

| ポート | シグニチャ | 説明 |
|--------|-----------|------|
| `eTask` | `sTask` | タスク制御・状態取得（タスクコンテキスト用） |
| `eTaskISR2` | `sTaskISR2` | タスク制御（ISR2コンテキスト用） |
| `eTaskHook` | `sTaskHook` | タスク制御（フックコンテキスト用） |
| `eTaskEvent` | `sTaskEvent` | イベント操作（Task用） |
| `cBody` | `sTaskBody` | タスク本体（呼び口） |

### sTask シグニチャ（タスクコンテキスト用）

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `activate()` | `ActivateTask` | 起動要求 |
| `terminate()` | `TerminateTask` | タスク終了 |
| `chain()` | `ChainTask` | 自タスク終了+指定タスク起動 |
| `getId(*p_tskid)` | `GetTaskID` | 実行中タスクID取得 |
| `getState(*p_state)` | `GetTaskState` | タスク状態取得 |

### sEventTask シグニチャ（イベント操作、タスク用）

| 関数 | 説明 |
|------|------|
| `set(mask)` | 指定イベントをセット |
| `clear(mask)` | 指定イベントをクリア |
| `get(*p_mask)` | 保持イベントマスク値取得 |
| `wait(mask)` | イベント待ち（Extended Taskのみ） |

---

## tISR — 割込みサービスルーチン

割込みサービスルーチンを登録し、割込み発生時に呼び出すセルタイプ。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sHandlerBody eISRBody;
};
cell tMyCellType MyCell {};

cell tISR MyISR {
    category        = 2;         // C2ISR（OSサービス呼出し可）
    priority        = 15;
    entryNumber     = 48;        // 割込み番号
    interruptsource = "ENABLE";  // SC3/SC4のみ
    cBody           = MyCell.eISRBody;
};
```

### 属性

| 属性 | 説明 |
|------|------|
| `char_t* name` | 割込み名（省略時はセル名） |
| `uint32_t category` | ISRカテゴリ（1=C1ISR: 高速割込み, 2=C2ISR: OSサービス呼出し可） |
| `uint32_t priority` | 割込み優先度 |
| `uint32_t entryNumber` | 割込み番号 |
| `char_t* interruptsource` | 割込み要因初期状態（`ENABLE`/`DISABLE`、SC3/SC4のみ） |
| `char_t* resource` | 獲得するリソース（複数可） |

### sHandlerBody シグニチャ

| 関数 | 説明 |
|------|------|
| `main()` | 割込みハンドラ本体 |

---

## tCounter — カウンタ

処理タイミング通知用のオブジェクト。アラームやスケジュールテーブルに接続して使用します。

### CDL記述例

```cdl
cell tCounter MyCounter {
    counterType         = "SOFTWARE";
    minimumCycle        = 10;
    maximumAllowedValue = 100;
};
```

### 属性

| 属性 | 説明 |
|------|------|
| `uint8_t id` | カウンタID |
| `char_t* name` | カウンタ名（省略時はセル名） |
| `char_t* counterType` | カウンタタイプ（`HARDWARE`=ハードウェアカウンタ, `SOFTWARE`=ソフトウェアカウンタ） |
| `uint32_t minimumCycle` | アラームが指定できる最小周期値 |
| `uint32_t maximumAllowedValue` | ティックの最大値 |
| `uint32_t ticksPerBase` | カウンタ固有値（OS不使用） |

### sCounter シグニチャ

| 関数 | 説明 |
|------|------|
| `signal()` | カウンタをティックアップ（ソフトウェアカウンタ用） |

---

## tAlarm — アラーム

カウンタに接続して繰り返し処理を実現するオブジェクト。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sHandlerBody eAlarmHandlerBody;
};
cell tMyCellType MyCell {};

cell tAlarm MyAlarm {
    counter   = "MyCounter";       // 接続するカウンタ名
    action    = "ALARMCALLBACK";   // コールバック呼出し
    alarmTime = 10;                // 初回満了時刻
    cycleTime = 10;                // 周期（0=単発）
    cBody     = MyCell.eAlarmHandlerBody;
};
```

### 属性

| 属性 | デフォルト | 説明 |
|------|-----------|------|
| `char_t* name` | `$cell$` | アラーム名 |
| `uint8_t id` | `$ID$` | アラームID |
| `char_t* counter` | — | 接続するカウンタ名 |
| `char_t* action` | — | アクション（`SETEVENT`/`ACTIVATETASK`/`ALARMCALLBACK`） |
| `char_t* task` | OMISSIBLE | 起動タスク名（`ACTIVATETASK`/`SETEVENT`時） |
| `char_t* event` | OMISSIBLE | セットするイベント名（`SETEVENT`時） |
| `char_t* callbackName` | OMISSIBLE | コールバック名（`ALARMCALLBACK`時） |
| `bool_t autoStart` | — | 自動起動の有無 |
| `uint32_t alarmTime` | 0 | 自動起動時の初回満了時刻 |
| `uint32_t cycleTime` | 0 | 周期（0=単発アラーム） |
| `char_t* appMode[]` | OMISSIBLE | 自動起動するアプリモード |

### sAlarm シグニチャ（タスク/ISR2用）

| 関数 | 説明 |
|------|------|
| `getBase(*p_info)` | アラーム情報取得 |
| `get(*p_tick)` | 満了までのティック数取得 |
| `setRelative(incr, cycle)` | 相対時刻で設定 |
| `setAbsolute(start, cycle)` | 絶対時刻で設定 |
| `cancel()` | アラーム停止 |

---

## tResource — リソース

タスク・ISR間の排他制御（優先度天井プロトコル）を提供するオブジェクト。

### CDL記述例

```cdl
celltype tMyCellType {
    call sResource cResource;
};
cell tMyCellType MyCell {};

cell tResource MyResource {
    property = "STANDARD";
    // eResource = MyCell.cResource; （使用側から結合）
};
```

### 属性

| 属性 | 説明 |
|------|------|
| `int8_t id` | リソースID |
| `char_t* name` | リソース名（省略時はセル名） |
| `char_t* property` | リソース種別（`STANDARD`=標準, `INTERNAL`=内部, `LINKED`=リンク） |
| `char_t* linkedResource` | リンク先リソース名（`LINKED`時） |

### sResource シグニチャ

| 関数 | 説明 |
|------|------|
| `get()` | リソース獲得 |
| `release()` | リソース解放 |

---

## See Also

- [[asp3-tecs-reference|ASP3+TECSリファレンス]] ([ASP3+TECSリファレンス](asp3-tecs-reference.md)) — μITRON準拠OSのカーネルオブジェクト
- [[tecs-implementation-model|実装モデル概要]] ([実装モデル概要](../concepts/tecs-implementation-model.md)) — ファクトリによる静的API生成
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL記述文法
