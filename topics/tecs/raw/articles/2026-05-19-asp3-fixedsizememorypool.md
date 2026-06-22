---
title: "ASP3+TECS tFixedSizeMemoryPool セルタイプリファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\asp3\\fixedsizememorypool.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, asp3, fixed-size-memory-pool, tfixedsizememorypool, celltype, service-call, memory-management]
summary: "TOPPERS/ASP3 の固定長メモリプールを TECS コンポーネントとして扱う tFixedSizeMemoryPool セルタイプ。属性: id/attribute(TA_NULL/TA_TPRI)/blockCount/blockSize/mpf/mpfmb。受け口: eFixedSizeMemoryPool(タスクコンテキスト)/eiFixedSizeMemoryPool(非タスクコンテキスト)。sFixedSizeMemoryPool シグニチャ: get/getPolling/getTimeout/release/initialize/refer。ファクトリで CRE_MPF を tecsgen.cfg に生成。"
---

# ASP3+TECS tFixedSizeMemoryPool セルタイプリファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\asp3\fixedsizememorypool.rst`

## 使用例

```tecs-cdl
celltype tMyCellType {
    call sFixedSizeMemoryPool cFixedSizeMemoryPool;
};
cell tMyCellType MyCell {
    cFixedSizeMemoryPool = MyPool.eFixedSizeMemoryPool;
};
cell tFixedSizeMemoryPool MyPool {
    attribute = C_EXP("TA_NULL");
    blockCount = 10;
    blockSize  = 64;
    mpf   = C_EXP("NULL");
    mpfmb = C_EXP("NULL");
};
```

```c
// メモリブロック獲得
void *block;
cFixedSizeMemoryPool_get(&block);

// メモリブロック返却
cFixedSizeMemoryPool_release(block);
```

## tFixedSizeMemoryPool セルタイプ

| 要素 | 種類 | 説明 |
|------|------|------|
| `id` | attr | `C_EXP("MPFID_$id$")` — プール ID（省略可） |
| `attribute` | attr | `TA_NULL`/`TA_TPRI` |
| `blockCount` | attr | 格納できるブロック数 |
| `blockSize` | attr | ブロックサイズ（バイト） |
| `mpf` | attr | 固定長メモリブロック領域先頭番地（NULL = 自動） |
| `mpfmb` | attr | 管理領域先頭番地（NULL = 自動） |
| `eFixedSizeMemoryPool` | entry | 制御・状態参照（タスクコンテキスト） |
| `eiFixedSizeMemoryPool` | entry | 制御（非タスクコンテキスト） |

## sFixedSizeMemoryPool シグニチャ

| 関数 | サービスコール | 説明 |
|------|--------------|------|
| `get(p_block)` | `get_mpf` | ブロック獲得 |
| `getPolling(p_block)` | `pget_mpf` | ブロック獲得（ポーリング） |
| `getTimeout(p_block, timeout)` | `tget_mpf` | ブロック獲得（タイムアウト付き） |
| `release(block)` | `rls_mpf` | ブロック返却 |
| `initialize()` | `ini_mpf` | 再初期化 |
| `refer(pk_fixedSizeMemoryPoolStatus)` | `ref_mpf` | 状態参照 |

## ファクトリ

```tecs-cdl
factory {
    write("tecsgen.cfg", "CRE_MPF( %s, {%s, %s, %s, %s, %s} );",
          id, attribute, blockCount, blockSize, mpf, mpfmb);
};
```
