---
title: "ASP3+TECS tDataqueue セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\dataqueue.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, dataqueue, tdataqueue, sdataqueue, celltype, service-call, kernel-object, fifo]
summary: "TOPPERS/ASP3 のデータキュー（1ワード FIFO）を TECS コンポーネントとして扱う tDataqueue セルタイプ。属性: id/attribute(TA_NULL/TA_TPRI)/dataCount(デフォルト1)/dataqueueManagementBuffer(デフォルトNULL)。受け口: eDataqueue(タスクコンテキスト)/eiDataqueue(非タスクコンテキスト)/eiNotificationHandler。sDataqueue シグニチャ: send/sendPolling/sendTimeout/sendForce/receive/receivePolling/receiveTimeout/initialize/refer。ファクトリで CRE_DTQ を tecsgen.cfg に生成。"
---

# ASP3+TECS tDataqueue セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\dataqueue.rst`

## 概要

1ワードのデータを FIFO 順で送受信するための同期・通信オブジェクト。大きいデータはポインタとして送受信する方法が一般的。

## tDataqueue セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("DTQID_$id$")` — キュー ID（省略可） |
| `attribute` | attr | `TA_NULL`（FIFO）/`TA_TPRI`（優先度順） |
| `dataCount` | attr | 格納できるデータ数（デフォルト 1） |
| `dataqueueManagementBuffer` | attr | 管理領域先頭番地（NULL = 自動確保） |
| `eDataqueue` | entry | 制御・状態参照（タスクコンテキスト） |
| `eiDataqueue` | entry | 制御（非タスクコンテキスト） |
| `eiNotificationHandler` | entry | タイムイベント通知（送信による通知）用 |

## sDataqueue シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `send(data)` | `snd_dtq` | データ送信 |
| `sendPolling(data)` | `psnd_dtq` | データ送信（ポーリング） |
| `sendTimeout(data, timeout)` | `tsnd_dtq` | データ送信（タイムアウト付き） |
| `sendForce(data)` | `fsnd_dtq` | データ強制送信 |
| `receive(p_data)` | `rcv_dtq` | データ受信 |
| `receivePolling(p_data)` | `prcv_dtq` | データ受信（ポーリング） |
| `receiveTimeout(p_data, timeout)` | `trcv_dtq` | データ受信（タイムアウト付き） |
| `initialize()` | `ini_dtq` | 再初期化 |
| `refer(pk_dataqueueStatus)` | `ref_dtq` | 状態参照 |

siDataqueue（非タスクコンテキスト）: `sendPolling`/`sendForce`。

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_DTQ(%s, { %s, %s, %s });",
          id, attribute, dataCount, dataqueueManagementBuffer);
};
// 例: CRE_DTQ(DTQID_tDataqueue_MyDataqueue, { TA_NULL, 1, NULL });
```
