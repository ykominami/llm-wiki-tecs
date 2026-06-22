---
title: "CDL シグニチャ記述例"
category: references
tags: [tecs, cdl, signature, example, syntax, oneway, callback, allocator, asp3, motor]
summary: "TECS CDL シグニチャの完全構文例集。基本形・oneway・size_is/string・send/receive・nullable・callback・context 指定子・ASP3実例（sTask/sSemaphore）・シグニチャとセルタイプ・セルの組み合わせスニペットを網羅。"
confidence: high
volatility: cold
verified: 2026-06-08
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/articles/2026-06-08-cdl-signature-examples.md
---

# CDL シグニチャ記述例

CDL（Component Description Language）のシグニチャ構文の完全な記述例集。構文の概念定義は [[cdl-language]] を参照。

## 基本形

```cdl
signature sMotor {
    ER  rotateForward( [in] int32_t speed );
    ER  rotateBackward( [in] int32_t speed );
    ER  stop( void );
    ER  getStatus( [out] int32_t *p_speed, [out] bool_t *p_isRunning );
};
```

## oneway（非同期呼び出し）

`[oneway]` を指定した関数は戻り値を持てない（`void` 必須）。

```cdl
signature sLogger {
    [oneway] void  log( [in,string] const char_t *message );
    ER  flush( void );
};
```

## ポインタ修飾指定子

```cdl
signature sBuffer {
    ER  write( [in,size_is(len)] const uint8_t *data, [in] uint32_t len );
    ER  read(  [out,size_is(len)] uint8_t *buf, [in] uint32_t len, [out] uint32_t *p_readLen );
    ER  readString( [out,string] char_t *buf, [in] uint32_t maxLen );
};
```

## send/receive（アロケータ渡し）

`send`/`receive` を使うシグニチャには、アロケータシグニチャ（`alloc`/`dealloc` を持つ）が必要。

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

## nullable

NULL ポインタ渡しを許可する場合に指定。

```cdl
signature sConfig {
    ER  getParam( [in] uint32_t id, [out,nullable] int32_t *p_value );
};
```

## callback シグニチャ

`[callback]` 指定子により、受け口→呼び口への逆方向結合が可能になる。

```cdl
[callback] signature siEventHandler {
    void  onDataReady( [in] uint32_t dataSize );
    void  onError( [in] int32_t errorCode );
};
```

## context 指定子

実行コンテキストを示す設計ドキュメント用の指定。`si` 接頭文字と組み合わせる。

```cdl
[context("non-task")] signature siISRService {
    ER  notifyFromISR( [in] uint32_t event );
};
```

## ASP3 実例 — sTask / sSemaphore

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

## シグニチャ・セルタイプ・セルの組み合わせ（完全スニペット）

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

## See Also

- [[cdl-language]] ([CDL 言語](../concepts/cdl-language.md)) — シグニチャの概念定義・指定子・パラメータ方向
- [[cdl-naming-conventions]] ([命名規則](cdl-naming-conventions.md)) — s/si/sn 接頭文字規則
- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](../topics/asp3-kernel-objects.md)) — sTask/sSemaphore 等の完全シグニチャ定義
