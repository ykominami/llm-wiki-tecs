---
title: "MrubyBridgePlugin リファレンス"
summary: "TECS CDLのsignature記述に基づいてmrubyとTECSコンポーネントをブリッジするMrubyBridgePluginの仕様。データ型マッピング、CDL記述方法、mrubyコード、TECS::Pointer/Structクラスの使い方。"
tags: [tecs, mruby, bridge, plugin, cdl, data-types, pointer, struct]
category: reference
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-mruby-bridge.md
  - raw/articles/2026-06-12-mruby-info-bridge-plugin.md
  - raw/articles/2026-06-12-mruby-tecs-pointer.md
  - raw/articles/2026-06-12-mruby-tecs-struct.md
volatility: stable
---

# MrubyBridgePlugin リファレンス

## 概要

`MrubyBridgePlugin` は、TECS CDL の signature 記述に基づき、mruby から TECS コンポーネントを呼び出すためのブリッジセルタイプを自動生成するシグニチャプラグインです。

### アーキテクチャ

```
mruby → [ブリッジセル nMruby::tsSignature] → [目的セル tTargetCelltype]
         mrubyクラス: TECS::TsSignature          (sSignature受け口)
```

---

## CDL記述

### プラグインの呼び出し

```cdl
generate(MrubyBridgePlugin, sSignature, "options...");
```

`sSignature` は事前に定義済みであること。

### プラグインオプション

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `ignoreUnsigned=true` | false | 無符号ポインタ型→有符号ポインタクラスにマップ（メモリ節約） |
| `include='f1,f2'` | — | ブリッジに含める関数を限定 |
| `exclude='f99'` | — | ブリッジから除外する関数（`include`と排他） |

複数の `include`/`exclude` はカンマ区切り文字列を複数行で指定可能:

```cdl
generate(MrubyBridgePlugin, sSignature,
    ignoreUnsigned=true,
    include='func1,func2',
    include='func3,func4',
);
```

### ブリッジセルタイプの自動生成

プラグイン適用により、以下のセルタイプが自動生成されます:

```cdl
// 自動生成コード（内部）
namespace nMruby {
    celltype tsSignature {
        call sSignature cTECS;
    };
};
```

### ブリッジセルの設置

```cdl
// ブリッジセルを設置（CDL記述者が行う）
cell nMruby::tsSignature BridgeCell {
    cTECS   = TargetCell.eEntry;
    VMname  = VM2;   // VM名（省略時は VM）
};
```

`VMname` は mruby VMのセル名。テキスト: `MrubyBridgePlugin: join your VMs cInitialize to VM_TECSInitializer.eInitialize`

---

## mrubyコード

### ブリッジクラスの使用

```ruby
# ブリッジクラス名: TECS::TsSignature（シグニチャ名にTプレフィックス）
bridge = TECS::TsSignature.new("BridgeCell")   # セル名を引数にnew
bridge.funcName(arg1, arg2)                    # シグニチャ関数を呼び出す
```

### 関数名の制限

- `initialize` は Rubyの既定メソッドと重複するため `initialize_cell` に置換
- `initialize` と `initialize_cell` の両方が signature 内に存在する場合はエラー

---

## データ型マッピング

### スカラー型

| TECS型 | mruby型 |
|--------|---------|
| `bool_t` | `true`/`false`（nil も false 扱い、整数0はtrue） |
| `char_t`, `uchar_t`, `schar_t` | `Fixnum`（0〜255 / -128〜127） |
| `int8_t`〜`int64_t` | `Fixnum` |
| `uint8_t`〜`uint64_t` | `Fixnum` |
| `float32_t` | `Float` |
| `double64_t` | `Float` |
| `int`, `short`, `long`, `char` | `Fixnum` |

### ポインタ型（`TECS::*Pointer`クラス）

| TECS型 | mruby型 |
|--------|---------|
| `int8_t*`〜`int64_t*` | `TECS::Int8Pointer`〜`TECS::Int64Pointer` |
| `uint8_t*`〜`uint64_t*` | `TECS::UInt8Pointer`〜`TECS::UInt64Pointer` |
| `bool_t*` | `TECS::BoolPointer` |
| `char_t*`, `char*` | `TECS::CharPointer` |
| `float32_t*` | `TECS::Float32Pointer` |
| `double64_t*` | `TECS::Double64Pointer` |
| `intptr_t` | 元の型として扱う（通常 `int32_t` or `int64_t`） |

`void*` は扱えない。ポインタ値（アドレス）渡しには `intptr_t`/`uintptr_t` を使用。

### 構造体型（`TECS::StructTAG`クラス）

```ruby
# 構造体 struct TAG に対応: TECS::StructTAG
# タグなし構造体、typedefした名前での使用は不可
```

### 制限事項

- 戻り値: `void`, スカラー型（`bool_t`, `intN_t`, `float32_t`, `double64_t`等）のみ
- 引数指定子: `[in]`, `[inout]`, `[out]` のみ（`[send]`/`[receive]` は不可）
- 構造体メンバー: スカラー型のみ
- `string`指定でサイズなし→`[in]`引数のみ使用可
- 構造体ポインタへの `[size_is]` は不可

---

## ビルド設定

```makefile
# tSysLog 使用時: リロケータブルオブジェクト追加
OTHER_OBJS = $(_TECS_OBJ_DIR)vasyslog.o
```

範囲チェック無効化（Cマクロ定義）:
```c
#define TECS_NO_VAL_CHECK
```

---

## See Also

- [[plugin-reference|tecsgenプラグインリファレンス]] ([プラグインリファレンス](plugin-reference.md)) — プラグイン一覧
- [[mruby-ev3rt-tecs-reference|mruby on EV3RT+TECSリファレンス]] ([EV3RTリファレンス](../topics/mruby-ev3rt-tecs-reference.md)) — ブリッジの使用例
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](../topics/cdl-reference.md)) — `generate()`文法とネームスペース
