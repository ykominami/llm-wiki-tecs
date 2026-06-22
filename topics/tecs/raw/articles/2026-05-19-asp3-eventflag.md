---
title: "ASP3+TECS tEventflag セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\eventflag.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, eventflag, teventflag, seventflag, celltype, service-call, kernel-object]
summary: "TOPPERS/ASP3 のイベントフラグを TECS コンポーネントとして扱う tEventflag セルタイプ。属性: id/attribute(TA_NULL/TA_TPRI/TA_WMUL/TA_CLR)/flagPattern。受け口: eEventflag(タスクコンテキスト)/eiEventflag(非タスクコンテキスト)。sEventflag シグニチャ: set/clear/wait/waitPolling/waitTimeout/initialize/refer。ファクトリで CRE_FLG を tecsgen.cfg に生成。"
---

# ASP3+TECS tEventflag セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\eventflag.rst`

## 使用例

```tecs-cdl
celltype tMyCellType {
    call sEventflag cEventflag;
};
cell tMyCellType MyCell {
    cEventflag = MyEventflag.eEventflag;
};
cell tEventflag MyEventflag {
    attribute = C_EXP("TA_NULL");
    flagPattern = 0;
};
```

```c
// フラグのセット
FLGPTN setPattern = 0x01;
cEventflag_set(setPattern);

// タイムアウト付き待ち
FLGPTN result;
cEventflag_waitTimeout(0x01, TWF_ANDW, &result, 1000);
```

## tEventflag セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("FLGID_$id$")` — フラグ ID（省略可） |
| `attribute` | attr | `TA_NULL`/`TA_TPRI`/`TA_WMUL`/`TA_CLR`（省略可） |
| `flagPattern` | attr | 初期ビットパターン（FLGPTN） |
| `eEventflag` | entry | 制御・状態参照（タスクコンテキスト） |
| `eiEventflag` | entry | 制御（非タスクコンテキスト）|

## sEventflag シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `set(setPattern)` | `set_flg` | ビットセット（OR） |
| `clear(clearPattern)` | `clr_flg` | ビットクリア（反転マスク） |
| `wait(waitPattern, waitFlagMode, p_flagPattern)` | `wai_flg` | 待ち |
| `waitPolling(...)` | `pol_flg` | ポーリング待ち |
| `waitTimeout(..., timeout)` | `twai_flg` | タイムアウト付き待ち |
| `initialize()` | `ini_flg` | 再初期化 |
| `refer(pk_eventflagStatus)` | `ref_flg` | 状態参照 |

siEventflag（非タスクコンテキスト）: `set` のみ。

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_FLG(%s, { %s, %s});", id, attribute, flagPattern);
};
```
