---
title: "TECS仕様書 第3章：CDL仕様 前半（字句〜セルタイプ）"
source: "C:/Users/ykomi/Downloads/DL_/_/Chap3/ (00-readme〜15.5-factory)"
type: articles
ingested: 2026-05-17
tags: [tecs, cdl, lexer, keyword, namespace, signature, celltype, port, attribute, factory, bnf]
summary: "TECS CDL（コンポーネント記述言語）仕様の前半。字句構造（キーワード・指定子キーワード・識別子・リテラル）、名前空間の6種類（一般・シグニチャ関数・仮引数・セル属性・タグ・フィールド）、コンポーネント記述のBNF文法、import/import_C文、型定義(typedef/string)、ネームスペース、シグニチャ（関数頭部/oneway）、セルタイプ（singleton/idx_is_id/active指定子）、口文（呼び口/受け口/配列）、属性（rw/omit/size_is）、内部変数、リクワイア、ファクトリ（write関数・名前置換$id$等）。"
---

# 第3章：コンポーネント記述言語（CDL）前半

## 00-readme.txt — はじめに

本ドキュメントは TECS 仕様書第3章。CDL仕様の定義を目的とする（ジェネレータ仕様ではない）。
現状未検討箇所は【制限】としてコメントを記述。

## 01-total.txt — 定義

CDL は TECS コンポーネントモデルの厳密な定義。
文法は BNF（racc 記法）で定義。前方参照は特別な記述がない限り不可。

## 02-lex.txt — 字句構造

### キーワード

```
C_EXP FACTORY attribute bool_t call cell celltype char_t
composite const double64_t entry enum enum16 enum32 enum64
enum8 factory false float32_t import import_C int128_t int16_t
int32_t int64_t int8_t namespace region require signature
signed struct true typedef unsigned var void volatile
```

### 指定子キーワード（識別子としても使用可）

```
active allocator count_is idx_is_id in in_through inout omit
out out_through receive send singleton size_is string through to_through
```

### 識別子

アルファベットまたは `_` で始まり、アルファベット・数字・`_` の繰返し。最大 255 文字推奨。

### リテラル

16進/8進/整数/浮動小数/文字列/文字定数。
文字列リテラルに `\n`, `\r`, `\f`, `\t` の制御文字置換あり（factory引数のみ）。

### コメント

`/* */` で囲まれた部分。

## 03-name-space.txt — 名前空間

名前空間の6種類：

| 種類 | 境界 |
|------|------|
| 一般名前空間 | ネームスペースにより仕切られる |
| シグニチャ関数名前空間 | 各シグニチャ |
| 仮引数名前空間 | 各関数 |
| セル属性名前空間 | 各セルタイプ（呼び口名・受け口名・属性名） |
| タグ名前空間 | ネームスペース（一般と同様） |
| フィールド名前空間 | 各構造体 |

ネームスペース識別子: 単一識別子・絶対パス(`::IDENTIFIER`)・相対パスの3種類。

## 11-component-description.txt — コンポーネント記述

```bnf
statement: import | import_C | typedef | namespace | signature
         | celltype | cell | composite_celltype | enum_specifier ';'
         | struct_specifier ';' | declaration | region
```

セル文・リージョン文を「組上げ記述」と呼ぶ。

## 11.1-import.txt — import文

```
import '(' STRING_LITERAL ')' ';'
```

文字列リテラルで指定されるCDLファイルを読込む。再帰インポート可。構文的に閉じている必要あり。

## 11.2-import_C.txt — import_C文

```
import_C '(' STRING_LITERAL ')' ';'
import_C '(' STRING_LITERAL ',' STRING_LITERAL ')' ';'
```

C言語ヘッダファイルの型定義・構造体・enum型を取込む。マクロ定義は取込まない（C_EXPで参照）。
第二引数でプリプロセッサ -D マクロを指定可能。

## 12-typedef.txt — 型定義

```
typedef type_specifier_qualifier_list declarator_list ';'
typedef '[' string | string(expr) ']' type_specifier_qualifier_list declarator_list ';'
```

`string` 指定子：ポインタ型を修飾し、NULL終端または最大長さ指定の可変長配列を示す。

## 13-namespace.txt — ネームスペース

```
namespace namespace_name '{' statement_list '}' ';'
```

一般名前空間・タグ名前空間を仕切る。再帰的定義可。
【制限】現状のリファレンス実装ではネームスペース未サポート。

## 14-signature.txt — シグニチャ

```
signature signature_name '{' function_head_list '}' ';'
function_head: type_specifier_qualifier_list declarator ';'
             | '[' 'oneway' ']' type_specifier_qualifier_list declarator ';'
```

シグニチャ = 関数頭部の集合。構文的整合性は保証するが意味的整合性は保証しない。
`oneway`（非同期呼出し可能）指定あり。

## 15-celltype.txt — セルタイプ

```
celltype celltype_name '{' celltype_statement_list '}' ';'
[celltype_specifier_list] celltype celltype_name '{' ... '}' ';'
```

### セルタイプ指定子

| 指定子 | 意味 |
|--------|------|
| `singleton` | セルがシステム中に1つだけ存在 |
| `idx_is_id` | 実行時識別に整数値を使用（有効性検査あり） |
| `active` | アクティブセル（タスクセル or タスク内包セル） |

セルタイプ文：port | attribute | var | require | factory

## 15.1-port.txt — 呼び口・受け口

```
port_type namespace_signature_name port_name ';'         # 単一
port_type namespace_signature_name port_name '[' ']' ';' # 配列（サイズ省略可）
port_type namespace_signature_name port_name '[' N ']' ';'
```

`port_type`: `call`（呼び口）または `entry`（受け口）。

## 15.2-attribute.txt — 属性

```
attribute '{' attribute_declaration_list '}' ';'
```

| 指定子 | 意味 |
|--------|------|
| `rw` | 読書き可能（デフォルトは読出し専用） |
| `omit` | セルCBへの出力なし |
| `size_is(expr)` | ポインタ型の配列サイズ指定 |

属性はデフォルトでROM配置。`rw`指定属性は内部変数とともにRAMに配置。

## 15.3-var.txt — 内部変数

```
var '{' var_declaration_list '}' ';'
var_specifier: 'size_is' '(' expression ')'
```

内部変数：セルタイプコードで読書き可能。RAM配置。`size_is`指定時は定数ポインタ（書換不可）で配列要素は書換可。

## 15.4-require.txt — リクワイア

```
require IDENTIFIER ';'
```

非コンポーネント実装プログラムを必要とすることを宣言する。
【制限】現状はメモ的。

## 15.5-factory.txt — ファクトリ

```
factory '{' factory_function_list '}' ';'   # セルごとのファクトリ
FACTORY '{' factory_function_list '}' ';'   # セルタイプファクトリ
```

ファクトリ関数 `write(filename, format_str, arg_list)` により設定ファイル（例：tecsgen.cfg）を生成。

### 名前置換マクロ

| マクロ | 置換内容 |
|--------|----------|
| `$id$` | セルタイプ名_セル名 |
| `$cell$` | セル名 |
| `$cb$` | セルCBのC言語名 |
| `$ct$` | セルタイプ名 |
| `$idx$` | セルCBのIDX |
| `$ID$` | セルのID |
| `$$` | `$` |
