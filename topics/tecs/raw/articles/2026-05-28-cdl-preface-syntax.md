---
title: "CDL 前置部（import_C・import・typedef・struct・const）"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_preface.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, cdl, import, typedef, struct, const, syntax, reference]
summary: "TECS CDL の前置部に記述できる要素の解説。import_C（Cヘッダのインポート、typedef のみ取込み）・import（CDLファイルのインポート、再利用と分割の2形式）・typedef・struct・enum（未実装）・const の構文と使用例。"
---

# CDL 前置部

型定義など前方参照できない要素は、参照される前に記述する必要がある。

前置部に記述できるもの:
- `import_C`
- `import`
- `typedef`
- `struct`
- `enum`（未実装）
- `const`

## import_C — C ヘッダのインポート

```cdl
import_C( "my_header.h" );
```

**取込まれるのは型定義（typedef）のみ。** マクロ定義（`#define`）を含むその他は取込まれない。

- 【注意】マクロ定義の参照には `C_EXP` を用いる
- 【注意】C++ ヘッダは取込み不可

## import — CDL ファイルのインポート

### 再利用ファイルとして取込む（山括弧）

```cdl
import( <reusable.cdl> );
```

`reusable.cdl` 内のセルタイプは作成済みとみなされ、tecsgen はテンプレートを生成しない。

### 分割記述として取込む（ダブルクォート）

```cdl
import( "appl.cdl" );
```

`appl.cdl` 内のセルタイプは開発中とみなされ、tecsgen はテンプレートコードを生成する。

## typedef — 型定義

C 言語と同様。

```cdl
typedef  double64_t LengthM;
typedef  double64_t WeightKg;
typedef  int64_t    size64_t;
```

## struct — 構造体

タグとメンバーの記述は C 言語と同様。構造体変数の定義は不可。

```cdl
struct tag {
  int8_t  count;
};
```

## enum — 列挙

【注意】実装されていない。

## const — 定数

C 言語の定数と同様。CDL ファイル内の式を記述するところで参照可能。  
tecsgen は `global_tecsgen.h` のマクロとして出力する。

```cdl
const double64_t PI = 3.14159265;
```
