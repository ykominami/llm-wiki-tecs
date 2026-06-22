---
title: "CDL（コンポーネント記述言語）"
category: concepts
tags: [tecs, cdl, component-description-language, signature, celltype, cell, namespace, region, binding, factory]
summary: "TECS の CDL（Component Description Language）の構文体系。C 言語規約準拠。シグニチャ・セルタイプ・複合セルタイプ・組上げ記述・ネームスペース・リージョンの6要素で構成される。"
confidence: high
volatility: cold
verified: 2026-05-19
created: 2026-05-06
updated: 2026-06-08
sources:
  - raw/articles/2026-05-06-tecs-cdl-reference.md
  - raw/articles/2026-05-19-cdl-signature-detail.md
  - raw/articles/2026-05-19-cdl-celltype-detail.md
  - raw/articles/2026-05-19-cdl-cell-binding-detail.md
  - raw/articles/2026-05-19-cdl-expression.md
  - raw/articles/2026-05-19-cdl-type.md
  - raw/articles/2026-05-19-cdl-lex.md
  - raw/articles/2026-05-28-cdl-preface-syntax.md
  - raw/articles/2026-05-28-cdl-undocumented.md
  - raw/articles/2026-06-08-cdl-signature-examples.md
---

# CDL（コンポーネント記述言語）

CDL（Component Description Language）は TECS のコンポーネント構造を記述する言語。C 言語の文法規則に準拠。ファイル拡張子は `.cdl`、文字コードは UTF-8（SJIS / EUC も対応）。

## CDL の記述要素

標準的な記述順:

1. **前置部（Preamble）** — C ヘッダのインポート、typedef、struct、enum、定数定義
2. **シグニチャ記述** — インターフェース定義（関数ヘッダ集合）
3. **セルタイプ記述** — コンポーネント型の定義
4. **複合セルタイプ記述** — 複数セルを内包するコンポーネント型の定義
5. **組上げ記述（セル記述）** — インスタンス生成と結合
6. **ネームスペース / リージョン** — 名前衝突防止・構造化

## 前置部の詳細

型定義など前方参照できない要素はシグニチャより前に記述する必要がある。

### import_C — C ヘッダのインポート

```cdl
import_C( "my_header.h" );
```

**取込まれるのは型定義（typedef）のみ。** `#define` マクロ等は取込まれない。
- マクロ定義の参照には `C_EXP` を用いる
- C++ ヘッダは取込み不可

### import — CDL ファイルのインポート

```cdl
import( <reusable.cdl> );   // 山括弧: 再利用ファイル（tecsgen はテンプレートを生成しない）
import( "appl.cdl" );       // 二重引用符: 分割記述（テンプレートコードを生成）
```

### typedef / struct / const

```cdl
typedef  double64_t LengthM;
struct tag { int8_t count; };      // 構造体変数の定義は不可
const double64_t PI = 3.14159265;  // global_tecsgen.h に #define として出力
```

`enum` は**未実装**（CDL 文法に存在するが処理されない）。

## シグニチャ

関数ヘッダの集合。呼び口・受け口に対応するインターフェース。慣習上シグニチャ名の先頭は `s`。

### 記述例

**基本形:**

```cdl
signature sMotor {
    ER  rotateForward( [in] int32_t speed );
    ER  rotateBackward( [in] int32_t speed );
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

**send/receive（アロケータ渡し）:**

```cdl
signature sAlloc {
    ER  alloc( [in] size_t size, [out] void **p_buf );
    ER  dealloc( [in] void *buf );
};

