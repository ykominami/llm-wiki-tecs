---
title: "TECS 動的結合 — 実行時の呼び口・受け口結合変更"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\SPCref_dynamic_join.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, dynamic-join, descriptor, dynamic, ref-desc, optional, celltype-code]
summary: "動的結合の CDL 記述とセルタイプコードの書き方。[dynamic]/[ref_desc] 呼び口指定子。Descriptor(sSignature) 型の CDL/C コードでの使い方。cRefDescCall_refer_to_descriptor() でディスクリプタ取得、cDynamicCall_set_descriptor(desc) で動的結合実行、cOptionalDynamicCall_unjoin() で未結合化。適合性ルール（提供/利用/転送）。optional との併用時の注意（is_descriptor_unjoined マクロ）。"
---

# TECS 動的結合 — 実行時の呼び口・受け口結合変更

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\SPCref_dynamic_join.rst`

## 概要

実行時に呼び口と受け口の結合を変更する機能。セルの生成は静的に行われ、結合のみを動的に変更する。

## 用語

| 用語 | 説明 |
|------|------|
| 動的呼び口 | `[dynamic]` 指定子。ディスクリプタ設定関数で結合を変更できる |
| ディスクリプタ参照呼び口 | `[ref_desc]` 指定子。結合先受け口のディスクリプタを取得できる |
| ディスクリプタ型 | `Descriptor(sSignature)` — 受け口ディスクリプタの型。関数引数にのみ使用可 |

## CDL 記述例

```tecs-cdl
signature sSignature {
   initialize();
   do_something();
   finalize();
};
signature sGetDescriptor {
   ER getDescriptor( [out] Descriptor(sSignature) *pDesc );
};
signature sSetDescriptor {
   ER setDescriptor( [in] Descriptor(sSignature) desc );
};

celltype tCelltype {
  [dynamic]   call sSignature cCallDynamic;    // 動的呼び口
  [ref_desc]  call sSignature cCallRefDesc;    // ディスクリプタ参照呼び口
  call  sGetDescriptor cGetDescriptor;         // ディスクリプタ取得
  entry sSetDescriptor eSetDescriptor;         // ディスクリプタ設定
};
```

## セルタイプコードの API

```c
// ディスクリプタ型の宣言（セルタイプコード内では typedef として使用可）
Descriptor( nNameSpace_sSignature ) desc;   // CDL: Descriptor( nNameSpace::sSignature )

// ディスクリプタ参照（ref_desc 呼び口から取得）
desc = cRefDescCall_refer_to_descriptor();
desc = cRefDescCall_refer_to_descriptor( i );  // 呼び口配列の場合

// 動的結合の実行（dynamic 呼び口にディスクリプタを設定）
cDynamicCall_set_descriptor( desc );
cDynamicCall_set_descriptor( i, desc );         // 呼び口配列の場合

// optional + dynamic 呼び口の未結合化（NULL を渡すのは誤り）
cOptionalDynamicCall_unjoin();
cOptionalDynamicCall_unjoin( i );               // 呼び口配列の場合

// optional なディスクリプタ参照呼び口の未結合状態チェック
is_descriptor_unjoined( descriptor )            // 未結合なら真
is_cOptionalRefDescCall_joined()                // 結合済みなら 1
```

## 適合性ルール

動的結合の使い方が正しいかを判定するルール（コード生成は可能だがチェックされる）。

- **提供**: `ref_desc` 呼び口 + out/in 引数に Descriptor 型
- **利用**: `dynamic` 呼び口 + in/out 引数に Descriptor 型
- **提供と利用（自己完結）**: `dynamic` 呼び口 + `ref_desc` 呼び口
- **転送**: (out/in 引数に Descriptor) かつ (in/out 引数に Descriptor)

## 制約

- `dynamic`/`ref_desc` を同一の呼び口に同時指定できない
- `dynamic`/`ref_desc` と `omit` は併用不可
- `Descriptor` はシグニチャ関数の引数（in/out/inout）にのみ使用可（属性・変数には不可）
- ディスクリプタ型シグニチャを `Descriptor()` の引数に指定できない（循環参照防止）
- `dynamic`/`ref_desc` 指定の呼び口に対応するシグニチャは引数に Descriptor 型を含んではならない
