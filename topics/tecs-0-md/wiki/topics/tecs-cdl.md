---
title: "TECS CDL（コンポーネント記述言語）"
category: topic
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, cdl, component-description-language, syntax, grammar]
aliases: [TECS CDL, CDL, コンポーネント記述言語, Component Description Language]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECS CDL（TECSコンポーネント記述言語）の構成と主要な記述要素の概観。シグニチャ・セルタイプ・セル・結合・複合セルタイプ・リージョン等をCDLで記述する。C言語ベースの字句構造を持ち、tecsgenで処理される。"
---

# TECS CDL（コンポーネント記述言語）

> TECS CDL（TOPPERS Embedded Component System Component Description Language）は、TECSコンポーネントの**正確な定義**と**コンポーネントを組合わせたシステムの組上げ**を記述するための専用言語である。tecsgenによって処理され、インタフェースコード・ヘッダファイル・テンプレートを生成する。

## CDLで記述するもの

| 記述内容 | 説明 |
|----------|------|
| シグニチャ定義 | セル間インタフェース（関数ヘッダの集合） |
| セルタイプ定義 | ソフトウェア部品の型式（口・属性・変数） |
| セルの配置 | どのセルタイプのセルをどこに置くか |
| 結合 | 呼び口と受け口の接続 |
| 複合セルタイプ定義 | セルの組み合わせによる新型式 |
| リージョン定義 | セルの配置分割・マルチプロセッサ対応 |
| 定数定義 | CDL内で使う定数 |
| 宣言 | 型宣言等 |

CDLで記述**しない**もの：セルの振る舞い（実装コード）→ C言語で記述

## 字句構造

- **キーワード**: `signature`, `celltype`, `cell`, `composite`, `region`, `entry`, `call`, `attr`, `var`, `in`, `out`, `inout`, `send`, `receive`, `oneway`, `singleton`, `active`, `optional`, `through`, `require`, `allocator`, `factory`, `region`, `namespace` 等
- **識別子**: C言語に準じた識別子規則
- **文字コード**: ファイルはASCIIまたはUTF-8（日本語コメント可）
- **コメント**: `//` 行コメント、`/* */` ブロックコメント（C言語と同様）
- **リテラル**: 整数・浮動小数点・文字列・文字
- **型名**: C言語の型名を使用（`int32_t`, `char`, `float`等）

## 名前有効範囲

CDLはネームスペース機構を持つ：
- **一般名前有効範囲**: 通常の識別子スコープ
- **シグニチャ関数名前有効範囲**: シグニチャ内の関数名
- **仮引数名前有効範囲**: 関数引数の名前
- **セル属性名前有効範囲**: セルの属性アクセス
- **タグ名前有効範囲**: struct/union タグ
- **フィールド名前有効範囲**: struct/union フィールド

## 主要な記述単位

```
// シグニチャ
signature tMySignature {
    ER func([in] int32_t val, [out] int32_t *p_result);
};

// セルタイプ
celltype tMyCell {
    entry tMySignature eEntry;
    call  tMySignature cCall;
    attr  { int32_t limit = 10; };
    var   { int32_t count; };
};

// セルと結合（組上げ）
cell tMyCell cellA {
    cCall = cellB.eEntry;
    limit = 5;
};
cell tMyCell cellB {};
```

## ネームスペース

CDLはC++風のネームスペースを持ち、シグニチャやセルタイプを名前空間で整理できる。ルートネームスペース（`::`）とルートリージョンが定義される。

## 名前付け規則

[[tecs-naming-conventions|名前付け規則]] ([名前付け規則](../references/tecs-naming-conventions.md)) により、接頭文字による型情報エンコードと単語区切り規則が定められている（例：シグニチャ名は `t` 接頭辞、セルタイプ名は `t` 接頭辞）。

## tecsgenの出力

tecsgenがCDLを処理して生成するもの：
- インタフェースコード（呼び口マクロ、受け口スケルトン等）
- ヘッダファイル（`<CellTypeName>.h`）
- セルタイプコードテンプレート（`<CellTypeName>.c`）
- コンフィギュレーションファイル（ファクトリ）

## See Also

- [[tecs-overview|TECSの概要]] ([TECSの概要](tecs-overview.md)) — CDLの位置づけ
- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](tecs-component-model.md)) — CDLで表現するモデル
- [[tecs-signature|シグニチャ]] ([シグニチャ](../concepts/tecs-signature.md)) — CDLのシグニチャ記述
- [[tecs-celltype|セルタイプ]] ([セルタイプ](../concepts/tecs-celltype.md)) — CDLのセルタイプ記述
- [[tecs-naming-conventions|名前付け規則]] ([名前付け規則](../references/tecs-naming-conventions.md)) — CDL識別子の命名規則

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — 第4章「TECSコンポーネント記述言語（TECS CDL）」（pp.41–127）
