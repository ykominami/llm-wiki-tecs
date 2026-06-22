---
title: "mruby on EV3RT+TECS リファレンス"
summary: "LEGO Mindstorms EV3上でmrubyを動かすEV3RT+TECSフレームワークのRuby APIリファレンス。Battery/Button/LED/Speaker/LCD/Motor/RTOS/センサ（カラー・ジャイロ・超音波・タッチ）・SharedMemory・Balancerの各クラス。"
tags: [tecs, mruby, ev3rt, lego, ruby, motor, sensor, rtos, ev3]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-mruby-ev3rt-index.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-basic.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-battery.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-led.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-motor.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-rtos.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-color.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-ultrasonic.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-balancer.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-button.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-gyro.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-lcd.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-sharedmemory.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-speaker.md
  - raw/articles/2026-06-12-mruby-on-ev3rt-tecs-touch.md
volatility: moderate
---

# mruby on EV3RT+TECS リファレンス

LEGO Mindstorms EV3 + TOPPERS/EV3RT 上で組込みスクリプト言語 mruby を動作させるフレームワーク。TECSコンポーネントとしてセンサ・アクチュエータ・RTOSを制御します。

すべてのクラスはモジュール `EV3RT_TECS` に属します。

```ruby
include EV3RT_TECS
```

---

## RTOS — RTOSタイム機能

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `RTOS.delay(msec)` | nil | 指定ミリ秒間スリープ |
| `RTOS.usec` | Fixnum | システム時刻（マイクロ秒） |
| `RTOS.msec` | Fixnum | システム時刻（ミリ秒） |

---

## Battery — バッテリ

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `Battery.mA` | Fixnum | バッテリ電流（mA） |
| `Battery.mV` | Fixnum | バッテリ電圧（mV） |

---

## LED — LEDライト

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `LED.color = (clr)` | nil | LED色設定（`:off` / `:red` / `:green` / `:orange`） |
| `LED.off` | nil | LED消灯 |

---

## Motor — モータ制御

インスタンスクラス。`port`は `:port_a`〜`:port_d` のいずれか。

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `Motor.new(port, type=:large)` | Motor | モータインスタンス生成（`:large`=サーボL, `:medium`=サーボM） |
| `m.power = (pwm)` | nil | パワー設定（-100〜+100%）。マイナス値で逆転 |
| `m.power` | Fixnum | 現在のパワー取得 |
| `m.stop(brake=true)` | nil | モータ停止（`true`=ブレーキ, `false`=フロート） |
| `m.rotate(deg, spd, blk=false)` | nil | 指定角度回転（`blk=true`で同期完了待ち） |
| `m.count` | Fixnum | 角位置（度、マイナス値は逆方向） |
| `m.reset_count` | nil | 角位置をゼロにリセット |

---

## Color — カラーセンサ

センサポート `:port_1`〜`:port_4` を使用。

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `Color.new(port)` | Color | カラーセンサインスタンス生成 |
| `c.color` | Symbol | 識別カラー（`:black`/`:blue`/`:green`/`:yellow`/`:red`/`:white`/`:brown`/`:none`） |
| `c.reflect` | Fixnum | 反射光強度（0〜100） |
| `c.ambient` | Fixnum | 環境光強度（0〜100） |
| `c.rgb` | Array | [R, G, B] 値 |

---

## センサ（概要）

他のセンサクラスも同様の構成（`new(port)` でインスタンス生成）:

| クラス | 主なメソッド | 説明 |
|-------|------------|------|
| `UltrasonicSensor` | `distance` | 超音波距離センサ（cm） |
| `GyroSensor` | `angle`, `rate` | ジャイロセンサ（角度・角速度） |
| `TouchSensor` | `pressed?` | タッチセンサ（on/off） |
| `Button` | クラスメソッド | EV3本体ボタン状態 |

---

## 使用例

```ruby
include EV3RT_TECS

left_motor  = Motor.new(:port_a)
right_motor = Motor.new(:port_b)
us_sensor   = UltrasonicSensor.new(:port_3)

loop {
  distance = us_sensor.distance
  LCD.draw("distance = #{distance}", 0, 6)
  if distance < 15
    left_motor.stop
    right_motor.stop
  else
    left_motor.power  = 30
    right_motor.power = 30
  end
}
```

---

## See Also

- [[mruby-gr-peach-tecs-reference|mruby on GR-PEACH+TECSリファレンス]] ([GR-PEACHリファレンス](mruby-gr-peach-tecs-reference.md)) — Renesas GR-PEACHプラットフォーム
- [[mruby-bridge-reference|mrubyブリッジリファレンス]] ([mrubyブリッジリファレンス](../references/mruby-bridge-reference.md)) — TECS⇔mrubyブリッジプラグイン
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECSコンポーネントモデル
