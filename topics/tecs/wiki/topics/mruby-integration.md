---
title: "TECS × mruby 連携（ev3rt / GR-PEACH）"
category: topics
tags: [tecs, mruby, ruby, ev3rt, gr-peach, renesas, lego-mindstorms, ev3, robot, multi-vm, sensor, motor, rtos]
summary: "mruby（軽量 Ruby）と TECS の連携まとめ。ev3rt（LEGO EV3 ロボット：13コンポーネント）と GR-PEACH（Renesas マイコンボード：マルチVM対応）の2プラットフォームを解説。mruby マルチVM には TLSF アロケータとセットで使用。"
confidence: medium
volatility: warm
verified: 2026-06-11
created: 2026-05-06
updated: 2026-05-29
sources: [raw/articles/2026-05-06-mruby-ev3rt-tecs-index.md, raw/articles/2026-05-06-mruby-gr-peach-tecs-index.md]
---

# TECS × mruby 連携（ev3rt / GR-PEACH）

TECS は mruby（組み込み向けの軽量 Ruby 実装）と連携し、Ruby スクリプトから TECS コンポーネント経由でハードウェア・RTOS を制御できる。

## mruby on ev3rt + TECS

**対象**: TOPPERS/EV3RT（LEGO Mindstorms EV3 用 RTOS）  
**用途**: LEGO EV3 ロボットを Ruby スクリプトで制御

### コンポーネント一覧（13種）

| コンポーネント | カテゴリ | 機能 |
|-------------|--------|------|
| **Battery** | デバイス | バッテリ残量・電圧取得 |
| **Button** | デバイス | EV3 ブリック上のボタン入力 |
| **LED ライト** | デバイス | ブリックのインジケータ LED 制御 |
| **スピーカ** | デバイス | ブザー・サウンド出力 |
| **LCD** | デバイス | EV3 ディスプレイ表示 |
| **モータ** | アクチュエータ | サーボモータの速度・角度制御 |
| **RTOS 機能** | OS | タスク管理・同期などの RTOS サービス |
| **カラーセンサ** | センサ | 色・反射光・環境光の測定 |
| **ジャイロセンサ** | センサ | 角速度・角度の測定 |
| **超音波センサ** | センサ | 距離の測定 |
| **タッチセンサ** | センサ | 接触・押下の検出 |
| **SharedMemory** | メモリ | コンポーネント間のデータ共有 |
| **バランサ** | アルゴリズム | 倒立振子バランス制御 |

## mruby on GR-PEACH + TECS

**対象**: TOPPERS/GR-PEACH（Renesas GR-PEACH マイコンボード）  
**特徴**: マルチ VM 対応（各 mruby VM が独立した ASP3 タスクとして動作）

### ドキュメント構成

| セクション | 内容 |
|---------|------|
| ビルド方法 | ツールチェーン・ビルドシステムの設定 |
| アプリ開発 | mruby スクリプトからのコンポーネント利用 |
| RTOS 機能 | ASP3 サービスコールの Ruby ラッパー |
| LED 制御 | GR-PEACH ボード上の LED 操作 |

### マルチ VM アーキテクチャ

- 各 mruby VM が独立した ASP3 タスクとして起動
- VM 間の分離は TECS コンポーネントの境界で保証
- 各 VM のヒープ領域を TLSF コンポーネントで独立管理（TECS V1.5.0 以降）

## mruby マルチ VM と TLSF

TECS V1.5.0 で導入された `TLSF アロケータと mruby のマルチ VM 対応` により:

1. 各 mruby VM インスタンスに TLSF コンポーネントを割り当て
2. VM ごとに独立したヒープ領域を確保（TLSF コンポーネントの内部変数として保持）
3. VM 間のヒープ干渉を排除

mruby-on-ev3rt+tecs-package-beta2.0.1 以降で実装済み。

## プラットフォーム比較

| 項目 | ev3rt | GR-PEACH |
|------|-------|---------|
| **ターゲットHW** | LEGO Mindstorms EV3 | Renesas GR-PEACH |
| **コンポーネント数** | 13 | 4（主要機能） |
| **特徴** | 豊富なセンサ/アクチュエータ対応 | マルチVM・マイコンボード向け |
| **マルチVM** | ○（TLSF との組み合わせ） | ○ |

## See Also

- [[tecs-overview]] — TECS の全体概要
- [[rtos-integration]] — RTOS（ASP3 / ATK2）との連携
- [[extended-components]] — TLSF（マルチVM用メモリ管理）
- [[plugins]] ([プラグインリファレンス](references/plugins.md)) — MrubyBridgePlugin・MrubyInfoBridgePlugin の CDL 記述・オプション
- [[mruby-api]] ([mruby API](references/mruby-api.md)) — TECS::*Pointer / TECS::StructTAG クラスの API リファレンス
