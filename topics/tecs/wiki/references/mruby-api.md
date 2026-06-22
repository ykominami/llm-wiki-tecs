---
title: "mruby ↔ TECS API リファレンス（TECS::*Pointer / TECS::StructTAG）"
category: references
tags: [tecs, mruby, pointer, struct, class, api, bridge, mrubybridgeplugin]
summary: "MrubyBridgePlugin が自動生成する mruby クラスのAPIリファレンス。TECS::*Pointer クラス群（IntNPointer, CharPointer, BoolPointer 等）のクラスメソッド/インスタンスメソッド、TECS::StructTAG クラスのメンバアクセサ。"
confidence: high
volatility: cold
verified: 2026-05-28
created: 2026-05-28
updated: 2026-05-28
sources:
  - raw/articles/2026-05-28-mruby-tecs-pointer-class.md
  - raw/articles/2026-05-28-mruby-tecs-struct-class.md
  - raw/articles/2026-05-28-plugin-mruby-bridge-detail.md
---

# mruby ↔ TECS API リファレンス

MrubyBridgePlugin が CDL の signature 定義に基づいて自動生成する mruby クラスのリファレンス。スーパークラスはいずれも `Object`。

---

## TECS::*Pointer クラス群

C 言語ポインタ型に対応するクラス。signature で使用されているポインタ型に合わせて生成される。

### クラス一覧と C 型の対応

| C 型 | mruby クラス |
|---|---|
| `int8_t *` | `TECS::Int8Pointer` |
| `int16_t *` | `TECS::Int16Pointer` |
| `int32_t *` | `TECS::Int32Pointer` |
| `int64_t *` | `TECS::Int64Pointer` |
| `uint8_t *` | `TECS::UInt8Pointer` |
| `uint16_t *` | `TECS::UInt16Pointer` |
| `uint32_t *` | `TECS::UInt32Pointer` |
| `uint64_t *` | `TECS::UInt64Pointer` |
| `char_t *` | `TECS::CharPointer` |
| `schar_t *` | `TECS::SCharPointer` |
| `uchar_t *` | `TECS::UCharPointer` |
| `bool_t *` | `TECS::BoolPointer` |
| `float32_t *` | `TECS::Float32Pointer` |
| `double64_t *` | `TECS::Double64Pointer` |
| `int *`, `short *`, `long *` | `TECS::IntPointer`, `TECS::ShortPointer`, `TECS::LongPointer` |

> ポインタ値そのものを渡すには `intptr_t` 型として渡す。

### クラスメソッド

| メソッド | 説明 |
|---|---|
| `new( size )` | `size` 要素分の記憶域を確保し、そのポインタを返す |

### インスタンスメソッド

| メソッド | 説明 |
|---|---|
| `self[nth]` | nth 番目の要素を返す（0 起点）。非整数・非浮動小数点は例外 |
| `self[nth] = val` | nth 番目に val を設定。整数型は値範囲チェックあり（範囲外で例外） |
| `value` | ポインタの指す先の値（`self[0]` と同等） |
| `value = val` | ポインタの指す先に値を設定（`self[0] = val` と同等） |
| `length` / `size` | 要素数を返す |
| `to_s` | **CharPointer のみ** — mruby の String に変換して返す |
| `from_s` | **CharPointer のみ** — mruby 文字列を記憶域にコピー。短ければ収まるようにコピー（終端 `\0` なし） |

---

## TECS::StructTAG クラス

C 言語の構造体に対応するクラス。signature に現れる構造体型に合わせて MrubyBridgePlugin が生成する。`TAG` は構造体タグ名に置き換える。

**例**: `struct MyData` → `TECS::StructMyData`

### クラスメソッド

| メソッド | 説明 |
|---|---|
| `new()` | 新しい構造体インスタンスを生成して返す |

### インスタンスメソッド

| メソッド | 説明 |
|---|---|
| `MEMBER` | 構造体メンバの値を読み出す（MEMBER はメンバ名） |
| `MEMBER = val` | 構造体メンバの値を書き込む（MEMBER はメンバ名） |

---

## 型変換の全体像

```
CDL signature 型       → mruby クラス
─────────────────────────────────────────
bool_t                 → true / false
char_t, intN_t, etc.   → FIXNUM
float32_t, double64_t  → FLOAT
bool_t*                → TECS::BoolPointer
char_t*                → TECS::CharPointer
intN_t*                → TECS::IntNPointer
struct TAG             → TECS::StructTAG
struct TAG*            → TECS::StructTAG
```

---

## See Also

- [[plugins]] ([プラグインリファレンス](references/plugins.md)) — MrubyBridgePlugin の CDL 記述・オプション
- [[mruby-integration]] ([mruby 連携](topics/mruby-integration.md)) — ev3rt / GR-PEACH での利用文脈
- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — signature の型定義
