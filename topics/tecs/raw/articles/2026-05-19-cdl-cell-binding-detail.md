---
title: "CDL 組上げ記述（セル記述）— 詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_cell.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, cell, binding, allocator, through, prototype, reverse-binding, array, id-specifier]
summary: "CDL 組上げ記述（セル記述）の完全リファレンス。allocator/generate/id/prototype 指定子。呼び口・受け口配列の結合構文（添数指定/省略）。逆結合（<=）の使用条件（prototype宣言・callbackシグニチャ）。through 指定子によるスループラグイン適用。プロトタイプ宣言（純粋/指定）の使い分け。"
---

# CDL 組上げ記述（セル記述）— 詳細リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_cell.rst`

## 基本構文

```tecs-cdl
cell tCelltype SimpleCell {
   cCall = SampleCell.eEntry;     // 呼び口を受け口に結合
   cCallArray[] = Sample0.eEntry; // 呼び口配列を受け口に結合
   attribute = 1;                 // 属性の初期値
};
```

慣習: セル名は大文字で始める。

## セル指定子

| 指定子 | 意味 |
|--------|------|
| `allocator(...)` | send/receive 指定子がある受け口関数を持つ場合に指定 |
| `generate(Plugin, "opt")` | セルプラグインの適用（呼び口結合・属性初期化・類似セル定義に使用）|
| `[id(n)]` | セルの ID 番号を指定。負値は後ろから数える |
| `[prototype]` | 指定プロトタイプ宣言（事前に結合・属性を部分指定）|

## 結合（Binding）

```tecs-cdl
cCall = Cell.eEntry;          // 基本結合
cCallArray[0] = Cell.eEntry;  // 添数指定
cCallArray[] = Cell.eEntry;   // 添数省略（出現順に0から）
```

- 呼び口配列の添数指定と省略を混在できない
- 受け口配列への結合: `Cell.eEntryArray[2]`
- `optional` 指定のない呼び口は全て結合が必要

## 逆結合（Reverse Binding）

```tecs-cdl
[prototype]
cell tMain Main {
    eBody <= Task.cBody;  // 受け口に呼び口を結合
};
```

使用可能条件:
1. `[prototype]`（指定プロトタイプ宣言）の場合
2. `callback` 指定されたシグニチャに対応づいた受け口の場合

## through 指定子

```tecs-cdl
[through(ThroughPluginName, "option")]
cCall = Cell.eEntry;
```

- 呼び口と受け口の間にスルーセルを挿入する
- テスト用フックやデバッグ用途に使用

## プロトタイプ宣言

### 純粋プロトタイプ宣言
セルの前方参照を可能にする:
```tecs-cdl
cell tCelltype Cell;  // 結合リストなし
```

### 指定プロトタイプ宣言
結合・属性の一部を事前定義:
```tecs-cdl
[prototype]
cell tMotorA MotorA {
  eHandler <= GPIO_16bit_0.cIRQ[3];
  cGPIO = GPIO_16bit_0.eGPIO[3];
};
```

- プロトタイプで定義した結合をセル定義で変更不可（二重定義エラー）
- セル定義が行われなければセルは生成されない

## id 指定子

```tecs-cdl
[id(-1)]               // 一番後ろの ID（5）
cell tCelltype Cell5{};

[id(1)]                // 一番先頭の ID（1）
cell tCelltype Cell1{};
```

- 正: 絶対位置、負: 後ろから数えた位置
- 未指定のセルは出現順に1から連番
