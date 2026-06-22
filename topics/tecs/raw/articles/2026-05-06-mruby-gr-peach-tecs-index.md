---
title: "mruby on GR-PEACH+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/mruby-on-gr-peach+tecs/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, mruby, gr-peach, renesas, ruby, rtos, asp3, multi-vm, toppers, embedded, microcontroller]
summary: "Renesas GR-PEACH マイコンボード上で mruby を TECS コンポーネントとして動作させるフレームワークのドキュメント。マルチ VM サポート（mruby VM ごとに ASP3 タスクを割り当て）、ビルド方法・アプリ開発方法・RTOS 機能・LED 制御の4セクション構成。"
---

# mruby on GR-PEACH+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/mruby-on-gr-peach+tecs/index.html  
**対象ハードウェア**: Renesas GR-PEACH マイコンボード

## 概要

Renesas GR-PEACH マイコンボード上で mruby（軽量 Ruby 実装）を TECS コンポーネントとして動作させるフレームワーク。

### 主な特徴

- **マルチ VM サポート**: mruby VM ごとに TOPPERS/ASP3 カーネルのタスクを割り当てる
- **シリアル出力**: mruby の `p`・`puts`・`print` メソッドがシリアルインターフェース経由でデータを送信する
- **コンポーネントアーキテクチャ**: TECS 統合によるモジュラー設計

## セクション構成

| セクション | 内容 |
|-----------|------|
| **ビルド方法** | プロジェクトのビルド手順 |
| **アプリケーションの開発方法** | GR-PEACH 上での mruby アプリ開発ガイド |
| **RTOS 機能** | TOPPERS/ASP3 ベースの RTOS 機能（タスク管理等） |
| **LED** | LED の制御 |

## ev3rt+TECS との比較

| 項目 | mruby on ev3rt+TECS | mruby on GR-PEACH+TECS |
|------|-------------------|----------------------|
| 対象ハードウェア | LEGO Mindstorms EV3 | Renesas GR-PEACH |
| 用途 | 教育用ロボット | 汎用マイコンボード |
| コンポーネント数 | 13（センサ・モータ等） | 4（RTOS・LED等） |
| マルチ VM | 記載なし | 明示的にサポート |
| ベース OS | EV3RT | TOPPERS/ASP3 |

## 備考

- ドキュメントは一部未完（「課題: to be filled in」セクションあり）
- ev3rt+TECS と比べてコンポーネント数は少ないが、マルチ VM アーキテクチャが明示的に文書化されている
