---
title: "ASP3+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/asp3/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, asp3, toppers, rtos, task, semaphore, eventflag, dataqueue, isr, memory-pool, timer, kernel, component]
summary: "TOPPERS/ASP3 カーネルの TECS コンポーネント化ドキュメントの目次。tTask・tEventflag・tDataqueue・tSemaphore・tPriorityDataqueue・tFixedSizeMemoryPool・tInitializeRoutine・tTerminateRoutine・tISR・時間イベント通知の11カーネルオブジェクトを網羅。各セクションは使用方法・リファレンス（セルタイプ/シグニチャ）・実装詳細の構成。"
---

# ASP3+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/asp3/index.html  
**ベースカーネル**: [TOPPERS/ASP3](https://www.toppers.jp/asp3-kernel.html)

## 概要

TOPPERS/ASP3 カーネルの各機能を TECS コンポーネントとして提供するドキュメント。各セクションは以下の構成を持つ:

- **使用方法** — セルの生成方法・制御方法
- **リファレンス** — セルタイプ定義・シグニチャ定義
- **実装の詳細** — 生成コードの構造・サービスコール

## カーネルオブジェクト一覧

| コンポーネント | ページ | 内容 |
|-------------|--------|------|
| 基本概念 | `basic.html` | カーネルオブジェクトの ID 番号 |
| **tTask** | `task.html` | タスクの生成・制御・サービスコール |
| **tEventflag** | `eventflag.html` | イベントフラグの操作 |
| **tDataqueue** | `dataqueue.html` | データキューの操作 |
| **時間イベント通知** | `timeeventnotifier.html` | 周期通知・アラーム通知・変数操作・タスク起動・セマフォ返却・イベントフラグ・データキュー送信・ハンドラ関数・エラー通知 |
| **tSemaphore** | `semaphore.html` | セマフォによる同期 |
| **tPriorityDataqueue** | `prioritydataqueue.html` | 優先度付きデータキュー |
| **tFixedSizeMemoryPool** | `fixedsizememorypool.html` | 固定長メモリプールの確保・解放 |
| **tInitializeRoutine** | `initializeroutine.html` | 初期化ルーティン |
| **tTerminateRoutine** | `terminateroutine.html` | 終了処理ルーティン |
| **tISR** | `isr.html` | 割り込みサービスルーティン |

## 各セクションの詳細構成

### tTask（タスク）

- **使用方法**: タスクの生成、タスク制御
- **リファレンス**: セルタイプ・シグニチャ定義
- **実装の詳細**: タスク生成・メインルーティン・サービスコール

### tEventflag（イベントフラグ）

- **使用方法**: イベントフラグの生成・制御
- **リファレンス**: セルタイプ・シグニチャ
- **実装の詳細**

### tDataqueue（データキュー）

- **リファレンス**: セルタイプ・シグニチャ
- **実装の詳細**

### 時間イベント通知（tTimeEventNotifier）

7種類の通知方法:
1. 周期通知（Cyclic）
2. アラーム通知（Alarm）
3. 変数操作（Variable）
4. タスク起動（Task Activation）
5. セマフォ返却（Semaphore Return）
6. イベントフラグ（Event Flag）
7. データキュー送信（Data Queue Send）

その他:
- ハンドラ関数
- エラー通知
- 制御機構・サービスコール

## 関連リソース

- TOPPERS/ASP3 カーネル仕様: https://www.toppers.jp/asp3-kernel.html
- GitHub ソース: https://github.com/toppers/tecs-docs/blob/master/docs/asp3/
