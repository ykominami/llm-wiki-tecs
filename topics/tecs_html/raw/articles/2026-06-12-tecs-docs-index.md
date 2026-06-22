---
title: "TECS マニュアル (目次)"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\_build\\html-2\\index.html"
type: articles
ingested: 2026-06-12
tags: [tecs, index, documentation, asp3, atk2, mruby, ev3rt, tinet, tlsf]
summary: "TECS公式ドキュメントのトップレベル目次。CDL仕様・実装モデル・ASP3+TECS・ATK2+TECS・mruby on ev3rt+tecs・mruby on GR-PEACH+TECS・TINET+TECS・TLSF+TECSの各ドキュメントへのリンク一覧。"
---

# TECS マニュアル

課題: to be filled in

目次:

## ライセンスと仕様

- TECS マニュアルのライセンス
  - TECS WG --- TECS の開発母体
- 組込みコンポーネントシステム TECS 仕様
- TECS V1.4.0 ～ V1.7.0 の新機能
  - TECS V1.7.0 の新機能
  - TECS V1.6.1 の新機能
  - TECS V1.5.0 の新機能
  - TECS V1.4.0 の新機能

## TECS CDL リファレンス

- TECS コンポーネント図 (TCDref)
  - 概要
  - TECS コンポーネント図の書き方
- TECS コンポーネント記述言語 (TECS CDL)
  - 概要 / 対応バージョン / 共通事項 / TECS CDL の記述内容
  - 未記載事項 / 字句 / 型 / 式
  - 名前有効範囲 / 名前付けの慣習 / 前置部
  - シグニチャ記述 / セルタイプ記述 / 複合セルタイプ記述
  - 組上げ記述 (セル記述) / ネームスペース / リージョン

## TECS コンポーネント実装モデル

- ユーザー実装モデルとシステム実装モデル
- セルタイプコード / 初期化コード / ファクトリ
- FOREACH_CELL マクロ / セルタイプコードでのアロケータ / マクロ
- ファイルの一覧

## プラットフォーム別リファレンス

### ASP3+TECS

- ASP3+TECSについて
- タスク ― `tTask`
- イベントフラグ ― `tEventflag`
- データキュー― `tDataqueue`
- タイムイベント通知
- セマフォ ― `tSemaphore`
- 優先度データキュー ― `tPriorityDataqueue`
- 固定長メモリプール ― `tFixedSizeMemoryPool`
- 初期化ルーチン ― `tInitializeRoutine`
- 終了処理ルーチン ― `tTerminateRoutine`
- 割込みサブルーチン ― `tISR`

### ATK2+TECS

- ATK2+TECS について
- カーネル ― `tKernel`
- タスク ― `tTask`
- 割込み管理 ― `tISR`
- カウンタ ― `tCounter`
- アラーム ― `tAlarm`
- リソース ― `tResource`

### mruby on ev3rt+tecs

- バッテリ / ボタン / LEDライト / スピーカ / LCD / モータ
- 超音波センサ / カラーセンサ / ジャイロセンサ / タッチセンサ
- mruby on EV3RT / 共有メモリ / バランサ

### mruby on GR-PEACH+TECS

- GR-PEACHとは / ビルド方法 / LED / RTOS

### TINET+TECS / TLSF+TECS

## ツールリファレンス

- プラグインリファレンスマニュアル
- コマンドリファレンスマニュアル
- 参考リンク
