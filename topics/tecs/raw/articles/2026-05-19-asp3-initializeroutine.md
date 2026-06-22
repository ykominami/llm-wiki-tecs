---
title: "ASP3+TECS tInitializeRoutine セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\initializeroutine.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, initialize-routine, tinitializeroutine, sinitializeroutinebody, celltype, service-call, kernel-object]
summary: "TOPPERS/ASP3 のカーネル動作開始直前に実行される初期化ルーチンを TECS コンポーネントとして扱う tInitializeRoutine セルタイプ。内部的に優先度データキュー(CRE_PDQ)を使用。受け口: eInitializeRoutine(sInitializeRoutineBody)。シグニチャ: send/sendPolling/sendTimeout/receive/receivePolling/receiveTimeout/initialize/refer（snd_pdq/rcv_pdq等のラッパー）。"
---

# ASP3+TECS tInitializeRoutine セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\initializeroutine.rst`

## 概要

カーネル動作開始直前（`sta_ker()` 呼び出し前）に実行される初期化ルーチン。内部的に優先度データキュー (CRE_PDQ) を利用して実装されている。

## tInitializeRoutine セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("PDQID_$id$")` — ID（省略可） |
| `attribute` | attr | `TA_NULL`/`TA_TPRI` |
| `count` | attr | 容量（デフォルト 1） |
| `maxDataPriority` | attr | 送信できるデータ優先度の最大値 |
| `pdqmb` | attr | 管理領域先頭番地（デフォルト NULL） |
| `eInitializeRoutine` | entry | 初期化ルーチン本体（sInitializeRoutineBody、タスクコンテキスト） |

## sInitializeRoutineBody シグニチャ（優先度データキューのラッパー）

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `send(data, dataPriority)` | `snd_pdq` | データ送信 |
| `sendPolling(data, dataPriority)` | `psnd_pdq` | データ送信（ポーリング） |
| `sendTimeout(data, dataPriority, timeout)` | `tsnd_pdq` | データ送信（タイムアウト付き） |
| `receive(p_data, p_dataPriority)` | `rcv_pdq` | データ受信 |
| `receivePolling(...)` | `prcv_pdq` | データ受信（ポーリング） |
| `receiveTimeout(..., timeout)` | `trcv_pdq` | データ受信（タイムアウト付き） |
| `initialize()` | `ini_pdq` | 再初期化 |
| `refer(pk_initializeRoutineStatus)` | `ref_pdq` | 状態参照 |

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_PDQ( %s, { %s, %s, %s, %s} );",
         id, attribute, count, maxDataPriority, pdqmb);
};
// 例: CRE_PDQ( PDQID_tInitializeRoutine_MyInit, { TA_NULL, 1, TMAX_DPRI, NULL });
```
