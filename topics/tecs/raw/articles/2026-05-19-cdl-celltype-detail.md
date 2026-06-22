---
title: "CDL セルタイプ記述 — 詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_celltype.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, celltype, active, singleton, idx_is_id, generate, factory, require, allocator, optional, omit, inline]
summary: "CDL セルタイプ記述の完全リファレンス。active/singleton/generate/idx_is_id 指定子。呼び口 (call) の optional/omit 指定子。受け口 (entry) の allocator/inline/固定結合。属性/変数の choice/omit/size_is 指定子。ファクトリ write 関数と名前置換（$id$/$cell$/$ct$ 等17種）。リクワイア（require）によるセルタイプ全セルへの結合定義。"
---

# CDL セルタイプ記述 — 詳細リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_celltype.rst`

## 基本構文

```tecs-cdl
[singleton]
celltype tCelltype {
  entry sSignature eEntry;   // 受け口
  call  sSignature cCall;    // 呼び口
  attr {
    int16_t len = 256;       // 初期値あり
    char   *bufName;         // 初期値なし
  };
  var {
    [size_is( len )]
       int8_t *buf;
    int16_t  rdPoint;
  };
};
```

慣習: セルタイプ名は `t`、受け口名は `e`、呼び口名は `c` で始める。

## セルタイプ指定子

| 指定子 | 意味 |
|--------|------|
| `active` | アクティブセルタイプ（受け口を呼ばれなくても動作）。タスク・ハンドラを含む |
| `singleton` | システム中にセルが1つだけ（ノード/リンク単位で最大1つ）|
| `idx_is_id` | 実行時識別に整数値を使用（デフォルトはポインタ）。有効性検査が行われる |
| `generate(Plugin, "opt")` | セルタイププラグインの適用。ファクトリで実現できない特殊コード生成に使用 |

## 呼び口指定子

| 指定子 | 意味 |
|--------|------|
| `optional` | 未結合を許可。呼び前に結合有無検査が必要 |
| `omit` | 出力コードに呼び口情報を含めない。セルタイププラグインが参照することを想定 |

## 受け口指定子

| 指定子 | 意味 |
|--------|------|
| `allocator(...)` | リレーアロケータの指定 |
| `inline` | 受け口関数をインライン関数として実装 |
| `固定結合 <=` | セルタイプの受け口に呼び元セルを固定的に指定 |

## 属性指定子

| 指定子 | 意味 |
|--------|------|
| `choice={"0","1","2"}` | 取りうる値の列挙（GUI 用、tecsgen は検査しない）|
| `omit` | CB に出力しない（ファクトリ/プラグインのみ参照する場合）|
| `size_is(式)` | ポインタ型の配列サイズを指定。定数式または属性を含む式 |

## ファクトリ (factory / FACTORY)

```tecs-cdl
factory {           // セルごとに適用
    write("tecsgen.cfg",
          "CRE_FLG(FLGID_$id$, { %s, 0 });",
          attribute);
};
FACTORY {           // セルタイプに適用（1回のみ）
    write("$ct$_factory.h", "#include \"kernel_cfg.h\"");
};
```

### 名前置換一覧

| 置換文字列 | 置換内容 |
|-----------|---------|
| `$id$` | セルタイプ名_セル名 |
| `$cell$` | セル名 |
| `$cell_global$` | セルのグローバル名 |
| `$cb$` | セルの CB の C 言語名 |
| `$cbp$` | セルの CB へのポインタ（CB未生成なら NULL）|
| `$cb_proto$` | セルの CB の C 言語名（プロトタイプ宣言用）|
| `$ct$` | セルタイプ名 |
| `$ct_global$` | セルタイプのグローバル名 |
| `$idx$` | idx_is_id なら整数、さもなくば CB ポインタ |
| `$ID$` | セルの ID（idx_is_id なら IDX に一致）|
| `$$` | `$` リテラル |

## リクワイア (require)

```tecs-cdl
[active]
celltype tRequire {
    require Kernel.eSc;             // セル指定
    require tKernel.eSc;            // セルタイプ指定（シングルトン限定）
    require cReqCall = Kernel.eSc;  // 呼び口名あり
};
```

- セルタイプに属するすべてのセルを特定セル/受け口に結合する
- セルタイプ指定の場合、そのセルタイプはシングルトンでなければならない
