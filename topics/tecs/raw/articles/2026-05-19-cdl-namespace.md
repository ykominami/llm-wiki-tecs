---
title: "CDL ネームスペース記述 — 名前衝突回避"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_namespace.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, namespace, scope, identifier, global-name]
summary: "namespace キーワードによるセルタイプ・シグニチャの名前空間分離。慣習: nNS のように 'n' で始める。セルはリージョン下に置くためネームスペースに置けない（struct/typedef/const も同様）。ネームスペース識別子の3種類: 単一識別子（親方向へ再帰探索）、絶対パス指定（:: から始まる）、相対パス指定（nNS::sSignature 形式）。リージョンも名前有効範囲を区切るためセル指定でもネームスペース識別子を使用できる。"
---

# CDL ネームスペース記述 — 名前衝突回避

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_namespace.rst`

## 基本構文

```tecs-cdl
namespace nNS {
    signature sSig {
       void func( void );
    };
    [active]
    celltype tCelltype {
       entry sSig eEntry;
    };
};

cell nNS::tCelltype Cell {};
```

**慣習**: ネームスペース名は `n` で始める。

- 同じネームスペース名を複数回記述可能（分割定義）
- ネームスペースは再帰的に入れ子にできる

## ネームスペースに置けないもの

セル、struct タグ、typedef 型名、const 定数、enum はネームスペースに置けない。  
セルは **リージョン** の下に置く（レイアウト制御も兼ねるため）。

## ネームスペース識別子の種類

| 種類 | 説明 | 例 |
|------|------|-----|
| 単一識別子 | 同じ NS → 親 NS へ再帰探索 | `tCelltype` |
| 絶対パス指定 | ルートから指定 | `::nNS::tCelltype` |
| 相対パス指定 | 現在 NS から内側方向 | `nNS::sSignature` |

相対パスは外側（親）方向への再帰探索は行うが、内側（子）方向への再帰探索は行わない。  
一致するものが見つからない場合、上位ネームスペースから順に探索する。
