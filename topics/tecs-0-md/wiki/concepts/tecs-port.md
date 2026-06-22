---
title: "呼び口・受け口（call/entry port）"
category: concept
sources: [raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md]
created: 2026-06-18
updated: 2026-06-18
tags: [tecs, call-port, entry-port, port, signature, interface]
aliases: [call port, entry port, 呼び口, 受け口, port]
confidence: high
volatility: cold
verified: 2026-06-18
summary: "TECSにおける呼び口（call port）と受け口（entry port）の定義。受け口は機能提供の口、呼び口は機能利用の口。ともにシグニチャに対応付けられ、同一シグニチャ同士が結合できる。配列化（呼び口配列・受け口配列）も可能。"
---

# 呼び口・受け口（call/entry port）

> 受け口（entry port）はセルが機能を提供するための口、呼び口（call port）はセルが他セルの機能を利用するための口である。ともにシグニチャに対応付けられ、同じシグニチャを持つ呼び口と受け口のみが結合できる。

## 受け口（entry port）

- セルが機能を提供するための口
- シグニチャの関数群によって機能を提供
- 受け口名を持つ
- 受け口の関数は**インライン実装**することができる（セルタイプヘッダに記述）
- コンポーネント図では**塗りつぶした三角形**（セルの内向き）で表す

## 呼び口（call port）

- セルが他のセル（自セルも可）の機能を利用するための口
- シグニチャに対応付けられ、呼び口名を持つ
- 通常は必ずいずれかの受け口と結合しなければならない
- `optional` 指定で未結合のままにできる（ただし実行時に結合確認が必要）
- コンポーネント図では**線分**（セル外側に伸びる）で表す

## 配列化

| 種別 | 説明 |
|------|------|
| **呼び口配列** | 配列化された呼び口。添数で呼び先セルを切替え（分流の代替手段） |
| **受け口配列** | 配列化された受け口。添数で呼び元セルを識別 |

呼び口配列と受け口配列を対にすることで、複数呼び元に対するコールバックを実現できる。

## シグニチャとの対応

```
celltype tA {
    call  tMySignature  cMyCall;    // 呼び口: シグニチャ tMySignature
};

celltype tB {
    entry tMySignature  eMyEntry;   // 受け口: 同じシグニチャ
};
```

同じシグニチャ `tMySignature` に対応付けられた呼び口と受け口は結合可能。

## 呼び口関数と受け口関数

- **受け口関数**: 受け口に対応するシグニチャの関数について、セルタイプの実装として記述された関数
- **呼び口関数**: 呼び口に対応するシグニチャの関数で、セルタイプコードから呼び出し可能な関数（tecsgenが生成したマクロ経由で使用）

## 合流・分流の制約

- **合流**: 複数の呼び口から1つの受け口への接続 → **可能**
- **分流**: 1つの呼び口から複数の受け口 → **不可**（呼び口配列で代替）

## 固定結合

CDLで結合先を静的に固定する「固定結合」を指定できる（`=` で結合先を明記）。

## See Also

- [[tecs-signature|シグニチャ]] ([シグニチャ](tecs-signature.md)) — 口に対応付けられるインタフェース定義
- [[tecs-join|結合]] ([結合](tecs-join.md)) — 呼び口と受け口をつなぐ結合の定義
- [[tecs-celltype|セルタイプ]] ([セルタイプ](tecs-celltype.md)) — 口を定義する型式
- [[tecs-cell|セル]] ([セル](tecs-cell.md)) — 口を持つコンポーネントインスタンス
- [[tecs-allocator|アロケータ]] ([アロケータ](tecs-allocator.md)) — アロケータ呼び口の生成
- [[tecs-component-implementation|TECSコンポーネント実装]] ([TECSコンポーネント実装](../topics/tecs-component-implementation.md)) — 受け口関数・呼び口関数の実装

## Sources

- [TECS仕様書 V1.3.0.1 (PDF→MD変換)](../../raw/notes/2026-06-18-tecs-spec-v1-3-0-1.md) — §2.1.6「受け口」§2.1.7「呼び口」§2.5「一対多の結合モデル」§4.19「呼び口・受け口（CDL）」
