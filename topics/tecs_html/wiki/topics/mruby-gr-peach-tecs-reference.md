---
title: "mruby on GR-PEACH+TECS リファレンス"
summary: "ルネサス社製マイコンボードGR-PEACH上でmrubyを動かすTECSフレームワークのRuby APIリファレンス。RTOSタイム機能・LED制御と、マルチVM機能の概要。"
tags: [tecs, mruby, gr-peach, renesas, ruby, rtos, led]
category: topic
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-mruby-on-gr-peach-tecs-index.md
  - raw/articles/2026-06-12-mruby-on-gr-peach-tecs-rtos.md
  - raw/articles/2026-06-12-mruby-on-gr-peach-tecs-led.md
  - raw/articles/2026-06-12-mruby-on-gr-peach-tecs-guide.md
  - raw/articles/2026-06-12-mruby-on-gr-peach-tecs-howtobuild.md
volatility: moderate
---

# mruby on GR-PEACH+TECS リファレンス

ルネサス社製マイコンボード **GR-PEACH** 上で組込みスクリプト言語 mruby を動作させる開発プラットフォーム。TECSを使用したコンポーネントベース開発が可能です。

## 特徴

- TOPPERS/ASP3カーネルのタスクを各mruby VMに割り当て
- **マルチVM機能**対応（複数の mruby VM を並行実行）
- `p`, `puts`, `print` はシリアル出力

---

## RTOS — RTOSタイム機能

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `RTOS.delay(msec)` | nil | 指定ミリ秒間スリープ |
| `RTOS.usec` | Fixnum | システム時刻（マイクロ秒、性能評価用） |
| `RTOS.msec` | Fixnum | システム時刻（ミリ秒） |

---

## LED — LED制御

GR-PEACHボード上のLEDを操作します。

| メソッド | 戻り値 | 説明 |
|---------|--------|------|
| `LED.on(no)` | nil | 指定番号のLEDを点灯 |
| `LED.off(no)` | nil | 指定番号のLEDを消灯 |

---

## EV3RTとの比較

| 機能 | EV3RT+TECS | GR-PEACH+TECS |
|------|-----------|--------------|
| RTOS API (`RTOS.delay` 等) | ✓ | ✓ |
| モータ制御 | ✓ (Motor クラス) | — |
| センサ | ✓ (Color/Gyro 等) | — |
| LED | ✓ (EV3固有) | ✓ (ボード LED) |
| マルチVM | ✓ | ✓ |

GR-PEACH版は EV3RT版と比較してセンサ・モータ API はなく、より汎用的なマイコン向け構成となっています。

---

## See Also

- [[mruby-ev3rt-tecs-reference|mruby on EV3RT+TECSリファレンス]] ([EV3RTリファレンス](mruby-ev3rt-tecs-reference.md)) — LEGO EV3向けAPIの完全版
- [[mruby-bridge-reference|mrubyブリッジリファレンス]] ([mrubyブリッジリファレンス](../references/mruby-bridge-reference.md)) — TECS⇔mrubyブリッジプラグイン
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECSコンポーネントモデル
