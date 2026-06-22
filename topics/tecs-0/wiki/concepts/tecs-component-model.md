---
title: "TECSコンポーネントモデル"
slug: tecs-component-model
category: concepts
summary: "TECSの基本概念：セル・セルタイプ・シグニチャ・呼び口・受け口・結合・複合セル・リージョンの定義と相互関係。"
tags: [tecs, component-model, cell, celltype, signature, port, binding, composite, region, rpc]
confidence: high
volatility: cold
verified: 2026-05-18
created: 2026-05-18
updated: 2026-05-18
aliases: [TECSコンポーネントモデル, TECS component model]
sources: [raw/articles/2026-05-17-tecs-spec-chap2-component-model.md, raw/articles/2026-05-17-tecs-spec-chap3-cdl-part1.md, raw/articles/2026-05-17-tecs-spec-chap3-cdl-part2.md]
---

# TECSコンポーネントモデル

TECSコンポーネントモデルは、TECS の構造的な基盤となる概念体系である。コンポーネントインスタンスであるセル、型定義であるセルタイプ、インタフェース規格であるシグニチャ、接続口である呼び口・受け口、そしてそれらを結びつける結合によって構成される。第3章CDLはこのモデルの形式的な定義であり、第4章は実装（C言語）への写像を規定する。

## 基本要素

### セル (cell)

コンポーネントインスタンス。セルタイプのインスタンスであり、以下を持つ：
- **受け口** — 機能を提供する口（シグニチャに対応付け）
- **呼び口** — 他のセルの機能を利用する口（シグニチャに対応付け）
- **属性** — ROM配置の読出し専用パラメータ（セルで初期値上書き可）
- **変数** — RAM配置の読み書き可能な内部状態

### セルタイプ (celltype)

コンポーネントの型定義。セルの構造（口・属性・変数）と振舞い（セルタイプコード）を規定する。セルタイプ指定子：

| 指定子 | 意味 |
|--------|------|
| `singleton` | システム中にセルが1つだけ存在 |
| `idx_is_id` | 実行時識別に整数値を使用（有効性検査あり） |
| `active` | タスク等の CPU 資源割付けを伴うアクティブセル |

### シグニチャ (signature)

関数頭部の集合。呼び口と受け口に対応付けられ、それらの型整合性を保証する指標となる。構文的整合性のみ保証（意味的整合性は各シグニチャの仕様が担う）。`[oneway]` 指定で非同期呼出し可能を示せる。

### 呼び口・受け口

```
call  sSignature cPortName;    # 呼び口
entry sSignature ePortName;    # 受け口
call  sSignature cArray[];     # 呼び口配列（サイズ省略可）
entry sSignature eArray[N];    # 受け口配列
```

- **呼び口**: 機能を要求する口。必ず受け口と結合しなければならない。
- **受け口**: 機能を提供する口。呼び元を識別できる（受け口配列の場合）。
- **合流**: 複数の呼び口が1つの受け口に結合（多対一）。逆の分流は不可。
- **コールバック**: 2つのセルが相互に呼び口・受け口を持ち接続し合う補助的な結合。

## 結合 (join)

```cdl
cell tCellType CellName {
  cCallPort = TargetCell.eEntryPort;   # 呼び口の結合
  attr = 42;                           # 属性の初期値
};
```

`[through(plugin, arg)]` 指定子でスルーセルを挿入できる（RPC チャネル生成等）。

## 複合セルタイプ (composite celltype)

```cdl
composite tCompositeName {
  entry sSig eOuter;         # 外部受け口
  attribute { ... };
  cell tInner inner1 { ... };  # 内部セル
  eOuter = inner1.eInner;    # 外部結合（内部→外部の公開）
};
```

複数のセルを組合わせて新しいセルを生成する。内部セルのプロトタイプ宣言により相互参照が可能。

## リージョン (region)

セルの配置領域を指定し、領域間の結合を制限する：

```cdl
[in_through(RPCPlugin, "arg"), out_through()] region rTrusted {
  cell tSecureCell sc { ... };
};
```

| 指定子 | 効果 |
|--------|------|
| `in_through(plugin, arg)` | 外部→内部の結合を許可（スルーセル生成） |
| `out_through(plugin, arg)` | 内部→外部の結合を許可 |
| `to_through(region, plugin, arg)` | 兄弟リージョンへの結合を許可 |

デフォルトはリージョン間結合禁止。主な用途：セキュリティ保護・RPC 挿入・別リンク単位の分離。

## RPC（リモート呼出し）

結合を RPC チャネルコンポーネントに置き換えることで分散処理を実現：

| 接続分類 | 説明 |
|---------|------|
| トランスペアレント（直接） | 通常の関数呼出し。同一アドレス空間 |
| トランスペアレント（アウトタスク） | 同一CPU・異なるタスク。メモリ共有あり |
| オペイク（クローズドネットワーク） | 静的接続。ポインタの指す値をコピー渡し |
| オペイク（オープンネットワーク） | 動的接続。認証・存在保証なし |

## 見名付け規則

| 要素 | 接頭文字 | 例 |
|------|----------|---|
| シグニチャ | `s` | `sTask`, `sSemaphore` |
| セルタイプ | `t` | `tTask`, `tKernel` |
| 呼び口 | `c` | `cTask`, `cKernel` |
| 受け口 | `e` | `eTask`, `eKernel` |

## See Also

- [[tecs-overview|TECS概要]] ([TECS概要](../topics/tecs-overview.md)) — TECS の背景と全体像
- [[cdl-language-spec|CDL言語仕様]] ([CDL言語仕様](cdl-language-spec.md)) — コンポーネントモデルの形式的定義
- [[celltype-implementation|セルタイプ実装モデル]] ([セルタイプ実装モデル](../topics/celltype-implementation.md)) — C言語への写像

## Sources

- [TECS仕様書 第2章：コンポーネントモデル](../../raw/articles/2026-05-17-tecs-spec-chap2-component-model.md)
- [TECS仕様書 第3章CDL前半](../../raw/articles/2026-05-17-tecs-spec-chap3-cdl-part1.md)
- [TECS仕様書 第3章CDL後半](../../raw/articles/2026-05-17-tecs-spec-chap3-cdl-part2.md)
