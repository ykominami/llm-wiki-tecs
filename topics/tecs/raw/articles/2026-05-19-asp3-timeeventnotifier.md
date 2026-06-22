---
title: "ASP3+TECS tAlarmNotifier/tCyclicNotifier タイムイベント通知リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\timeeventnotifier.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, time-event, talarmnotifier, tcyclicnotifier, sinotificationhandler, celltype, alarm, cyclic, notification]
summary: "TOPPERS/ASP3 のタイムイベント通知（周期通知/アラーム通知）を TECS コンポーネントとして扱う tCyclicNotifier/tAlarmNotifier セルタイプ。8種類の通知方法（ハンドラ呼出し/変数設定/インクリメント/タスク起動・起床/セマフォ/イベントフラグ/データキュー）と8種類のエラー通知方法を持つ。ciNotificationHandler/ciErrorNotificationHandler で他セルタイプの ei...NotificationHandler 受け口と結合。周期通知は CRE_CYC、アラーム通知は CRE_ALM でファクトリ生成。"
---

# ASP3+TECS tAlarmNotifier/tCyclicNotifier タイムイベント通知リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\timeeventnotifier.rst`

## 概要

タイムイベント通知は時間の経過をアプリケーションに通知する機能。2種類のセルタイプが用意されている:

- **tAlarmNotifier** — アラーム通知（指定した相対時間後に1回だけ通知）
- **tCyclicNotifier** — 周期通知（指定した周期で繰り返し通知）

### 通知方法（8種類）

| 通知方法 | 結合する受け口 |
|----------|----------------|
| タイムイベントハンドラの呼出し | `tTimeEventHandler::eiNotificationHandler` |
| 変数の設定 | 結合不要（`setVariableAddress`/`setVariableValue` で指定） |
| 変数のインクリメント | 結合不要（`incrementedVariableAddress` で指定） |
| タスクの起動 | `tTask::eiActivateNotificationHandler` |
| タスクの起床 | `tTask::eiWakeUpNotificationHandler` |
| セマフォの資源の返却 | `tSemaphore::eiNotificationHandler` |
| イベントフラグのセット | `tEventflag::eiNotificationHandler` |
| データキューへの送信 | `tDataqueue::eiNotificationHandler` |

エラー通知も同様の8種類の方法が利用可能（エラーが発生しない通知方法には不要）。

## tAlarmNotifier セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("ALMID_$id$")` — ID（省略可） |
| `attribute` | attr | `TA_NULL`（省略可） |
| `ignoreErrors` | attr | エラー通知未指定時の警告を抑制（デフォルト false） |
| `setVariableAddress` | attr | 変数設定通知先アドレス（`C_EXP("&var")`） |
| `setVariableValue` | attr | 変数設定値 |
| `incrementedVariableAddress` | attr | インクリメント通知先アドレス |
| `flagPattern` | attr | イベントフラグセット通知のパターン |
| `dataqueueSentValue` | attr | データキュー送信値 |
| `setVariableAddressForError` | attr | エラー通知用変数設定アドレス |
| `incrementedVariableAddressForError` | attr | エラー通知用インクリメントアドレス |
| `flagPatternForError` | attr | エラー通知用フラグパターン |
| `ciNotificationHandler` | call | 通知先結合ポート（siNotificationHandler） |
| `ciErrorNotificationHandler` | call | エラー通知先結合ポート（siNotificationHandler） |
| `eAlarm` | entry | アラーム通知制御・状態参照（タスクコンテキスト） |
| `eiAlarm` | entry | アラーム通知制御（非タスクコンテキスト） |

## tCyclicNotifier セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("CYCID_$id$")` — ID（省略可） |
| `attribute` | attr | `TA_STA`（生成時に動作開始）/`TA_PHS`（生成時刻を基準時刻）（省略可） |
| `cycleTime` | attr | 通知周期（マイクロ秒） |
| `cyclePhase` | attr | 通知位相（マイクロ秒、デフォルト 0） |
| `ignoreErrors` | attr | エラー通知未指定時の警告を抑制（デフォルト false） |
| `setVariableAddress` / `setVariableValue` | attr | 変数設定通知（他と排他） |
| `incrementedVariableAddress` | attr | インクリメント通知（他と排他） |
| `flagPattern` | attr | フラグセット通知値 |
| `dataqueueSentValue` | attr | データキュー送信値 |
| `setVariableAddressForError` / `incrementedVariableAddressForError` / `flagPatternForError` | attr | エラー通知用 |
| `ciNotificationHandler` | call | 通知先結合ポート |
| `ciErrorNotificationHandler` | call | エラー通知先結合ポート |
| `eCyclic` | entry | 周期通知制御・状態参照（タスクコンテキスト） |

## 使用例

### ハンドラ呼び出しによる通知

```tecs-cdl
cell tCyclicNotifier Cyclic {
    attribute = C_EXP("TA_STA");
    cycleTime = 1000000; // 1秒周期
    ciNotificationHandler = MyHandler.eiNotificationHandler;
};
```

### イベントフラグによる通知

```tecs-cdl
cell tAlarmNotifier Alarm {
    flagPattern = C_EXP("0x01");
    ciNotificationHandler = MyFlag.eiNotificationHandler;
};
```

### 変数設定による通知（結合不要）

```tecs-cdl
import_C("app.h");
cell tAlarmNotifier Alarm {
    setVariableAddress = C_EXP("&foo_variable");
    setVariableValue = 42;
};
```

## ファクトリ

```tecs-cdl
// tCyclicNotifier
factory {
    write("tecsgen.cfg", "CRE_CYC(%s, { %s, { ... }, %s, %s });",
          id, attribute, cycleTime, cyclePhase);
};

// tAlarmNotifier
factory {
    write("tecsgen.cfg", "CRE_ALM(%s, { %s, { ... } });",
          id, attribute);
};
```

通知方法に関する属性はTECSジェネレータプラグインが処理し、静的API引数の通知ハンドラ部分 `{ ... }` を自動生成する。
