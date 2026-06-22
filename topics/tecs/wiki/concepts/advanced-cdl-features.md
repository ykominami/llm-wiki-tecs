---
title: "CDL 高度機能 — composite / namespace / region / restrict / 動的結合"
category: concepts
tags: [tecs, cdl, composite, namespace, region, restrict, dynamic-join, descriptor, scope, through]
aliases: [CDL 複合セルタイプ, CDL リージョン, CDL 動的結合, restrict 指定子]
summary: "TECS CDL の高度な構造化・制御機能。composite（複合セルタイプ）、namespace（名前衝突防止）、region（レイアウト・アクセス制御）、restrict 指定子（呼び出し元制限）、動的結合（実行時の受け口切り替え）の5機能を解説。"
confidence: high
volatility: cold
verified: 2026-05-19
created: 2026-05-19
updated: 2026-05-19
sources:
  - raw/articles/2026-05-19-cdl-composite.md
  - raw/articles/2026-05-19-cdl-namespace.md
  - raw/articles/2026-05-19-cdl-region.md
  - raw/articles/2026-05-19-spc-restrict.md
  - raw/articles/2026-05-19-spc-dynamic-join.md
  - raw/articles/2026-05-19-cdl-scope.md
  - raw/articles/2026-05-19-cdl-lex.md
  - raw/articles/2026-05-19-cdl-expression.md
  - raw/articles/2026-05-19-cdl-type.md
---

# CDL 高度機能 — composite / namespace / region / restrict / 動的結合

CDL には基本的な signature / celltype / cell 記述の他に、大規模システム向けの構造化・制御機能が用意されている。

## composite（複合セルタイプ）

複数のセルをひとまとまりにして外部から単一コンポーネントとして見せる機能。

```tecs-cdl
composite tMyComposite {
    call   sEntry cExtCall;        // 外部への呼び口をエクスポート
    entry  sEntry eExtEntry;       // 外部への受け口をエクスポート
    attr   int32_t myAttr = 0;     // 属性のエクスポート

    cell tInner Inner1 {
        cInnerCall => composite.cExtCall;  // 呼び口を外部に繋げる
        attr = composite.myAttr;
    };
    composite.eExtEntry => Inner1.eInnerEntry;  // 受け口を内部セルへ
};
```

**エクスポート構文**:
- 呼び口: `cPort => composite.cExternalCall` — 内部の呼び口を composite の外部呼び口として露出
- 受け口: `composite.eExternalEntry => inner.eInternalEntry` — 外部からの受け口を内部セルへ転送
- 属性の `$id$` は composite セル名に解決される（内部セルの `$id$` ではない）

## namespace（名前衝突防止）

識別子の名前衝突を防ぐためのスコープ機能。慣習として名前の先頭に `n` を付ける。

```tecs-cdl
namespace nMyNS {
    signature sEntry { ... };
    celltype tCell { ... };
};
```

### 3種類の識別子形式

| 形式 | 例 | 説明 |
|------|-----|------|
| 単純名 | `tCell` | 現在のスコープから探索 |
| 絶対パス | `::nMyNS::tCell` | ルートから指定 |
| 相対パス | `nMyNS::tCell` | 現在のスコープから相対 |

namespace は入れ子にできる。外側のスコープにある識別子は内側から参照可能（スコープチェーン）。

## region（セルレイアウト・アクセス制御）

セルをメモリ・アドレス空間などのドメインに配置し、境界を越えた通信を制御する機能。慣習として名前の先頭に `r` を付ける。

```tecs-cdl
[node]
region rSecure {
    cell tSecret SecretCell { ... };
};
[node]
region rNormal {
    cell tUser UserCell {
        cSecure = SecretCell.eSecure; // 境界越えの結合
    };
};
```

### リージョン属性

| 指定子 | 意味 |
|--------|------|
| `[node]` | 独立したアドレス空間（ユーザ空間等） |
| `[linkunit]` | 独立したリンク単位（.soファイル等） |
| `[domain]` | セキュリティドメイン |
| `[class]` | クラスベースのグループ化 |

