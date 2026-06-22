---
title: "ATK2+TECS リファレンス"
summary: "ATK2（AUTOSAR OS）とTECSを組み合わせたカーネルオブジェクトのリファレンス。tKernel・tTask・tAlarm・tCounterの各セルタイプ属性と受け口。"
tags: [tecs, atk2, autosar, kernel, task, alarm, counter]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: moderate
---

# ATK2+TECS リファレンス

ATK2（AUTOSAR OS）と TECS を組み合わせた場合のコンポーネントリファレンス。ソース: TECS Documentation Chapter 8。

---

## tKernel — カーネル (8.2)

カーネルの生成を行うコンポーネント。

### CDL記述例

```cdl
celltype tMyCellType {
    entry sHookBody eStartupHookBody;
    entry sHookBody ePreTaskHookBody;
    entry sHookBody ePostTaskHookBody;
    entry sHookBody eErrorHookBody;
    entry sHookBody eShutdownHookBody;
};

cell tMyCellType MyCell {};

cell tKernel MyKernel {
    cStartupHookBody[0] = MyCell.eStartupHookBody;
    cPreTaskHookBody    = MyCell.ePreTaskHookBody;
    cPostTaskHookBody   = MyCell.ePostTaskHookBody;
    cErrorHookBody      = MyCell.eErrorHookBody;
    cShutdownHookBody[0] = MyCell.eShutdownHookBody;
    status            = "EXTENDED";
    useGetServiceId   = TRUE;
    useParameterAccess = TRUE;
    StackMonitoring   = TRUE;
    stackSize         = 512;
    ScalabilityClass  = "SC1";
};
```

### 属性

| 属性 | デフォルト | 説明 |
|------|-----------|------|
| `char_t * name` | `C_EXP("$cell$")` | カーネル名 |
| `char_t * status` | `"EXTENDED"` | エラーコード種別（`"EXTENDED"` / `"STANDARD"`） |
| `bool_t useGetServiceId` | `FALSE` | サービスID取得機能 |
| `bool_t useParameterAccess` | `FALSE` | パラメータアクセス機能 |
| `bool_t StackMonitoring` | `FALSE` | スタックモニタリング |
| `size_t stackSize` | — | システムスタックサイズ（バイト） |
| `char_t * ScalabilityClass` | `"SC1"` | スケーラビリティクラス |

---

## tTask — タスク (8.3)

### 属性

| 属性 | 説明 |
|------|------|
| `char_t * name` | タスク名 |
| `char_t * schedule` | スケジューリング種別（`"FULL"` / `"NON"`） |
| `uint8_t priority` | 起動優先度 |
| `size_t stackSize` | スタックサイズ（バイト） |
| `bool_t autoStart` | 自動起動フラグ |
| `char_t * event` | イベント名 |
| `char_t * resource` | 占有リソース名 |

### 受け口 / 呼び口

| ポート | シグニチャ | 説明 |
|--------|-----------|------|
| `eTask` | `sEventTask` | タスクイベント制御 |
| `eTaskHook` | `sEventHook` | タスクフック |
| `eTaskISR2` | `sEventISR2` | ISR2からのイベント設定 |
| `cBody` | `sTaskBody` | タスク本体（呼び口） |

---

## tAlarm — アラーム (8.4)

時間管理に基づいてコールバックを呼び出すコンポーネント。

### 属性

| 属性 | 説明 |
|------|------|
| `char_t * name` | アラーム名 |
| `bool_t autoStart` | 自動起動フラグ |
| `uint32_t alarmTime` | 初回起動時刻 |
| `uint32_t cycleTime` | 周期（0=一回のみ） |

---

## tCounter — カウンタ (8.5)

### 属性

| 属性 | 説明 |
|------|------|
| `char_t * name` | カウンタ名 |
| `uint32_t maxAllowedValue` | 最大値 |
| `uint32_t ticksPerBase` | 基本チック数 |
| `uint32_t minCycle` | 最小周期 |

---

## See Also

- [[asp3-tecs-reference|ASP3+TECSリファレンス]] ([ASP3+TECSリファレンス](asp3-tecs-reference.md)) — TOPPERS/ASP3版
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — CDL文法
