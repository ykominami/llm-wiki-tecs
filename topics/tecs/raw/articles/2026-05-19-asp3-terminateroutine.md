---
title: "ASP3+TECS tTerminateRoutine セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\terminateroutine.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, terminate-routine, tterminateroutine, sterminateroutine, celltype, service-call, kernel-object]
summary: "TOPPERS/ASP3 のカーネル終了時に実行される終了処理ルーチンを TECS コンポーネントとして扱う tTerminateRoutine セルタイプ。内部的に優先度データキュー(CRE_PDQ)を使用。属性: id/attribute(TA_NULL/TA_TPRI)/count/maxDataPriority/pdqmb。受け口: eTerminateRoutine(タスクコンテキスト)/eiTerminateRoutine(非タスクコンテキスト)。sTerminateRoutine シグニチャ: send/sendPolling/sendTimeout/receive/receivePolling/receiveTimeout/initialize/refer（snd_pdq/rcv_pdq等のラッパー）。"
---

# ASP3+TECS tTerminateRoutine セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\terminateroutine.rst`

## 概要

カーネル終了時（`ext_ker()` 呼び出し後）に実行される終了処理ルーチン。内部的に優先度データキュー (CRE_PDQ) を利用して実装されている。

## 使用例

```tecs-cdl
celltype tMyCellType {
    call sTerminateRoutine cTerminateRoutine;
};
cell tMyCellType MyCell {
    cTerminateRoutine = MyTerminateRoutine.eTerminateRoutine;
};
cell tTerminateRoutine MyTerminateRoutine {
    attribute = C_EXP("TA_NULL");
    count = 1;
    maxDataPriority = C_EXP("TMAX_DPRI");
    pdqmb = C_EXP("NULL");
};
```

```c
// 送信
intptr_t data;
PRI dataPriority;
cTerminateRoutine_send(data, dataPriority);

// 受信
intptr_t *p_data;
PRI *p_dataPriority;
cTerminateRoutine_receive(p_data, p_dataPriority);
```

## tTerminateRoutine セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("PDQID_$id$")` — ID（省略可） |
| `attribute` | attr | `TA_NULL`（デフォルト）/`TA_TPRI`（送信待ち行列を優先度順） |
| `count` | attr | 容量（デフォルト 1） |
| `maxDataPriority` | attr | 送信できるデータ優先度の最大値 |
| `pdqmb` | attr | 管理領域先頭番地（デフォルト NULL = 自動確保） |
| `eTerminateRoutine` | entry | 制御・状態参照（sTerminateRoutine、タスクコンテキスト） |
| `eiTerminateRoutine` | entry | 制御（siTerminateRoutine、非タスクコンテキスト） |

## sTerminateRoutine シグニチャ（優先度データキューのラッパー）

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `send(data, dataPriority)` | `snd_pdq` | データ送信 |
| `sendPolling(data, dataPriority)` | `psnd_pdq` | データ送信（ポーリング） |
| `sendTimeout(data, dataPriority, timeout)` | `tsnd_pdq` | データ送信（タイムアウト付き） |
| `receive(p_data, p_dataPriority)` | `rcv_pdq` | データ受信 |
| `receivePolling(p_data, p_dataPriority)` | `prcv_pdq` | データ受信（ポーリング） |
| `receiveTimeout(p_data, p_dataPriority, timeout)` | `trcv_pdq` | データ受信（タイムアウト付き） |
| `initialize()` | `ini_pdq` | 再初期化 |
| `refer(pk_terminateRoutineStatus)` | `ref_pdq` | 状態参照 |

siTerminateRoutine（非タスクコンテキスト）: `sendPolling` のみ。

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_PDQ( %s, { %s, %s, %s, %s} );",
         id, attribute, count, maxDataPriority, pdqmb);
};
// 例: CRE_PDQ( PDQID_tTerminateRoutine_MyTerminateRoutine, { TA_NULL, 1, TMAX_DPRI, NULL });
```
