---
title: "TECS SPC リファレンス（動的結合・呼出し制限）"
summary: "TECS V1.4.0で追加された動的結合（dynamic call port）とディスクリプタ型、呼出し制限（restrict）の仕様リファレンス。"
tags: [tecs, cdl, dynamic-join, descriptor, restrict, access-control, spc]
category: topic
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# TECS SPC リファレンス（動的結合・呼出し制限）

TECS V1.4.0 (2016年11月) で追加された拡張機能のリファレンス。Chapter 3「TECS V1.4.0 の新機能」より。

## 動的結合 (Dynamic Join)

### 概要

**動的結合**は、実行時に呼び口の結合先を動的に変更する機能です。セルの生成は静的に行われ、**結合のみ**を動的に変更します。（`tecsspc-dynamic` 参照）

### 用語

| 用語 | 説明 |
|------|------|
| **動的呼び口** | `[dynamic]` 指定子を持つ呼び口。ディスクリプタ設定関数で結合先を変更可能。 |
| **ディスクリプタ参照呼び口** | `[ref_desc]` 指定子を持つ呼び口。結合先受け口のディスクリプタを取得可能。 |
| **ディスクリプタ型** | 受け口の型 `Descriptor(sSignature)`。動的結合で使用する受け口の実体。 |

### ディスクリプタ型の記述

```cdl
Descriptor( sSignature )   // sSignature のディスクリプタ型
```

- **使用できる場所**: 関数の引数の型のみ（属性・内部変数・定数には使用不可）
- セルタイプコード内では `typedef` 型として使用可能
- シグニチャを自己参照するディスクリプタは不可

### コンポーネント記述例

```cdl
// ディスクリプタを出力するシグニチャ
signature sGetDescriptor {
    ER getDescriptor([out] Descriptor(sSignature) *pDesc);
};

// 動的呼び口を持つセルタイプ
celltype tDynamicUser {
    [dynamic]   call sSignature cCallDynamic;   // 動的呼び口
    [ref_desc]  call sSignature cCallRefDesc;   // ディスクリプタ参照呼び口
    call sGetDescriptor cGetDescriptor;
};
```

### セルタイプコードでの使用

```c
// ディスクリプタ取得
Descriptor(sSignature) desc;
cGetDescriptor_getDescriptor(&desc);

// 動的呼び口への設定後に呼び出し
cCallDynamic_doSomething();
```

---

## 呼出し制限 (restrict)

### 概要

**呼出し制限 (restrict)** は、受け口関数への結合をリージョン単位で制御するアクセス制御機能です。（`tecsspc-restrict` 参照）

ドメインプラグインにより生成されたセルが動的な検査を行います。保護機能を備えたOS（TOPPERS/HRP3等）での使用を想定。

### 文法

```cdl
// 受け口全体を指定
[restrict(eEntry={rRegion1, rRegion2})]
cell tCelltype Cell {
    attribute = 1;
};

// 受け口関数を個別に指定
[restrict(eEntry.func1={rRegion3})]
cell tCelltype Cell { /* ... */ };
```

### 動作規則

- `{rRegion1, rRegion2}` に列挙したリージョン（またはその子リージョン）に属するセルのみ、指定した受け口（関数）を呼び出し可能
- リージョン間アクセス制限も同時に適用（両方が許可で初めて呼び出し可能）
- 同じドメイン内のリージョンを指定した場合は警告（無視）

---

## See Also

- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](cdl-reference.md)) — 呼び口・受け口の基本文法
- [[tcd-reference|TCDリファレンス]] ([TCDリファレンス](tcd-reference.md)) — 動的結合のコンポーネント図表現
- [[tecs-overview|TECS概要]] ([TECS概要](../concepts/tecs-overview.md)) — TECS全体概要
