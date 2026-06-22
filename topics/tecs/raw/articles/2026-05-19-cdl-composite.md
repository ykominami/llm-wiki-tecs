---
title: "CDL 複合セルタイプ記述 — composite リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_composite.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, composite, celltype, export, internal-cell, allocator, singleton, active]
summary: "composite キーワードによる複合セルタイプの定義。内部セルの呼び口/受け口/属性のエクスポート構文（呼び口は => で内側に、受け口は composite.eEntry => 形式で外側に記述）。active/singleton 指定子は内部セルが1つでも active/singleton なら必要。属性の C_EXP で $id$/$ct$/$cell$ は複合セルの名前に置換され、内部セルの $id$ は展開後のセル名に置換される仕様。リレーアロケータと内部アロケータの指定方法。"
---

# CDL 複合セルタイプ記述 — composite リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_composite.rst`

## 基本構文

```tecs-cdl
[singleton]
composite tCompositeCelltype {
    entry sSignature eEntry;         // 受け口（エクスポート先）
    call  sSignature cCall;          // 呼び口（エクスポート先）
    attr {
        int32_t val = 10;
    };

    cell tCelltype Cell1 {
        cCellCall = Cell2.eEntry;
        val = composite.val;         // 属性をエクスポート
    };
    cell tCelltype Cell2 {
        cCall => composite.cCall;    // 呼び口をエクスポート（内側に記述）
    };
    composite.eEntry => Cell2.eEntry; // 受け口をエクスポート（外側に記述）
};
```

## 指定子

| 指定子 | 条件 |
|--------|------|
| `active` | 内部セルのセルタイプが1つでも active の場合に必要 |
| `singleton` | 内部セルのセルタイプが1つでも singleton の場合に必要（全部非シングルトンでも指定可能） |

## エクスポート

| 対象 | 記述場所 | 構文 |
|------|---------|------|
| 呼び口 | 内部セル内 | `cCall => composite.cExtCall;` |
| 受け口 | 内部セル外 | `composite.eExtEntry => InnerCell.eEntry;` |
| 属性 | 内部セル内 | `val = composite.val;` |

配列全体のエクスポートは可能だが、特定の添数のみのエクスポートは不可。

## C_EXP の名前置換ルール（composite 特有）

composite の `attr` に現れる `C_EXP` での置換:

- `$id$`, `$ct$`, `$cell$` → **複合セルの名前**（複合セルタイプ名_複合セル名）
- 内部セルの `C_EXP` の `$id$` → **展開後の内部セル名**

例: `CompositeCell.Cell1` の `B_$id$` → `B_CompositeCell_Cell1`

## 使用不可の指定子（composite では不要）

- 受け口: `inline` 指定子
- 属性: `omit` 指定子
- 内部セル: `omit`, `inline` 指定子