signature sPacketTransfer {
    ER  send(    [send(cAlloc),size_is(len)] uint8_t *packet, [in] uint32_t len );
    ER  receive( [receive(cAlloc),size_is(*p_len)] uint8_t **p_packet, [out] uint32_t *p_len );
};
```

**callback シグニチャ:**

```cdl
[callback] signature siEventHandler {
    void  onDataReady( [in] uint32_t dataSize );
    void  onError( [in] int32_t errorCode );
};
```

> 全例（nullable / context / ASP3 実例 / セルタイプ組み合わせ）は [[cdl-signature-examples]] を参照。

### シグニチャ指定子

| 指定子 | 意味 |
|--------|------|
| `callback` | コールバック用（受け口 → 呼び口の逆結合を可能にする） |
| `context("task"\|"non-task"\|"any")` | 実行コンテキスト（設計ドキュメント用） |
| `deviate` | 標準規則に違反する引数を持つことを示す |

### パラメータ方向指定子

| 指定子 | 方向 | 非ポインタ | メモリ解放 |
|--------|------|-----------|-----------|
| `in` | 呼び元→呼び先 | ○ | なし |
| `out` | 呼び元←呼び先 | ✗ | なし |
| `inout` | 双方向 | ✗ | なし |
| `send` | 呼び元→呼び先 | ✗ | **あり** |
| `receive` | 呼び元←呼び先 | ✗ | **あり** |

`send` / `receive` はメモリ解放を伴う。`oneway` 関数ヘッダでは `in` / `send` のみ使用可。

### ポインタ修飾指定子

| 指定子 | 意味 |
|--------|------|
| `size_is(param)` | 配列を指す。サイズは `param` で指定 |
| `count_is(param)` | 有効要素数（`size_is` と組み合わせ） |
| `string` | NULL 終端文字列 |
| `nullable` | NULL ポインタ渡しを許可 |

## セルタイプ

コンポーネント型を定義する。セルはいずれかのセルタイプに属する。

### セルタイプ指定子

| 指定子 | 意味 |
|--------|------|
| `active` | タスク・ハンドラ等、受け口関数が呼ばれなくても動作する |
| `generate(Plugin, ...)` | セルタイププラグイン適用 |
| `idx_is_id` | セルの実行時識別に整数値を使用 |
| `singleton` | システム中に1つだけ存在するセルタイプ |

### ポート

- **呼び口（Call Port）**: 受け口関数を呼び出すための口
  - `optional` — 未結合でも良い
  - `omit` — 出力コードから除外
  - 配列形式で複数セルへの結合が可能
- **受け口（Receptacle）**: 機能を提供するための口
  - `allocator` — リレーアロケータを指定
  - `inline` — インライン関数として実装

### 属性と変数

| 要素 | 配置 | 実行時書き換え | 説明 |
|------|------|--------------|------|
| **属性（Attribute）** | ROM | 不可 | セル生成時に上書き可能な定数 |
| **変数（Variable）** | RAM | 可 | セルの内部状態 |

### ファクトリ（Factory）

コンフィギュレーション生成用。`write` 関数でファイルと出力フォーマット（printf 形式）を指定。

**名前置換文字列**:

| 置換文字列 | 置換内容 |
|-----------|---------|
| `$id$` | セルタイプ名とセル名を `_` で連結 |
| `$cell$` | セル名 |
| `$cb$` | セルの CB の C 言語名 |
| `$ct$` | セルタイプ名 |
| `$idx$` | セルの CB の IDX |
| `$ID$` | セルの ID |

## 組上げ記述（セル記述）

セル（インスタンス）を生成し、呼び口に受け口を割り付ける。

```cdl
cell tMyType MyCell {
    cCall = AnotherCell.eEntry;  // 結合
    myAttr = 42;                  // 属性初期値
};
```

### セル指定子

| 指定子 | 意味 |
|--------|------|
| `id(N)` | セルタイプ内でのセル番号を指定 |
| `prototype` | セル宣言をプロトタイプとしてマーク |
| `allocator` | send/receive 引数がある受け口関数に必要 |

### プロトタイプ宣言

| 種類 | 説明 |
|------|------|
| 純粋プロトタイプ | 結合リストなし。前方参照を可能にする |
| 指定プロトタイプ | 結合・属性を部分的または完全に事前指定 |

## 型システム

CDL の組み込み型（`tecs.h` → `t_stddef.h` で定義）:

| 型 | サイズ |
|----|--------|
| `int8_t` 〜 `int64_t` / `uint8_t` 〜 `uint64_t` | 8〜64 bit 整数 |
| `float32_t` / `double64_t` | 32/64 bit 浮動小数点 |
| `char_t` | 文字型 |

C の typedef 型（`ER`, `ID`, `ATR`, `FLGPTN` 等）は `import_C` または `tecs.h` 経由で使用。

## 式と C_EXP

`C_EXP("C言語式")` は CDL 初期化子として C 言語式を埋め込む際に使用する。**単独の初期化子としてのみ有効** — 他の演算子と組み合わせることはできない。

```tecs-cdl
id        = C_EXP("SEMID_$id$");           // OK: 単独
attribute = C_EXP("TA_TPRI | TA_CLR");    // OK: C_EXP 内で演算
value     = C_EXP("BASE") + 1;            // NG: C_EXP を演算に使用
```

プラグイン引数は `param=value` 形式のカンマ区切りリスト。

## 識別子とキーワード

CDL の識別子は C 言語と同じ規則（英数字・アンダースコア、先頭は英字）。キーワードと指定子キーワードは予約語。

代表的キーワード: `signature`, `celltype`, `composite`, `namespace`, `region`, `cell`, `call`, `entry`, `attr`, `var`, `factory`, `import_C`

指定子キーワード（`[]` 内のみで有効）: `in`, `out`, `inout`, `send`, `receive`, `dynamic`, `ref_desc`, `restrict`, `through`, `optional`, `omit`, `inline`, `allocator`, `active`, `singleton`, `generate`

## 既知の未記載事項

CDL リファレンスとして未文書化の項目（実装済み・未実装含む）:

| 状態 | 項目 |
|---|---|
| 実装済み・未文書化 | アロケータの説明 |
| 実装済み・未文書化 | 構造体メンバの指定子 |
| 未実装 | リージョンのクラス属性 |
| 未実装 | `enum`（文法にのみ存在） |

> 動的結合（`[dynamic]`/`[ref_desc]`）は CDL 仕様・実装ともに存在する。詳細は [[advanced-cdl-features]] を参照。

## See Also

- [[cdl-signature-examples]] ([シグニチャ記述例](references/cdl-signature-examples.md)) — 全 CDL シグニチャ構文例（nullable/context/ASP3実例/セルタイプ組み合わせ）
- [[cdl-naming-conventions]] ([命名規則](references/cdl-naming-conventions.md)) — シグニチャ・セルタイプ・セルの接頭文字規則
- [[mruby-api]] ([mruby API](references/mruby-api.md)) — MrubyBridgePlugin が生成する TECS::*Pointer / TECS::StructTAG（signature の型定義が対応）
- [[advanced-cdl-features]] ([CDL 高度機能](concepts/advanced-cdl-features.md)) — composite/namespace/region/restrict/動的結合
- [[implementation-model]] ([実装モデル](concepts/implementation-model.md)) — セルタイプコードの実装方法
- [[implementation-patterns]] ([実装パターン](concepts/implementation-patterns.md)) — factory/FOREACH/アロケータ
- [[tcd-notation]] ([TCD 記法](topics/tcd-notation.md)) — コンポーネント図（TCD）の記法
- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](topics/asp3-kernel-objects.md)) — CDL で定義するカーネルオブジェクトのリファレンス
