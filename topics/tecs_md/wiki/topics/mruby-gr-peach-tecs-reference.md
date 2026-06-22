---
title: "mruby on GR-PEACH+TECS Ruby APIリファレンス"
summary: "ルネサス社製GR-PEACHマイコンボード上でmrubyをTECS環境で動かすための開発プラットフォームリファレンス。ビルド方法・RTOS機能・LED・Motor・Sensor各クラス。"
tags: [tecs, mruby, gr-peach, ruby-api, asp3, motor, sensor]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: moderate
---

# mruby on GR-PEACH+TECS Ruby APIリファレンス

mruby on GR-PEACH+TECS は、組込み向けスクリプト言語 mruby をルネサス社製マイコンボード GR-PEACH 上で動作させる開発プラットフォームです。TECS を使用したコンポーネントベース開発が可能。ソース: TECS Documentation Chapter 10。

## 特徴

- TOPPERS/ASP3 カーネルのタスクを各 mruby VM に割り当て
- マルチ VM 機能をサポート
- `p`, `puts`, `print` メソッドはシリアル出力

## ビルド方法 (10.1)

### 前提環境

- **Cygwin** (Ruby / GNU Make / bison)
- **GNUARM-NONE v16.01** Windows Toolchain (ELF) — `arm-none-eabi-gcc` など

### 手順

```bash
# 1. パッケージのダウンロード
git clone https://github.com/robotan0921/mruby_on_GR-PEACH-TECS.git

# 2. mrubyのビルド
cd mruby-1.3.0
make

# 3. アプリ・プラットフォームのビルド
cd ../asp3/workspace/build
make
```

デフォルトアプリ: `led_sample.rb`

---

## アプリケーション開発方法 (10.2)

Ruby スクリプト（`.rb`）を記述してビルドディレクトリに配置。

---

## RTOS機能 (10.3)

| クラス/メソッド | 説明 |
|--------------|------|
| `Task.delay(ms)` | 指定ミリ秒タスクを遅延 |

---

## LED (10.4)

| メソッド | 説明 |
|---------|------|
| `LED.set(color)` | LEDの色を設定（`:green`, `:red`, `:orange`, `:off`） |

---

## Motor (10.5)

ルネサス製マイコンボード GR-PEACH 用のモータ制御 API。

| クラス | 説明 |
|--------|------|
| `Motor` | DC モータ制御クラス |

### 主要メソッド

| メソッド | 説明 |
|---------|------|
| `Motor.new(port)` | モータオブジェクト生成 |
| `power=(val)` | パワー設定 |
| `stop` | 停止 |

---

## Sensor (10.6〜)

EV3RT版と類似の API。各センサタイプに対してクラスが提供される。

---

## See Also

- [[mruby-ev3rt-tecs-reference|mruby on EV3RT+TECSリファレンス]] ([mruby on EV3RT+TECSリファレンス](mruby-ev3rt-tecs-reference.md)) — EV3版
- [[mruby-bridge-reference|mrubyブリッジリファレンス]] ([mrubyブリッジリファレンス](../references/mruby-bridge-reference.md)) — MrubyBridgePlugin
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
