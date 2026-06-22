---
title: "TECS アロケータ — send/receive 引数のメモリ管理"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\IMPref_allocator.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, implementation, allocator, send, receive, relay-allocator, memory-management]
summary: "シグニチャ引数の send/receive 指定子によるアロケータ機構。send は呼び元でアロケート・呼び先でデアロケート、receive は逆。アロケータ呼び口名は (呼び口/受け口名)_(関数名)_(引数名) で自動生成。セルの CDL で [allocator(eS.snd.buf=alloc.eA)] と受け口側で指定、呼び口側は不要。リレーアロケータは celltype の entry 側で allocator 指定子を使って call 側へ転送。"
---

# TECS アロケータ — send/receive 引数のメモリ管理

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\IMPref_allocator.rst`

## 概要

シグニチャ関数の引数に `send` または `receive` を指定すると、アロケータ経由でメモリ領域が渡される。

| 指定子 | アロケート | デアロケート |
|--------|-----------|------------|
| `send` | 呼び元 | 呼び先 |
| `receive` | 呼び先 | 呼び元 |

## アロケータ呼び口名の命名規則

```
(呼び口名または受け口名) + '_' + (関数名) + '_' + (引数名)
```

CDL には明示的に書かない — tecsgen が自動生成する。

## CDL 記述例

```tecs-cdl
signature sSendRecv {
    ER snd( [send(sAlloc),size_is(sz)]int8_t *buf, [in]int32_t sz );
    ER rcv( [receive(sAlloc),size_is(*sz)]int8_t **buf, [out]int32_t *sz );
};

// 受け口側のセルで allocator を指定
[allocator(eS.snd.buf=alloc.eA, eS.rcv.buf=alloc.eA)]
cell tTestComponent comp{};

// 呼び口側のセルは allocator 指定不要
cell tTestClient cl {
    cS = comp.eS;
};
```

## 生成されるアロケータ呼び口関数

```c
// 呼び口 cS の snd 関数 buf 引数
ER cS_snd_buf_alloc( int32_t size, void** p );
ER cS_snd_buf_dealloc( const void* p );
// 呼び口 cS の rcv 関数 buf 引数
ER cS_rcv_buf_alloc( int32_t size, void** p );
ER cS_rcv_buf_dealloc( const void* p );
// 呼び口配列の場合は subscript が第1引数に追加される
ER cA_snd_buf_alloc( subscript, int32_t size, void** p );
```

## リレーアロケータ

スルーコンポーネントが受け口から呼び口へアロケータを転送するパターン。

```tecs-cdl
celltype tThroughComponent {
    [allocator(
        snd.buf <= cSR.snd.buf,   // 受け口 → 呼び口へリレー
        rcv.buf <= cSR.rcv.buf
    )]
    entry  sSendRecv eS;
    call   sSendRecv cSR;
};
```

セル定義側では allocator 指定不要（`<=` は受け口 allocator から呼び口 allocator へ転送を意味する）。
