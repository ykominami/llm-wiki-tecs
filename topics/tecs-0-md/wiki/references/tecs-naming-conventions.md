---
title: "TECS 名前付け規則"
category: reference
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, naming-convention, prefix, coding-style, reference]
aliases: [TECS naming conventions, 名前付け規則, 接頭文字規則]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSの名前付け規則リファレンス。接頭文字（型情報・スコープ情報のエンコード）、単語区切り、型情報の規則を定める。CDL記述と実装コードの両方に適用される。"
---

# TECS 名前付け規則（付録A）

> TECSでは名前付け規則（Naming Convention）を付録Aで規定する。接頭文字（プレフィックス）により型情報・スコープ情報をエンコードし、識別子の意味を一目で理解できるようにする。

## 接頭文字の規則

| 接頭文字 | 意味 | 例 |
|----------|------|-----|
| `t` | 型名（Type） | `tMyCell`, `tSig` |
| `e` | 受け口（Entry port） | `eMyEntry` |
| `c` | 呼び口（Call port） | `cMyCall` |
| `p_` | ポインタ（Pointer） | `p_cellcb` |
| `pp_` | ポインタのポインタ | `pp_buf` |
| `ATTR_` | 属性アクセスマクロ | `ATTR_limit` |
| `VAR_` | 内部変数アクセスマクロ | `VAR_count` |
| `CELLIDX` | セルインデックス型 | `CELLIDX idx` |
| `CELLCB` | セル管理ブロック型 | `CELLCB *p_cellcb` |

## 単語区切り

- **型名・シグニチャ名・セルタイプ名**: UpperCamelCase（先頭大文字、単語の先頭を大文字）に接頭文字を付与
  - 例：`tMySignature`, `tMyCellType`
- **変数名・関数名**: lowerCamelCase または `_` 区切り
  - 例：`p_cellcb`, `get_count`

## 型情報エンコード

変数名に型情報をエンコードすることで、宣言なしに型が分かるようにする：
- ポインタ: `p_` / `pp_`
- 配列: 末尾に `s` または `_array`

## グローバル名の規則

tecsgenが生成するグローバルシンボルは衝突を避けるため、セルタイプ名・口名・セル名を組み合わせた長い名前になる：
```
<CellTypeName>_<EntryName>_<FuncName>
```
例：`tMyCell_eEntry_func`

## CDL識別子

CDLでのシグニチャ・セルタイプ・セル名は慣例として：
- **シグニチャ**: `t` 接頭辞（型）
- **セルタイプ**: `t` 接頭辞（型）
- **セル名**: 小文字始まりのCamelCase（インスタンスを表す）
- **受け口名**: `e` 接頭辞
- **呼び口名**: `c` 接頭辞
- **属性名・変数名**: 小文字CamelCase

## See Also

- [[tecs-component-implementation|TECSコンポーネント実装]] ([TECSコンポーネント実装](../topics/tecs-component-implementation.md)) — 実装コードでの名前使用
- [[tecs-cdl|TECS CDL]] ([TECS CDL](../topics/tecs-cdl.md)) — CDLでの識別子命名
- [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) — セルタイプ名の規則

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — 付録A「名前付け規則」（pp.143–144）