### through ポート（境界越え通信）

リージョン境界を越える通信には through-cell が介在する。

```tecs-cdl
region rSecure {
    [in_through( "RPCPlugin" )]
    entry sSecure eSecure;  // 外部からこのリージョンへの入り口
};
```

| through 種別 | 方向 | 説明 |
|-------------|------|------|
| `in_through` | 外→内 | 外部からリージョン内への呼び口 |
| `out_through` | 内→外 | リージョン内から外への呼び口 |
| `to_through` | 任意→指定セル | 特定セルへ直接ルーティング |

through 文字列はプラグイン名で、置換変数 `$source$` / `$destination$` / `$start_region$` / `$end_region$` が使用できる。

## restrict 指定子（受け口アクセス制御）

特定のリージョンからのみ受け口を呼び出せるように制限する。

```tecs-cdl
celltype tKernelObject {
    [restrict(eControl = {rUserSpace1, rUserSpace2})]
    entry sControl eControl;
};
```

- 指定したリージョン一覧以外からの呼び出しはコンパイルエラー
- ドメインプラグインが through-cell を挿入して実装される
- セキュリティ境界を CDL レベルで宣言できる

## 動的結合（Dynamic Join）

実行時に呼び口の結合先を切り替える機能。

### CDL 記述

```tecs-cdl
celltype tSwitchable {
    [dynamic]
    call sEntry cDynamic;           // 動的呼び口（初期値なし可）

    [ref_desc]
    call sEntry cDescriptor;        // Descriptor を受け取る呼び口
};
```

### セルタイプコード

```c
// 結合先を切り替える
Descriptor(sEntry) desc = cDescriptor_refer_to_descriptor();
cDynamic_set_descriptor(desc);

// 結合を解除する
cDynamic_unjoin();

// 現在の結合先を取得する（ref_desc 受け口経由）
Descriptor(sEntry) current = cDescriptor_refer_to_descriptor();
```

### Descriptor 型

`Descriptor(sSignature)` — 受け口への参照を格納する型。`[ref_desc]` 指定の呼び口関数 `refer_to_descriptor()` で取得し、`[dynamic]` 指定の呼び口 `set_descriptor()` で設定する。

## 型システム

CDL の組み込み整数型（tecs.h / t_stddef.h で定義）:

| 型 | サイズ |
|----|--------|
| `int8_t` / `uint8_t` | 8 bit |
| `int16_t` / `uint16_t` | 16 bit |
| `int32_t` / `uint32_t` | 32 bit |
| `int64_t` / `uint64_t` | 64 bit |
| `float32_t` | 32 bit 浮動小数点 |
| `double64_t` | 64 bit 浮動小数点 |
| `char_t` | 文字型 |

C 言語の typedef 型（`ER`, `ID`, `FLGPTN` 等）は `import_C` または tecs.h 経由で使用可能。

## 式と C_EXP

`C_EXP("式")` — CDL 初期値として C 言語式を埋め込む。**独立した初期化子としてのみ使用可**（演算式の一部には使えない）。

正しい使用例:
```tecs-cdl
id = C_EXP("SEMID_$id$");
attribute = C_EXP("TA_TPRI | TA_CLR");  // OR 演算は C_EXP 内で行う
```

誤った使用例:
```tecs-cdl
value = C_EXP("BASE") + 1;  // エラー: 演算の一部には使えない
```

## スコープルール

CDL には6種類のスコープがある。識別子解決は **一般スコープ**（namespace / region 境界が基準）で行われる。内側から外側への参照は常に可能だが、外側から内側は明示的パスが必要。同名の識別子がある場合は内側のものが優先（シャドウイング）。

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — 基本構文（シグニチャ・セルタイプ・組上げ）
- [[implementation-patterns]] ([実装パターン](concepts/implementation-patterns.md)) — restrict/dynamic の実装側コード
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS のアーキテクチャ全体
