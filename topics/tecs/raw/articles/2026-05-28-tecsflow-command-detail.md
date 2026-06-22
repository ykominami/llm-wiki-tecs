---
title: "tecsflow コマンド詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\tecsflow.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, tecsflow, cli, flow-analysis, reference]
summary: "tecsflow（TECS 呼出しフロー解析器）のコマンドリファレンス。アクティブセルの呼び口関数を起点に関数呼出しフローを再帰的に解析・出力する。tecsgen.rbdmp と tcflow.rbdmp を入力とし、Makefile 記述例・出力例（アクティブセル起点・未使用受け口関数・未使用非受け口関数の3パート）を含む。"
---

# tecsflow コマンド詳細リファレンス

## 使用方法

```
tecsflow [-g gen_dir]
```

## 説明

TECS フロー解析ツール。アクティブなセルタイプに属するセルの呼び口関数を起点とする関数単位の呼出しフローを解析。

- 呼び口関数の結合先受け口関数を再帰的に出力（TECS 内）
- 受け口関数から呼び出される非受け口関数（TECS 外）も再帰的に出力

**入力**: `tecsgen.rbdmp`（tecsgen が自動生成、V1.7.0 以降）と `tcflow.rbdmp`（tcflow 実行で生成）

## オプション

| オプション | 説明 |
|---|---|
| `-g, --gen=dir` | gen ディレクトリ指定（デフォルト: `./gen/`）|

## Makefile 記述例

```makefile
TECS_TARGET = tecs
GEN_DIR     = gen
tecsflow : $(GEN_DIR)/tecsgen.rbdmp tcflow
	tecsflow -g $(GEN_DIR)

$(GEN_DIR)/tecsgen.rbdmp : $(TECS_TARGET)

tcflow : $(TECS_TARGET)
	make tcflow_exec

$(GEN_DIR)/tcflow.rbdmp : $(CELLTYPE_SRCS) $(PLUGIN_CELLTYPE_SRCS)
	tcflow -g $(GEN_DIR) -c '$(CC) -E -DTECSFLOW $(CFLAGS) -I ./' $^
```

## 出力形式（3パート）

### (1) アクティブセルを起点とするフロー

```
[active cell] ::AVR_CyclicAVR (path 46)
    ciBody.main => AVR_AVRBody.eiCyclicBody.main (gen/tmp_tAVRBody.c 482)
          nxt_avr_updateBody: printed
```

形式: `(呼び口).(関数) => (呼び先セル).(受け口).(関数)`

### (2) 未使用受け口関数を起点とするフロー

```
--- unreferenced entry functions ---
[unreferenced entry function] ::ASPKernel.eKernel.sleep (path 56)
    slp_tsk: [Function Out of TECS, not defined]
```

### (3) 未使用非受け口関数を起点とするフロー

```
--- unreferenced C functions ---
[Function Out of TECS, unreferenced] at91sam7s_putc (path 667)
  Calling Function:
    sil_rew_mem (path 667)
    sil_wrw_mem : printed
```

## 注意

tcflow は gcc 拡張機能への対応が不十分なため、文法エラーが発生しても `tcflow.rbdmp` は生成される。エラー発生ファイルの一部がスキップされ、関数が未定義として扱われる可能性あり。`-DTECSGEN` を追加すると改善する場合がある。
