---
title: "ASP3+TECS tPriorityDataqueue セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\prioritydataqueue.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, priority-dataqueue, tprioritydataqueue, sprioritydataqueue, celltype, service-call, kernel-object]
summary: "TOPPERS/ASP3 の優先度データキュー（1ワード優先度順）を TECS コンポーネントとして扱う tPriorityDataqueue セルタイプ。属性: id/attribute(TA_NULL/TA_TPRI)/count/maxDataPriority/pdqmb。受け口: ePriorityDataqueue(タスクコンテキスト)/eiPriorityDataqueue(非タスクコンテキスト)。sPriorityDataqueue シグニチャ: send/sendPolling/sendTimeout/receive/receivePolling/receiveTimeout/initialize/refer。ファクトリで CRE_PDQ を tecsgen.cfg に生成。"
---

# ASP3+TECS tPriorityDataqueue セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\prioritydataqueue.rst`

## 概要

1ワードのデータを優先度順で送受信するための同期・通信オブジェクト。tDataqueue が FIFO であるのに対し、こちらは送信時にデータ優先度（`dataPriority`）を指定し、高優先度のデータが先に受信される。

## tPriorityDataqueue セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("PDQID_$id$")` — キュー ID（省略可） |
| `attribute` | attr | `TA_NULL`（FIFO）/`TA_TPRI`（優先度順待ち） |
| `count` | attr | 格納できるデータ数（デフォルト 1） |
| `maxDataPriority` | attr | 送信できるデータ優先度の最大値 |
| `pdqmb` | attr | 管理領域先頭番地（デフォルト NULL = 自動確保） |
| `ePriorityDataqueue` | entry | 制御・状態参照（タスクコンテキスト） |
| `eiPriorityDataqueue` | entry | 制御（非タスクコンテキスト） |

## sPriorityDataqueue シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `send(data, dataPriority)` | `snd_pdq` | データ送信 |
| `sendPolling(data, dataPriority)` | `psnd_pdq` | データ送信（ポーリング） |
| `sendTimeout(data, dataPriority, timeout)` | `tsnd_pdq` | データ送信（タイムアウト付き） |
| `receive(p_data, p_dataPriority)` | `rcv_pdq` | データ受信 |
| `receivePolling(p_data, p_dataPriority)` | `prcv_pdq` | データ受信（ポーリング） |
| `receiveTimeout(p_data, p_dataPriority, timeout)` | `trcv_pdq` | データ受信（タイムアウト付き） |
| `initialize()` | `ini_pdq` | 再初期化 |
| `refer(pk_priorityDataqueueStatus)` | `ref_pdq` | 状態参照 |

siPriorityDataqueue（非タスクコンテキスト）: `sendPolling` のみ。

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_PDQ( %s, { %s, %s, %s, %s} );",
          id, attribute, count, maxDataPriority, pdqmb);
};
// 例: CRE_PDQ( PDQID_tPriorityDataqueue_MyPDQ, { TA_NULL, 10, TMAX_DPRI, NULL });
```
