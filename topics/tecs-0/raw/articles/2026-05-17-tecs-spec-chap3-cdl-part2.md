---
title: "TECS仕様書 第3章：CDL仕様 後半（セル〜式・付録）"
source: "C:/Users/ykomi/Downloads/DL_/_/Chap3/ (16-cell〜31-name-conv)"
type: articles
ingested: 2026-05-17
tags: [tecs, cdl, cell, join, composite, region, type, parameter, in, out, send, receive, size_is, allocator, expression, naming-convention, bnf]
summary: "TECS CDL仕様の後半。セル生成文・結合文（呼び口結合・属性初期値・through指定子）、複合セルタイプ（内部セル・外部結合・プロトタイプ宣言）、リージョン（in_through/out_through/to_through指定子による結合制限・スルーセル挿入）、C言語要素（宣言・初期化子C_EXP・型指定子・構造体・ポインタstring/size_is/count_is・列挙enum8〜64・宣言子・パラメータin/out/inout/send/receive指定子の詳細）、式のBNF文法、名前付け規則（s/t/c/e接頭文字）。"
---

# 第3章：CDL仕様 後半

## 16-cell.txt — セル生成

```
cell namespace_celltype_name cell_name '{' join_list '}' ';'
cell namespace_celltype_name cell_name ';'
```

## 16.1-join.txt — 結合

```
join: ca_name '=' expression ';'
    | ca_name '[' ']' '=' expression ';'
    | ca_name '[' array_index ']' '=' expression ';'
    | ca_name '=' initializer ';'
```

指定子付き結合: `'[' 'through' '(' plugin_name ',' plugin_arg ')' ']' join`

- **呼び口の結合**: 右辺は `セル名.受け口名` 形式。シグニチャが一致する必要あり。呼び口配列は全添数を記述。
- **属性の初期値**: 左辺は属性名。整数/ポインタ/構造体型に応じた初期化子を置く。

## 17-composite.txt — 複合セルタイプ

```
composite composite_celltype_name '{' composite_celltype_statement_list '}' ';'
```

複合セルタイプ文: port | composite_attribute | internal_cell | export_join

セルタイプ指定子（active/singleton）は、内部セルで指定されていれば複合セルタイプでも指定必要。

## 17.1 — 複合セルタイプ属性

`attribute '{' composite_attribute_declaration_list '}' ';'`

## 17.2 — 内部セル

```
cell internal_namespace_celltype_name internal_cell_name '{' internal_join_list '}' ';'
cell internal_namespace_celltype_name internal_cell_name ';'  # プロトタイプ宣言
```

プロトタイプ宣言は、受け口を相互参照し合うセルの前方参照を可能にする。

## 17.3 — 外部結合

```
export_name '=' internal_ref_cell_name '.' internal_cell_elem_name ';'
```

外部名 = 内部セル名.受け口名または属性名。

## 18-region.txt — リージョン

```
region region_name '{' region_statement '}' ';'
'[' region_specifier_list ']' region region_name '{' region_statement '}' ';'
```

リージョン指定子:

| 指定子 | 意味 |
|--------|------|
| `in_through(plugin, arg)` | 外部→内部への結合を許可（スルーセル生成） |
| `out_through(plugin, arg)` | 内部→外部への結合を許可 |
| `to_through(region_name, plugin, arg)` | 兄弟リージョンへの結合を許可 |

デフォルトでリージョン間結合は禁止。引数省略で単純許可。

## 21-declaration.txt — 宣言

`type_specifier_qualifier_list init_declarator_list ';'`

## 21.1-initializer.txt — 初期化子

```
initializer: constant_expression
           | '{' initializer_list '}'
           | 'C_EXP' '(' STRING_LITERAL ')'
```

`C_EXP` はCのマクロ定数を参照するための手段。

## 22-type.txt — 型

```
type_specifier: void | float32_t | double64_t | struct_specifier | enum_specifier
              | TYPE_NAME | sign_int_type | char_t | bool_t
```

整数型: `int8_t`, `int16_t`, `int32_t`, `int64_t`, `int128_t` およびuint系。
型修飾子: `const` | `volatile`

## 22.1-struct.txt — 構造体

`struct struct_tag '{' struct_declaration_list '}' `（union不可、ビットフィールド不可）

## 22.2-pointer.txt — ポインタ指定子

| 指定子 | 意味 |
|--------|------|
| `string` | NULL終端または最大長さ指定の可変長配列 |
| `string(expr)` | 最大長さ expr の配列 |
| `size_is(expr)` | 配列サイズ指定 |
| `count_is(expr)` | 有効要素数指定 |

## 22.3-enum.txt — 列挙

`enum_type: enum | enum8 | enum16 | enum32 | enum64 | enum128`

## 22.4-declarator.txt / 22.5-parameter.txt — パラメータ

パラメータ基本指定子（いずれか一つ必須）:

| 指定子 | 方向 | パラメータ型 |
|--------|------|------------|
| `in` | 入力 | 非ポインタ or 単一ポインタ(const)。ポインタの場合 const 必須 |
| `out` | 出力 | 単一ポインタ（呼び元がメモリ準備） |
| `inout` | 双方向 | out と同様 |
| `send(allocator)` | 入力（アロケータ渡し） | 単一ポインタ。呼出し先がdealloc責任 |
| `receive(allocator)` | 出力（アロケータ渡し） | 二重ポインタ。呼出し先がalloc責任 |

`size_is`, `count_is`, `string` でポインタ型を修飾する。アロケータのシグニチャは alloc/dealloc 関数を持つ必要あり。

## 23-expression.txt — 式

BNF文法: primary_expression → postfix → unary → cast → multiplicative → additive → shift
→ relational → equality → and/xor/or → logical_and → logical_or → conditional → expression

コンマ演算子・代入演算子・関数呼び出しは使えない。

## 30-append.txt / 31-name-conv.txt — 名前付け規則

| 要素 | 接頭文字 |
|------|----------|
| シグニチャ | `s` (2文字目大文字) |
| シグニチャ（非タスクコンテキスト） | `si` |
| セルタイプ | `t` (2文字目大文字) |
| 呼び口 | `c` (2文字目大文字) |
| 受け口 | `e` (2文字目大文字) |
| セル | なし（先頭大文字） |
| 関数 | なし（先頭小文字） |

単語区切り: 1文字目は大文字、単語を直接連結（`_` なし）。

## writeme.txt — 未記述課題

- cell の allocator 指定
- through
- 動的結合
- require
- region 詳細
- signature 継承
- ライセンス
- コンフォーマンステスト
