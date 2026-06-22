---
title: "CDL 名前付け規則リファレンス"
category: references
tags: [tecs, cdl, naming, convention, prefix, global-name, camelcase]
summary: "TECS CDL の命名規則。シグニチャ（s/si/sn）・セルタイプ（t）・セル・呼び口（c）・受け口（e）の接頭文字、キャメルケース単語区切り、型情報（p_/pk_/ppk_）、グローバル名の生成規則。"
confidence: high
volatility: cold
verified: 2026-05-28
created: 2026-05-28
updated: 2026-05-28
sources:
  - raw/articles/2026-05-28-cdl-naming-conventions.md
---

# CDL 名前付け規則

CDL 文法の一部ではなく **慣用的な規則**。TECS では名前を連結したグローバル名を生成するため、規則に従うことで名前衝突を防げる。

## 接頭文字（Prefix）

| 要素 | 接頭文字 | 2文字目 | 例 | 備考 |
|---|---|---|---|---|
| シグニチャ（タスクコンテキスト） | `s` | 大文字 | `sMotor`, `sLamp` | |
| シグニチャ（非タスクコンテキスト） | `si` | 3文字目大文字 | `siTask` | |
| シグニチャ（カーネル外） | `sn` | 3文字目大文字 | `snInit` | |
| セルタイプ | `t` | 大文字 | `tMotor`, `tLamp` | |
| 呼び口 | `c` | 大文字 | `cMotor` | |
| 受け口 | `e` | 大文字 | `eMotor` | |
| セル | なし | 先頭大文字 | `Motor`, `Lamp` | |
| 関数 | なし | 先頭小文字 | `rotateRight` | |
| 引数 | なし | 先頭小文字 | `goalPositionX` | |
| 属性・内部変数 | なし | 先頭小文字 | `countLimit`, `upCount` | |

> **注意**: 定数（`const`）は属性・内部変数・関数と名前が重複しないようにする。`global_tecsgen.h` に `#define` として出力されるため、重複すると分かりにくいコンパイルエラーが発生する。

## 単語区切り（キャメルケース）

複数単語を連結する場合:
- 各単語の先頭を大文字にする（キャメルケース）
- 単語間にアンダースコア `_` を置かない

```
OK: tMotorController, eReadValue, cUartSend
NG: t_motor_controller, e_read_value
```

## 型情報の付加

通常は名前に型情報を含めないが、以下は例外:

| 型情報 | 接頭文字 | 例 |
|---|---|---|
| ポインタ | `p_` | `p_count` |
| パケット（構造体） | `pk_` | `pk_data` |
| パケットへのポインタ | `ppk_` | `ppk_data` |

## グローバル名の生成規則

tecsgen がコンポーネント実装で使用するグローバル名（C 言語識別子）の生成規則:

| 対象 | グローバル名のパターン |
|---|---|
| シグニチャ | `(NS名)_(シグニチャ名)` |
| セルタイプ | `(NS名)_(セルタイプ名)` |
| 受け口関数 | `(NS名)_(セルタイプ名)_(受け口名)_(関数名)` |
| セル | `(リージョン名)_(セル名)` |

- 親 NS がある場合は、親 NS 名 + `_` をさらに前置する
- ルート NS に属する場合は NS 名・`_` なし
- 呼び口関数にはグローバル名が与えられない（セルタイプコード内のみ使用）

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — CDL の全体構文体系
- [[implementation-model]] ([実装モデル](concepts/implementation-model.md)) — ATTR_/VAR_/NCP_ マクロの命名
- [[tecsgen-commands]] ([tecsgen コマンド](references/tecsgen-commands.md)) — -G オプションでのリージョン名指定
