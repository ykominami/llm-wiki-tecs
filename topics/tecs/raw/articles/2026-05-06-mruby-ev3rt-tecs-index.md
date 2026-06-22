---
title: "mruby on ev3rt+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/mruby-on-ev3rt+tecs/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, mruby, ev3rt, ruby, robot, lego-mindstorms, ev3, sensor, motor, rtos, toppers, embedded]
summary: "TOPPERS/EV3RT 上で mruby（軽量 Ruby）を TECS コンポーネントとして提供するドキュメントの目次。バッテリ・ボタン・LED・スピーカ・LCD・モータ・RTOS機能・カラーセンサ・ジャイロセンサ・超音波センサ・タッチセンサ・共有変数・バランサの14コンポーネントを網羅。"
---

# mruby on ev3rt+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/mruby-on-ev3rt+tecs/index.html  
**ダウンロード**: TOPPERS 公式サイト（mruby_ev3rt セクション）

## 概要

TOPPERS/EV3RT（LEGO Mindstorms EV3 用 RTOS）上で mruby（軽量 Ruby 実装）を TECS コンポーネントとして利用するためのドキュメント。Ruby コードから EV3 ロボットのハードウェアを制御する。

## コンポーネント一覧

| コンポーネント | カテゴリ | 内容 |
|-------------|--------|------|
| **Battery（バッテリ）** | デバイス | バッテリ残量・電圧取得 |
| **Button（ボタン）** | デバイス | EV3 ブリック上のボタン入力 |
| **LED ライト** | デバイス | ブリックのインジケータ LED 制御 |
| **スピーカ** | デバイス | ブザー・サウンド出力 |
| **LCD** | デバイス | EV3 ディスプレイ表示 |
| **モータ** | アクチュエータ | サーボモータの速度・角度制御 |
| **RTOS 機能** | OS | タスク管理・同期など RTOS サービス |
| **カラーセンサ** | センサ | 色・反射光・環境光の測定 |
| **ジャイロセンサ** | センサ | 角速度・角度の測定 |
| **超音波センサ** | センサ | 距離の測定 |
| **タッチセンサ** | センサ | 接触・押下の検出 |
| **共有変数（SharedMemory）** | メモリ | コンポーネント間のデータ共有 |
| **バランサ** | アルゴリズム | 倒立振子バランス制御 |

## 他の RTOS 連携との位置づけ

| 連携 | 対象 | 特徴 |
|------|------|------|
| **ASP3+TECS** | TOPPERS/ASP3（μITRON） | 汎用組込みシステム向け |
| **ATK2+TECS** | TOPPERS/ATK2（AUTOSAR OS） | 車載向け組込みシステム |
| **mruby on ev3rt+TECS** | TOPPERS/EV3RT | LEGO EV3 ロボット向け、Ruby スクリプト対応 |
| **mruby on GR-PEACH+TECS** | TOPPERS/GR-PEACH | マイコンボード向け、Ruby スクリプト対応 |
