---
title: "tecsgenプラグイン リファレンス"
summary: "tecsgenプラグイン一覧。RepeatCellPlugin（セル繰り返し）・RepeatJoinPlugin（結合繰り返し）の仕様と、カーネル対応/mrubyブリッジ/トレース/RPC/C言語インタフェース各プラグインのカタログ。"
tags: [tecs, plugin, tecsgen, repeat-cell, mruby, rpc, c2tecs, trace]
category: reference
created: 2026-06-12
updated: 2026-06-12
sources:
  - raw/articles/2026-06-12-plugin-reference.md
  - raw/articles/2026-06-12-plugin-repeat-cell-join.md
  - raw/articles/2026-06-12-c2tecs-bridge-plugin.md
volatility: stable
---

# tecsgenプラグイン リファレンス

tecsgenが提供するプラグインのカタログ。プラグインはCDLで `generate(PluginName, ...)` として呼び出します。

---

## RepeatCellPlugin — セル繰り返し

指定セルを `count` 個繰り返すセルプラグイン。

### 使用方法

```cdl
[generate(RepeatCellPlugin, count=5)]
cell tCelltype Cell_000 {
    cCall  = Cell.eEntry;        // セル名の末尾数字をカウントアップ
    cCall2 = Cell_010.eEntry;    // 右辺末尾数字もカウントアップ
    cCall3 = CellA.eEntryArray[50]; // 受け口配列の添数もカウントアップ
    size   = SIZE_000;           // 属性値のカウントアップ
};
// 生成結果: Cell_000〜Cell_004 の5セル
```

### 規則

- セル名末尾が1桁以上の数字で終わる必要がある（カウント番号に置換）
- 右辺セル名が数字で終わっている場合はカウントアップ
- 右辺受け口が配列の場合は添数をカウントアップ

### オプション

| オプション | 説明 |
|-----------|------|
| `count=N` | 繰り返し数（整数リテラルまたは定数名） |

### 制限

- アロケータ指定子、through指定子には非対応
- `count`の右辺は整数リテラルまたは単一の識別子のみ

---

## RepeatJoinPlugin — 結合繰り返し

呼び口配列の結合を `count` 個繰り返すセルプラグイン。

### 使用方法

```cdl
[generate(RepeatJoinPlugin, count=5)]
cell tCelltype Cell_000 {
    cCall[0]  = Cell000.eEntry;   // cCall[0]〜cCall[4]に展開
    cCallX[0] = CellX.eEntry[0]; // 添数0が繰り返される
};
```

### RepeatCellとの違い

| プラグイン | 対象 | ファイル生成 |
|-----------|------|------------|
| RepeatCellPlugin | セル全体を繰り返し | `gen/tmp_RepeatCellPlugin_N.cdl` |
| RepeatJoinPlugin | セル内の呼び口配列結合を繰り返し | 空ファイルのみ（内部処理）|

---

## カーネル対応プラグイン

カーネルごとにセルタイプを生成するプラグイン群。

| プラグイン | 対応カーネル | 状態 |
|-----------|------------|------|
| `ATK1Plugin` | AUTOSAR OS ATK1 | 仕様未公開 |
| `HRP2Plugin` | TOPPERS/HRP2 | 仕様未公開 |
| `NotifierPlugin` | TOPPERS/ASP3 タイムイベント通知 | 仕様未公開 |

---

## mrubyブリッジプラグイン

mrubyとTECSコンポーネントを接続するプラグイン群。

| プラグイン | 役割 | 状態 |
|-----------|------|------|
| `MrubyBridgePlugin` | mruby→TECS呼び出しブリッジ | 実装済み（詳細は [[mruby-bridge-reference\|mrubyブリッジリファレンス]]） |
| `Mruby2CBridgePlugin` | mruby→C関数ブリッジ | 仕様未公開 |
| `MrubyInfoBridgePlugin` | mruby情報ブリッジ | 仕様未公開 |

---

## トレースプラグイン

| プラグイン | 役割 | 状態 |
|-----------|------|------|
| `TracePlugin` | 関数呼び出しトレース | 仕様未公開 |
| `TLVTracePlugin` | TLV形式トレース | 仕様未公開 |

---

## RPCプラグイン

リージョン間通信のスループラグイン群。

| プラグイン | 役割 | 状態 |
|-----------|------|------|
| `TransparentRPCPlugin` | 透過RPC | 仕様未公開 |
| `OpaqueRPCPlugin` | 不透明RPC | 仕様未公開 |
| `SharedRPCPlugin` | 共有RPC | 仕様未公開 |
| `SharedOpaqueRPCPlugin` | 共有不透明RPC | 仕様未公開 |

---

## C言語インタフェースプラグイン

| プラグイン | 役割 | 状態 |
|-----------|------|------|
| `C2TECSPlugin` | C関数→TECS変換 | 仕様未公開 |
| `TECS2CPlugin` | TECS→C関数変換 | 仕様未公開 |

---

## See Also

- [[mruby-bridge-reference|mrubyブリッジリファレンス]] ([mrubyブリッジリファレンス](mruby-bridge-reference.md)) — MrubyBridgePluginの詳細仕様
- [[tecsgen-reference|tecsgenコマンドリファレンス]] ([tecsgenリファレンス](tecsgen-reference.md)) — `-g`/`-G`オプションとプラグインの関係
- [[cdl-reference|CDL言語リファレンス]] ([CDL言語リファレンス](../topics/cdl-reference.md)) — `generate()`記述文法
