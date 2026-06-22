---
title: "TECS::*Pointer クラスリファレンス（mruby）"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\mrubyTECSPointer.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, mruby, pointer, class, reference]
summary: "MrubyBridgePlugin が自動生成する TECS::*Pointer クラス群のリファレンス。C 言語ポインタ型と mruby クラスの対応表、クラスメソッド（new(size)）、インスタンスメソッド（self[nth]・value・length・to_s・from_s）の仕様。"
---

# TECS::*Pointer クラスリファレンス

MrubyBridgePlugin により、シグニチャで使用されているポインタ型に合わせて自動生成される。

## クラス一覧

```
TECS::Int8Pointer    TECS::UInt8Pointer
TECS::Int16Pointer   TECS::UInt16Pointer
TECS::Int32Pointer   TECS::UInt32Pointer
TECS::Int64Pointer   TECS::UInt64Pointer
TECS::CharPointer    TECS::SCharPointer    TECS::UCharPointer
TECS::IntPointer     TECS::UIntPointer
TECS::ShortPointer   TECS::UShortPointer
TECS::LongPointer    TECS::ULongPointer
TECS::BoolPointer
TECS::Float32Pointer
TECS::Double64Pointer
```

## C 型との対応

| C 型 | mruby クラス |
|---|---|
| `int8_t` | `TECS::Int8Pointer` |
| `int16_t` | `TECS::Int16Pointer` |
| `int32_t` | `TECS::Int32Pointer` |
| `int64_t` | `TECS::Int64Pointer` |
| `char_t` | `TECS::CharPointer` |
| `uint8_t`〜`uint64_t` | `TECS::UInt8Pointer`〜`TECS::UInt64Pointer` |
| `bool_t` | `TECS::BoolPointer` |
| `float32_t` | `TECS::Float32Pointer` |
| `double64_t` | `TECS::Double64Pointer` |
| `int`, `short`, `long` | `TECS::IntPointer`, `ShortPointer`, `LongPointer` |

ポインタ値そのものを渡すには `intptr_t` 型として渡す。

## スーパークラス

`Object`

## クラスメソッド

### `new( size )`

`size` の大きさ（要素数）を持つ記憶域を指すポインタを生成して返す。

## インスタンスメソッド

| メソッド | 説明 |
|---|---|
| `self[nth]` | nth 番目の要素を返す。nth は 0..(length-1) の整数。非整数・非浮動小数点は例外。 |
| `self[nth] = val` | nth 番目に val を設定。整数型の場合は値範囲チェックあり（範囲外で例外）。 |
| `value` | ポインタの指す先の値（`self[0]` と同等）。 |
| `value = val` | ポインタの指す先に値を設定（`self[0] = val` と同等）。 |
| `length` / `size` | 要素数を返す。 |
| `to_s` | `CharPointer` のみ。mruby の String に変換して返す。 |
| `from_s` | `CharPointer` のみ。mruby 文字列を記憶域にコピー。記憶域が短い場合は収まるようにコピー（終端 `\0` なし）。 |
