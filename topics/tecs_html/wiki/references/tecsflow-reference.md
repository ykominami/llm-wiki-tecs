---
title: "tecsflow コマンドリファレンス"
summary: "TECS 呼出しフロー解析器 tecsflow の完全リファレンス。アクティブセル起点の関数呼出しフロー解析・Makefile統合手順・出力形式。"
tags: [tecs, tecsflow, cli, reference, call-flow, analysis]
category: reference
created: 2026-06-13
updated: 2026-06-13
sources:
  - raw/articles/2026-06-12-tecsflow-ref.md
  - raw/articles/2026-06-12-cmd-ref.md
volatility: stable
---

# tecsflow コマンドリファレンス

## 名前

`tecsflow` — TECS 呼出しフロー解析器

アクティブなセルタイプに属するセルの呼び口関数を起点として、関数単位の呼出しフローを解析するツール。tecsgen V1.7.0 以降で使用可能。

## 使用方法

```
tecsflow [-g gen_dir]
```

## 説明

タスク・ハンドラの呼び口関数について、以下を再帰的に出力します:

1. 呼び口関数の結合先の受け口関数
2. その受け口関数から呼び出される呼び口関数とその結合先（再帰）
3. その受け口関数から呼び出される非呼び口関数（TECS 外関数）

**入力ファイル:**
- `tecsgen.rbdmp` — tecsgen 実行で自動生成（V1.7.0 以降）
- `tcflow.rbdmp` — C 言語フロー解析ツール `tcflow` の実行で生成

## オプション

| オプション | 説明 |
|-----------|------|
| `-g dir` / `--gen=dir` | インタフェースコード生成ディレクトリを指定（デフォルト: `./gen`） |

## Makefile 統合

```makefile
TECS_TARGET = tecs
# GEN_DIR = gen  # 未定義の場合

tecsflow: $(GEN_DIR)/tecsgen.rbdmp tcflow
	tecsflow -g $(GEN_DIR)

tecsflow_u: $(GEN_DIR)/tecsgen.rbdmp tcflow
	tecsflow -g $(GEN_DIR) -U

$(GEN_DIR)/tecsgen.rbdmp: $(TECS_TARGET)

tcflow: $(TECS_TARGET)
	make tcflow_exec

tcflow_exec: $(GEN_DIR)/tcflow.rbdmp
$(GEN_DIR)/tcflow.rbdmp: $(CELLTYPE_SRCS) $(PLUGIN_CELLTYPE_SRCS)
	tcflow -g $(GEN_DIR) -c $(CC) -E -DTECSFLOW $(CFLAGS) -I ./ $^
```

実行: `make tecsflow`（tecsgen が未実行の場合は自動実行）

> **注意**: `tcflow` は gcc 拡張機能への対応が不完全。文法エラーが発生しても `tcflow.rbdmp` は生成されるが、エラー箇所以降がスキップされる可能性あり。`-DTECSGEN` を追加すると改善する場合がある。

## 出力形式

出力は 3 パートで構成されます。

### (1) アクティブセルを起点とするフロー

```
[active cell] ::AVR_CyclicAVR (../../tecs_lib/.../target_lib_inst.cdl 46)
  ciBody.main => AVR_AVRBody.eiCyclicBody.main (gen/tmp_tAVRBody.c 482)
    nxt_avr_updateBody: printed
```

- `[active cell]` 行: アクティブセル
- 次行: `(呼び口).(呼び口関数) => (呼び先セル).(受け口).(受け口関数)` 形式
- 既出力の C 言語関数は `printed` と表示

### (2) 未使用の受け口関数を起点とするフロー

```
--- unreferenced entry functions ---
[unreferenced entry function] ::ASPKernel.eKernel.sleep (.../tKernel_inline.h 56)
  slp_tsk: [Function Out of TECS, not defined]
```

### (3) 未使用の非受け口関数を起点とするフロー

```
--- unreferenced C functions ---
[Function Out of TECS, unreferenced] at91sam7s_putc (.../at91sam7s.h 667)
  Calling Function:
    sil_rew_mem (.../at91sam7s.h 667)
    sil_wrw_mem: printed
```

## See Also

- [[tecsgen-reference|tecsgen コマンドリファレンス]] ([tecsgen-reference](tecsgen-reference.md)) — `tecsgen.rbdmp` を生成するジェネレータ
- [[tecsmerge-reference|tecsmerge コマンドリファレンス]] ([tecsmerge-reference](tecsmerge-reference.md)) — テンプレートマージャー
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECSコンポーネントシステム全体像
