---
title: "MrubyBridgePlugin 詳細仕様"
summary: "tecsgenプラグイン MrubyBridgePlugin の詳細仕様。mrubyからTECSセルタイプの受け口関数を呼び出すためのブリッジコードを自動生成するプラグイン。"
tags: [tecs, mruby, bridge-plugin, tecsgen, ruby-api, celltype]
category: reference
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# MrubyBridgePlugin 詳細仕様

`MrubyBridgePlugin` は mruby から TECS セルタイプの受け口関数を呼び出すためのブリッジコードを tecsgen が自動生成するプラグインです。ソース: TECS Documentation Chapter 13 (13.2)。

## 概要

- mruby スクリプトから TECS コンポーネントの受け口関数を Ruby メソッドとして呼び出せる
- tecsgen が CDL を解析して mruby クラス定義とブリッジコードを自動生成
- EV3RT+TECS や GR-PEACH+TECS での mruby API 実装に使用

## 使用方法

CDL でプラグインを指定して使用します：

```cdl
[generate(MrubyBridgePlugin, output_file="mruby_tecs_bridge")]
celltype tMyCell {
    entry sMySignature eMyEntry;
};
```

## 生成されるコード

プラグインは以下を生成します：

- **mruby クラス定義** — Ruby スクリプトから呼び出すクラスとメソッド
- **Cブリッジコード** — mruby の C 拡張として TECS 受け口関数を呼び出すグルーコード

## シグニチャとメソッドの対応

| CDL シグニチャ関数 | mruby メソッド |
|-----------------|--------------|
| `ER func([in] int32_t val)` | `obj.func(val)` |
| `ER func([out] int32_t *p_val)` | `val = obj.func` |
| `ER func([in,out] int32_t *p_val)` | `val = obj.func(val)` |

## 適用例

EV3RT+TECS での Battery クラス（Chapter 9）:

```ruby
# mruby スクリプト
mV = Battery.mV    # Battery セルタイプの受け口関数を呼び出す
mA = Battery.mA
```

これは `MrubyBridgePlugin` によって生成されたブリッジコードを通じて TECS コンポーネントの受け口関数を呼び出しています。

## 注意事項

- `Mruby2CBridgePlugin`（mruby→C関数ブリッジ）と `MrubyInfoBridgePlugin`（V1.7.0）は別プラグイン
- 詳細仕様は TOPPERS プロジェクトのドキュメントを参照

## See Also

- [[plugin-reference|プラグインリファレンス]] ([プラグインリファレンス](plugin-reference.md)) — プラグイン一覧
- [[mruby-ev3rt-tecs-reference|mruby on EV3RT+TECSリファレンス]] ([mruby on EV3RT+TECSリファレンス](../topics/mruby-ev3rt-tecs-reference.md)) — EV3RT APIリファレンス
- [[tecsgen-reference|tecsgenリファレンス]] ([tecsgenリファレンス](tecsgen-reference.md)) — tecsgenコマンドラインオプション
