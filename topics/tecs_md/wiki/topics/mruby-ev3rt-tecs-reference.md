---
title: "mruby on EV3RT+TECS Ruby APIリファレンス"
summary: "LEGO Mindstorms EV3上でmrubyをTECS環境で動かすための Ruby APIリファレンス。Battery・Button・LED・Motor・Sensor各クラスのメソッド一覧。"
tags: [tecs, mruby, ev3rt, ruby-api, battery, motor, sensor]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: moderate
---

# mruby on EV3RT+TECS Ruby APIリファレンス

LEGO Mindstorms EV3 上で mruby を TECS 環境で動かすための Ruby API リファレンス。ソース: TECS Documentation Chapter 9。

## Battery クラス (9.2)

バッテリ情報を取得する特異メソッドを提供するクラス。

### 特異メソッド

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `Battery.mA` | `Fixnum` | バッテリの電流（mA） |
| `Battery.mV` | `Fixnum` | バッテリの電圧（mV） |

---

## Button クラス (9.3)

ボタンの押下状態を取得するクラス。

### 特異メソッド

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `Button[button].pressed?` | `bool` | ボタンの押下状態 |

### シンボル（button）

| シンボル | ボタン |
|---------|--------|
| `:left` | 左ボタン |
| `:right` | 右ボタン |
| `:up` | 上ボタン |
| `:down` | 下ボタン |
| `:enter` | 中央ボタン |
| `:back` | 戻るボタン |

---

## LED クラス (9.4)

LED ライトを制御するクラス。

### 特異メソッド

| メソッド | 説明 |
|---------|------|
| `LED.set(color)` | LEDの色を設定 |

---

## Motor クラス (9.5)

モータを制御するクラス。

### インスタンス生成

```ruby
motor = Motor.new(:a)   # ポート指定 :a, :b, :c, :d
```

### インスタンスメソッド（主要）

| メソッド | 説明 |
|---------|------|
| `power=(val)` | モータのパワーを設定（-100〜100） |
| `power` | 現在のパワーを取得 |
| `rotate(degree, speed, blocking)` | 指定角度回転 |
| `stop(brake)` | モータ停止 |
| `reset_count` | エンコーダカウントリセット |
| `count` | エンコーダカウント取得 |

---

## Sensor クラス (9.6〜9.14)

### ColorSensor (9.6)

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `reflected_light_intensity` | `Fixnum` | 反射光強度（0〜100） |
| `ambient_light_intensity` | `Fixnum` | 環境光強度 |
| `color` | シンボル | 色検出 |
| `rgb` | `Array[r,g,b]` | RGB値 |

### GyroSensor (9.10)

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `angle` | `Fixnum` | 角度（度） |
| `rate` | `Fixnum` | 角速度（度/秒） |
| `reset` | — | リセット |

### UltrasonicSensor (9.11)

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `distance` | `Fixnum` | 距離（mm） |
| `listen` | `bool` | 超音波検出 |

### TouchSensor (9.12)

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `pressed?` | `bool` | 押下状態 |

### SharedMemory — 共有変数 (9.13)

mruby VM間でデータを共有するクラス。

---

## See Also

- [[mruby-gr-peach-tecs-reference|mruby on GR-PEACH+TECSリファレンス]] ([mruby on GR-PEACH+TECSリファレンス](mruby-gr-peach-tecs-reference.md)) — GR-PEACH版
- [[mruby-bridge-reference|mrubyブリッジリファレンス]] ([mrubyブリッジリファレンス](../references/mruby-bridge-reference.md)) — MrubyBridgePlugin
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — コンポーネントモデル
