---
title: "CDL言語仕様"
slug: cdl-language-spec
category: concepts
summary: "TECS CDL（コンポーネント記述言語）の字句構造・BNF文法・型システム・パラメータ指定子・名前付け規則の仕様。"
tags: [tecs, cdl, bnf, lexer, type, parameter, signature, celltype, region, naming-convention]
confidence: high
volatility: cold
verified: 2026-05-18
created: 2026-05-18
updated: 2026-06-08
aliases: [CDL, Component Description Language, コンポーネント記述言語]
sources: [raw/articles/2026-05-17-tecs-spec-chap3-cdl-part1.md, raw/articles/2026-05-17-tecs-spec-chap3-cdl-part2.md, raw/articles/2026-06-08-cdl-signature-examples.md]
---

# CDL言語仕様

CDL（コンポーネント記述言語）は TECS コンポーネントモデルを形式的に記述するための言語。文法は BNF（racc記法）で定義される。前方参照は特別な記述がない限り不可。

## 字句構造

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

### 識別子・リテラル

識別子: アルファベットまたは `_` で始まり、アルファベット・数字・`_` の繰返し。最大255文字推奨。  
コメント: `/* */` で囲まれた部分。  
文字列リテラル: `\n`, `\r`, `\f`, `\t` の制御文字置換あり（factory引数のみ）。

## 名前空間（6種類）

| 種類 | 境界 |
|------|------|
| 一般名前空間 | ネームスペースにより仕切られる |
| シグニチャ関数名前空間 | 各シグニチャ |
| 仮引数名前空間 | 各関数 |
| セル属性名前空間 | 各セルタイプ（呼び口名・受け口名・属性名） |
| タグ名前空間 | ネームスペース（一般と同様） |
| フィールド名前空間 | 各構造体 |

ネームスペース識別子: 単一識別子・絶対パス (`::IDENTIFIER`)・相対パスの3種類。  
**【制限】** 現状のリファレンス実装ではネームスペース未サポート。

## コンポーネント記述 BNF

```bnf
statement: import | import_C | typedef | namespace | signature
         | celltype | cell | composite_celltype | enum_specifier ';'
         | struct_specifier ';' | declaration | region
```

`cell` 文・`region` 文を「組上げ記述」と呼ぶ。

## import / import_C

```
import '(' STRING_LITERAL ')' ';'
import_C '(' STRING_LITERAL ')' ';'
import_C '(' STRING_LITERAL ',' STRING_LITERAL ')' ';'
```

- `import`: CDLファイルを再帰的に読み込む。
- `import_C`: C言語ヘッダファイルの型定義・構造体・enum型を取込む。マクロ定義は取込まない（`C_EXP` で参照）。第二引数でプリプロセッサ `-D` マクロを指定可能。

## 型システム

### 基本型

```
type_specifier: void | float32_t | double64_t | struct_specifier | enum_specifier
              | TYPE_NAME | sign_int_type | char_t | bool_t
```

整数型: `int8_t`, `int16_t`, `int32_t`, `int64_t`, `int128_t` および `uint` 系。  
型修飾子: `const` | `volatile`

### ポインタ修飾子

| 指定子 | 意味 |
|--------|------|
| `string` | NULL終端または最大長さ指定の可変長配列 |
| `string(expr)` | 最大長さ `expr` の配列 |
| `size_is(expr)` | 配列サイズ指定 |
| `count_is(expr)` | 有効要素数指定 |

### 列挙型

`enum_type: enum | enum8 | enum16 | enum32 | enum64 | enum128`

### 構造体

`struct struct_tag '{' struct_declaration_list '}'`（union 不可、ビットフィールド不可）

### typedef

```
typedef type_specifier_qualifier_list declarator_list ';'
typedef '[' string | string(expr) ']' type_specifier_qualifier_list declarator_list ';'
```

`string` 指定子でポインタ型を可変長配列として修飾できる。

## パラメータ指定子

パラメータ基本指定子（いずれか一つ必須）:

| 指定子 | 方向 | パラメータ型 |
|--------|------|------------|
| `in` | 入力 | 非ポインタ or 単一ポインタ (const)。ポインタの場合 const 必須 |
| `out` | 出力 | 単一ポインタ（呼び元がメモリ準備） |
| `inout` | 双方向 | out と同様 |
| `send(allocator)` | 入力（アロケータ渡し） | 単一ポインタ。呼出し先が dealloc 責任 |
| `receive(allocator)` | 出力（アロケータ渡し） | 二重ポインタ。呼出し先が alloc 責任 |

`size_is`, `count_is`, `string` でポインタ型を修飾する。アロケータのシグニチャは `alloc`/`dealloc` 関数を持つ必要あり。

## シグニチャ

```
signature signature_name '{' function_head_list '}' ';'
function_head: type_specifier_qualifier_list declarator ';'
             | '[' 'oneway' ']' type_specifier_qualifier_list declarator ';'
```

シグニチャ = 関数頭部の集合。構文的整合性を保証するが意味的整合性は保証しない（意味的整合性は各シグニチャの仕様書が担う）。`oneway` で非同期呼出し可能を示せる。

### 記述例

**基本形:**

```cdl
signature sMotor {
    ER  rotateForward( [in] int32_t speed );
    ER  stop( void );
    ER  getStatus( [out] int32_t *p_speed, [out] bool_t *p_isRunning );
};
```

**oneway（非同期）:**

```cdl
signature sLogger {
    [oneway] void  log( [in,string] const char_t *message );
    ER  flush( void );
};
```

**ポインタ修飾指定子 (size_is / string):**

