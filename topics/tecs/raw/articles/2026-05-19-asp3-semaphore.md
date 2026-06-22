---
title: "ASP3+TECS tSemaphore セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\semaphore.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, semaphore, tsemaphore, ssemaphore, celltype, service-call, kernel-object]
summary: "TOPPERS/ASP3 のセマフォを TECS コンポーネントとして扱う tSemaphore セルタイプ。属性: id/attribute(TA_NULL/TA_TPRI)/count(初期資源数)/max(最大資源数=1)。受け口: eSemaphore(タスクコンテキスト)/eiSemaphore(非タスクコンテキスト)。sSemaphore シグニチャ: signal/wait/waitPolling/waitTimeout/initialize/refer。ファクトリで CRE_SEM を tecsgen.cfg に生成。"
---

# ASP3+TECS tSemaphore セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\semaphore.rst`

## 使用例

```tecs-cdl
celltype tMyCellType {
    call sSemaphore cSemaphore;
};
cell tMyCellType MyCell {
    cSemaphore = MySemaphore.eSemaphore;
};
cell tSemaphore MySemaphore {
    attribute = C_EXP("TA_NULL");
    count = 0;
    max = 1;
};
```

```c
// 資源返却
cSemaphore_signal();
// 資源獲得（タイムアウト付き）
cSemaphore_waitTimeout(1000);
```

## tSemaphore セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("SEMID_$id$")` — セマフォ ID（省略可） |
| `attribute` | attr | `TA_NULL`/`TA_TPRI`（省略可） |
| `count` | attr | 初期資源数 |
| `max` | attr | 最大資源数（デフォルト 1） |
| `eSemaphore` | entry | 制御・状態参照（タスクコンテキスト） |
| `eiSemaphore` | entry | 制御（非タスクコンテキスト） |

## sSemaphore シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `signal()` | `sig_sem` | 資源返却 |
| `wait()` | `wai_sem` | 資源獲得（待ち） |
| `waitPolling()` | `pol_sem` | 資源獲得（ポーリング） |
| `waitTimeout(timeout)` | `twai_sem` | 資源獲得（タイムアウト付き） |
| `initialize()` | `ini_sem` | 再初期化（初期資源数に戻す） |
| `refer(pk_semaphoreStatus)` | `ref_sem` | 状態参照 |

siSemaphore（非タスクコンテキスト）: `signal` のみ。

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_SEM(%s, { %s, %s, %s });", id, attribute, count, max);
};
```
