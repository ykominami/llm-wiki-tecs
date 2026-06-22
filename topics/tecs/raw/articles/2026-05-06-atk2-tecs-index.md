---
title: "ATK2+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/atk2+tecs/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, atk2, autosar, toppers, rtos, task, isr, counter, alarm, resource, kernel, component]
summary: "TOPPERS/ATK2（AUTOSAR OS）の TECS コンポーネント化ドキュメントの目次。tKernel・tTask・tISR・tCounter・tAlarm・tResource の6コンポーネントを提供。各セクションは使用方法（生成・制御）とリファレンス（セルタイプ/シグニチャ）の構成。"
---

# ATK2+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/atk2+tecs/index.html  
**ベースカーネル**: TOPPERS/ATK2（AUTOSAR OS）

## 概要

TOPPERS/ATK2 カーネル（AUTOSAR OS 準拠）の各機能を TECS コンポーネントとして提供するドキュメント。ASP3+TECS と同様に、各セクションは以下の構成を持つ:

- **使用方法** — コンポーネントの生成・制御方法
- **リファレンス** — セルタイプ定義・シグニチャ定義

## カーネルオブジェクト一覧

| コンポーネント | 内容 |
|-------------|------|
| **ATK2+TECS について** | ATK2+TECS の概要 |
| **tKernel** | カーネルの生成・管理 |
| **tTask** | タスクの生成・制御 |
| **tISR** | 割り込み管理（割り込みの生成） |
| **tCounter** | カウンタの生成 |
| **tAlarm** | アラームの生成 |
| **tResource** | リソースの生成（排他制御） |

## ASP3+TECS との比較

| 機能 | ASP3+TECS | ATK2+TECS |
|------|-----------|-----------|
| 対象カーネル | TOPPERS/ASP3（μITRON準拠） | TOPPERS/ATK2（AUTOSAR OS準拠） |
| タスク | tTask | tTask |
| 割り込み | tISR | tISR |
| セマフォ | tSemaphore | ―（AUTOSAR はリソースで代替） |
| イベントフラグ | tEventflag | ― |
| データキュー | tDataqueue | ― |
| カウンタ | ― | tCounter |
| アラーム | ― | tAlarm |
| リソース | ― | tResource |
| カーネルセル | ― | tKernel |

## 各セクションの詳細構成

### tKernel（カーネル）

- **使用方法**: カーネルの生成
- **リファレンス**: セルタイプ・シグニチャ定義

### tTask（タスク）

- **使用方法**: タスクの生成、タスク制御
- **リファレンス**: セルタイプ・シグニチャ定義

### tISR（割り込み管理）

- **使用方法**: 割り込みの生成
- **リファレンス**: セルタイプ・シグニチャ定義

### tCounter（カウンタ）

- **使用方法**: カウンタの生成
- **リファレンス**: セルタイプ・シグニチャ定義

### tAlarm（アラーム）

- **使用方法**: アラームの生成
- **リファレンス**: セルタイプ・シグニチャ定義

### tResource（リソース）

AUTOSAR OS のリソース機構（優先度逆転防止の排他制御）

- **使用方法**: リソースの生成
- **リファレンス**: セルタイプ・シグニチャ定義
