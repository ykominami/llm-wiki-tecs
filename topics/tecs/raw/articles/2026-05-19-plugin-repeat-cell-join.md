---
title: "RepeatCellPlugin / RepeatJoinPlugin — セル・結合の繰り返し生成"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\RepeatCellPlugin+RepeatJoinPlugin.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, plugin, repeat-cell, repeat-join, cell-plugin, bulk-generation]
summary: "RepeatCellPlugin はセル全体を count 個繰り返す。末尾数字をカウントアップ（セル名・右辺セル名・受け口配列添数・末尾数字の識別子が対象）。RepeatJoinPlugin は呼び口配列添数0の結合のみを count 個繰り返す（セル自体は繰り返さない）。両プラグインとも count=N または count=CONST_NAME を指定。制限: allocator/through 指定子非対応（RepeatCellPlugin）。RepeatCellPlugin は tmp_*.cdl を生成・import、RepeatJoinPlugin は空の tmp ファイルのみ（内部でセルに結合を追加）。"
---

# RepeatCellPlugin / RepeatJoinPlugin — セル・結合の繰り返し生成

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\RepeatCellPlugin+RepeatJoinPlugin.rst`

## RepeatCellPlugin — セルを N 個繰り返す

```tecs-cdl
[generate(RepeatCellPlugin,"count=5")]
cell tCelltype Cell_000 {
    cCall  = Cell.eEntry;         // (1) 右辺セル名末尾の数字もカウントアップ
    cCall2 = Cell_010.eEntry;     // (2) 右辺が連番セル名
    cCall3 = CellA.eEntryArray[50]; // (3) 受け口配列添数をカウントアップ
    size   = SIZE_000;            // (4) 末尾数字の識別子もカウントアップ
};
// → Cell_000 〜 Cell_004 を生成
```

### カウントアップの対象

| 対象 | 条件 |
|------|------|
| セル名 | 末尾が1桁以上の数字 |
| 右辺のセル名 | 末尾が1桁以上の数字 |
| 受け口配列の添数 | 右辺が配列の場合 |
| 右辺の識別子 | 末尾が1桁以上の数字 |

**制限**: `allocator` 指定子・`through` 指定子は非対応。

## RepeatJoinPlugin — 結合のみ N 個繰り返す

```tecs-cdl
[generate(RepeatJoinPlugin,"count=5")]
cell tCelltype Cell_000 {
    cCall[0]  = Cell000.eEntry;    // cCall[1]=Cell001.eEntry ... まで生成
    cCallX[0] = CellX.eEntry[0];   // cCallX[1]=CellX.eEntry[1] ... まで生成
};
```

呼び口配列の添数が `0` の結合を count 個繰り返す。  
- 右辺セル名が `0` の繰り返しで終わる場合 → カウント番号に置き換え  
- 右辺受け口配列の添数が `0` → カウント番号に置き換え

**制限**: セル自体は繰り返さない（RepeatCellPlugin と異なる）。

## オプション

```
count=N       # 整数リテラル（1 以上）または単一定数名
```

## 生成ファイル

- RepeatCellPlugin: `gen/tmp_RepeatCellPlugin_N.cdl` を生成してインポート
- RepeatJoinPlugin: 空の `tmp_RepeatJoinPlugin_N.cdl` のみ（ジェネレータ内部でセルに結合を追加）
