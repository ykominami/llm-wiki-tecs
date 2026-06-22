---
title: "MrubyBridgePlugin 詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\mrubyBridge.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, tecsgen, plugin, mruby, bridge, reference]
summary: "MrubyBridgePlugin の詳細解説。mruby から TECS コンポーネントをブリッジするシグニチャプラグイン。対応するデータ型（スカラー・ポインタ・構造体・typedef）、対応 mruby クラス（FIXNUM/FLOAT/TECS::*Pointer/TECS::StructTAG）、CDL 記述方法、ブリッジセルタイプの自動生成、mruby コード例、プラグイン引数（ignoreUnsigned・include・exclude）を網羅。"
---

# MrubyBridgePlugin 詳細リファレンス

## 概要

TECS CDL の signature 記述に基づき、mruby と TECS コンポーネントをブリッジする mruby の C 言語実装クラス（TECS セルタイプ）を生成するシグニチャプラグイン。

## 構造

```
mruby  →  [nMruby::tsSignatureBridge BridgeCell] → sSignature → [tTargetCelltype TargetCell]
              ↳ mruby クラス: TECS::TSignatureBridge
```

## 対応データ型

### スカラー型

`bool_t`, `char_t`, `intN_t`, `double64_t`, `float32_t`（N=8,16,32,64）  
`int`, `short`, `long`, `char`（TECS 非推奨）

### ポインタ型

上記スカラー型へのポインタ、構造体型へのポインタ（構造体型と同じ制限）。  
`size_is`・`string` 指定子あり/なしの両方対応。ただし構造体型ポインタへの `size_is` は不可。  
`string` 長さ指定なしの場合、`in` 引数のみ使用可。

### 構造体型

メンバはスカラー型でなければならない。

### typedef 型

元の型（スカラー・構造体・ポインタ）の typedef を扱える。元の型名で処理される。

### 扱えない型

`void *` は扱えない。`intptr_t` は通常 typedef されるが元の型として扱われる。

## mruby クラス対応

| TECS 型 | mruby クラス |
|---|---|
| `bool_t` | `true` または `false` |
| `char_t`, `schar_t`, `uchar_t` | `FIXNUM`（値範囲制約あり）|
| `intN_t`, `uintN_t` | `FIXNUM` |
| `double64_t`, `float32_t` | `FLOAT` |
| `bool_t*` | `TECS::BoolPointer` |
| `char_t*` | `TECS::CharPointer` |
| `intN_t*` | `TECS::IntNPointer` |
| `struct TAG` / `struct TAG*` | `TECS::TECSStructTAG`（TAG はタグ名）|

## CDL 記述方法

### プラグイン呼出し

```cdl
generate( MrubyBridgePlugin, sSignature, "" );
```

### プラグイン引数

| 引数 | 説明 |
|---|---|
| `ignoreUnsigned=true` | 無符号整数へのポインタ型に有符号ポインタクラスを使用（メモリ節約）。デフォルト false。 |
| `include=func1,func2` | ブリッジに含める関数を指定（exclude と同時指定不可）|
| `exclude=func99` | ブリッジから除く関数を指定（include と同時指定不可）|

```cdl
generate( MrubyBridgePlugin, sSignature,
    "ignoreUnsigned=true, "
    "include='func1,func2', "
);
```

### ブリッジセルタイプ（自動生成）

```cdl
namespace nMruby {
  celltype SSignature{
    call sSignature cTECS;
  };
};
```

### ブリッジセルの設置

```cdl
cell nMruby::tsSignature BridgeCell {
  cTECS = Cell.eEnt;
};

# VM 名指定あり
cell nMruby::tsSignature BridgeCell {
  cTECS = Cell.eEnt;
  VMname = "VM2";
};
```

VMname を指定しない場合 "VM" が仮定される。

## mruby コード

ブリッジクラスは `TECS` モジュールの下に作成される。名前はシグニチャ名に `T` を前置。

```ruby
bridge = TECS::TsSignature.new( "CellName" )
```

## ビルドオプション

- `TECS_NO_VAL_CHECK`: 値範囲チェックを無効化

## 関数名制限

`initialize` は ruby 既定メソッドと重複するため `initialize_cell` に置換。  
両方が存在する場合エラー。
