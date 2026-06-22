---
title: "TECS ファクトリ実装 — コンフィギュレーションファイル生成"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_factory.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, factory, celltype, configuration, asp3, tecsgen-cfg, kernel-cfg]
summary: "TECS ファクトリの主要ユースケース。factory{} でセルごとに tecsgen.cfg へ TOPPERS/ASP カーネル静的 API を出力。FACTORY{} でセルタイプ単位に factory.h を出力（kernel_cfg.h のインクルード等）。write() 第一引数にファイル名、第二引数に printf フォーマット、第三引数以降に属性名を指定。複雑なコード生成が必要な場合はセルタイププラグインを使う。"
---

# TECS ファクトリ実装 — コンフィギュレーションファイル生成

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_factory.rst`

## コンフィギュレーションファイル生成

**主目的**: `tecsgen.cfg` に TOPPERS/ASP 系カーネルの静的 API を生成する。

```tecs-cdl
celltype tTask {
  attr {
          ID      id = C_EXP( "TASKID_$id$" );
          VP_INT  exinf;
    [omit]ATR     tskatr;
    [omit]PRI     itskpri;
    [omit]SIZE    stksize = 4096;
  };

  factory {
    write( "tecsgen.cfg",
           "CRE_TSK(%s,{%s,&$id$_CB,tTask_start_task,%s,%s,NULL});",
           id, tskatr, itskpri, stksize );
  };
};
```

- セルが生成されるたびに `tecsgen.cfg` へ出力される
- 判断・繰り返しが必要な場合はセルタイププラグインを使う

## ファクトリヘッダ生成

**ファイル名**: `CELLTYPENAME_factory.h`

セルタイプコードにインクルードされるヘッダ。`C_EXP` で与えられた初期値のマクロ定義を含められる。

```tecs-cdl
celltype tCelltype {
  FACTORY {                                      // 大文字 = セルタイプ単位（1回のみ）
    write( "$ct$_factory.h", "#include \"kernel_cfg.h\"" );
  };
};
```

`factory {}` (小文字) = セルごとに実行、`FACTORY {}` (大文字) = セルタイプに対して1回のみ実行。
