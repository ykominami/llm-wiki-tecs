---
title: "CDL シグニチャ記述例（具体的な構文サンプル集）"
source: "MANUAL"
type: articles
ingested: 2026-06-08
tags: [tecs, cdl, signature, example, syntax, motor, allocator, callback, oneway, asp3]
summary: "TECS CDL のシグニチャ記述の完全な構文例集。基本形・oneway・ポインタ修飾・send/receive・nullable・callback・context 指定子・ASP3実例（sTask/sSemaphore）・シグニチャとセルタイプの組み合わせスニペットを網羅。"
---

# CDL シグニチャ記述例（具体的な構文サンプル集）

## 概要

TECSのCDL（Component Description Language）におけるシグニチャの完全な記述例をまとめる。シグニチャとは関数頭部の集合であり、コンポーネント間インタフェースを定義する。

## 基本的なシグニチャ記述例

```cdl
signature sMotor {
    ER  rotateForward( [in] int32_t speed );
    ER  rotateBackward( [in] int32_t speed );
    ER  stop( void );
    ER  getStatus( [out] int32_t *p_speed, [out] bool_t *p_isRunning );
};
```

## oneway（非同期）を含む例

```cdl
signature sLogger {
    [oneway] void  log( [in,string] const char_t *message );
    ER  flush( void );
};
```

## ポインタ修飾指定子を使った例

```cdl
signature sBuffer {
    ER  write( [in,size_is(len)] const uint8_t *data, [in] uint32_t len );
    ER  read(  [out,size_is(len)] uint8_t *buf, [in] uint32_t len, [out] uint32_t *p_readLen );
    ER  readString( [out,string] char_t *buf, [in] uint32_t maxLen );
};
```

## send/receive（アロケータ渡し）を含む例

```cdl
signature sAlloc {
    ER  alloc( [in] size_t size, [out] void **p_buf );
    ER  dealloc( [in] void *buf );
};

signature sPacketTransfer {
    ER  send(    [send(cAlloc),size_is(len)] uint8_t *packet, [in] uint32_t len );
    ER  receive( [receive(cAlloc),size_is(*p_len)] uint8_t **p_packet, [out] uint32_t *p_len );
};
```

## nullable を含む例

```cdl
signature sConfig {
    ER  getParam( [in] uint32_t id, [out,nullable] int32_t *p_value );
};
```

## callback シグニチャ

```cdl
[callback] signature siEventHandler {
    void  onDataReady( [in] uint32_t dataSize );
    void  onError( [in] int32_t errorCode );
};
```

## context 指定子を含む例

```cdl
[context("non-task")] signature siISRService {
    ER  notifyFromISR( [in] uint32_t event );
};
```

## 実際の TOPPERS/ASP3 シグニチャ例

```cdl
signature sTask {
    ER  activate( void );
    ER  terminate( void );
    ER  getTaskState( [out] STAT *p_tskstat );
    ER  changePriority( [in] PRI tskpri );
    ER  getPriority( [out] PRI *p_tskpri );
    ER  refer( [out] T_RTSK *pk_rtsk );
    ER  sleep( void );
    ER  sleepTimeout( [in] TMO tmout );
    ER  wakeup( void );
    ER  cancelWakeup( void );
    ER  releaseWait( void );
    ER  suspend( void );
    ER  resume( void );
};

signature sSemaphore {
    ER  signal( void );
    ER  wait( void );
    ER  waitPolling( void );
    ER  waitTimeout( [in] TMO tmout );
    ER  refer( [out] T_RSEM *pk_rsem );
};
```

## シグニチャとセルタイプの組み合わせ例（完全な CDL スニペット）

```cdl
/* シグニチャ定義 */
signature sMotor {
    ER  setSpeed( [in] int32_t speed );
    ER  getSpeed( [out] int32_t *p_speed );
    ER  stop( void );
};

/* シグニチャを利用するセルタイプ定義 */
celltype tMotorController {
    call    sMotor      cMotor;       /* 呼び口 */
    entry   sMotor      eMotor;       /* 受け口 */
    attr {
        int32_t  maxSpeed = 1000;
    };
    var {
        int32_t  currentSpeed;
    };
};

/* セルのインスタンス化と結合 */
cell tMotorController MotorCtrl {
    cMotor = HardwareMotor.eMotor;    /* 結合 */
    maxSpeed = 2000;                   /* 属性上書き */
};
```

## 命名規則のまとめ

| コンテキスト | 接頭文字 | 例 |
|---|---|---|
| タスクコンテキスト（通常） | `s` + 大文字 | `sMotor`, `sTask`, `sSemaphore` |
| 非タスクコンテキスト（割り込み等） | `si` + 大文字 | `siISR`, `siEventHandler` |
| カーネル外 | `sn` + 大文字 | `snInit`, `snShutdown` |

## 参考文献

- TECS CDL リファレンス（TECS仕様書 第3章）
- TOPPERS/ASP3+TECS カーネルオブジェクト定義（sTask/sSemaphore等の実例）