```cdl
signature sBuffer {
    ER  write( [in,size_is(len)] const uint8_t *data, [in] uint32_t len );
    ER  readString( [out,string] char_t *buf, [in] uint32_t maxLen );
};
```

**send/receive (アロケータ渡し):**

```cdl
signature sPacketTransfer {
    ER  send(    [send(cAlloc),size_is(len)] uint8_t *packet, [in] uint32_t len );
    ER  receive( [receive(cAlloc),size_is(*p_len)] uint8_t **p_packet, [out] uint32_t *p_len );
};
```

**シグニチャ・セルタイプ・セル組み合わせスニペット:**

```cdl
signature sMotor {
    ER  setSpeed( [in] int32_t speed );
    ER  getSpeed( [out] int32_t *p_speed );
    ER  stop( void );
};

celltype tMotorController {
    call    sMotor  cMotor;
    entry   sMotor  eMotor;
    attr { int32_t maxSpeed = 1000; };
};

cell tMotorController MotorCtrl {
    cMotor = HardwareMotor.eMotor;
    maxSpeed = 2000;
};
```

## セルタイプ

```
[celltype_specifier_list] celltype celltype_name '{' celltype_statement_list '}' ';'
```

| 指定子 | 意味 |
|--------|------|
| `singleton` | セルがシステム中に1つだけ存在 |
| `idx_is_id` | 実行時識別に整数値を使用（有効性検査あり） |
| `active` | アクティブセル（タスクセル or タスク内包セル） |

セルタイプ文: port | attribute | var | require | factory

### 属性指定子

| 指定子 | 意味 |
|--------|------|
| `rw` | 読書き可能（デフォルトは読出し専用） |
| `omit` | セルCBへの出力なし |
| `size_is(expr)` | ポインタ型の配列サイズ指定 |

属性はデフォルトでROM配置。`rw` 指定属性は内部変数とともにRAMに配置。

### ファクトリ

```
factory '{' factory_function_list '}' ';'   # セルごとのファクトリ
FACTORY '{' factory_function_list '}' ';'   # セルタイプファクトリ
```

`write(filename, format_str, arg_list)` で設定ファイル（例: `tecsgen.cfg`）を生成。

名前置換マクロ:

| マクロ | 置換内容 |
|--------|----------|
| `$id$` | セルタイプ名_セル名 |
| `$cell$` | セル名 |
| `$cb$` | セルCBのC言語名 |
| `$ct$` | セルタイプ名 |
| `$idx$` | セルCBのIDX |
| `$ID$` | セルのID |
| `$$` | `$` |

## セル・結合

```
cell namespace_celltype_name cell_name '{' join_list '}' ';'

join: ca_name '=' expression ';'
    | ca_name '[' ']' '=' expression ';'
    | ca_name '[' array_index ']' '=' expression ';'
    | ca_name '=' initializer ';'
```

スルー結合: `'[' 'through' '(' plugin_name ',' plugin_arg ')' ']' join`

## 複合セルタイプ

```
composite composite_celltype_name '{' composite_celltype_statement_list '}' ';'
```

複合セルタイプ文: port | composite_attribute | internal_cell | export_join

プロトタイプ宣言（受け口を相互参照し合うセルの前方参照）:
```
cell internal_namespace_celltype_name internal_cell_name ';'
```

外部結合: `export_name '=' internal_ref_cell_name '.' internal_cell_elem_name ';'`

## リージョン

```
'[' region_specifier_list ']' region region_name '{' region_statement '}' ';'
```

| 指定子 | 意味 |
|--------|------|
| `in_through(plugin, arg)` | 外部→内部への結合を許可（スルーセル生成） |
| `out_through(plugin, arg)` | 内部→外部への結合を許可 |
| `to_through(region_name, plugin, arg)` | 兄弟リージョンへの結合を許可 |

デフォルトでリージョン間結合は禁止。引数省略で単純許可。

## 式

BNF文法: primary_expression → postfix → unary → cast → multiplicative → additive → shift → relational → equality → and/xor/or → logical_and → logical_or → conditional → expression

コンマ演算子・代入演算子・関数呼び出しは使えない。

`C_EXP('string')`: Cのマクロ定数を参照するための手段。

## 初期化子

```
initializer: constant_expression
           | '{' initializer_list '}'
           | 'C_EXP' '(' STRING_LITERAL ')'
```

## 名前付け規則

| 要素 | 接頭文字 | 備考 |
|------|----------|------|
| シグニチャ | `s` | 2文字目大文字 |
| シグニチャ（非タスクコンテキスト） | `si` | |
| セルタイプ | `t` | 2文字目大文字 |
| 呼び口 | `c` | 2文字目大文字 |
| 受け口 | `e` | 2文字目大文字 |
| セル | なし | 先頭大文字 |
| 関数 | なし | 先頭小文字 |

単語区切り: 1文字目大文字・単語を直接連結（`_` なし）。

## See Also

- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](tecs-component-model.md)) — セル・シグニチャ・結合の概念定義
- [[celltype-implementation|セルタイプ実装モデル]] ([セルタイプ実装モデル](../topics/celltype-implementation.md)) — CDLから生成されるCコードの構造
- [[tecsgen-command-reference|tecsgenコマンドリファレンス]] ([tecsgenコマンドリファレンス](../references/tecsgen-command-reference.md)) — CDL処理コマンドのオプション

## Sources

- [TECS仕様書 第3章CDL前半](../../raw/articles/2026-05-17-tecs-spec-chap3-cdl-part1.md)
- [TECS仕様書 第3章CDL後半](../../raw/articles/2026-05-17-tecs-spec-chap3-cdl-part2.md)
