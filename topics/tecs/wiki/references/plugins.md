---
title: "tecsgen プラグインリファレンス"
category: references
tags: [tecs, tecsgen, plugin, rpc, mruby, trace, kernel, c-interface, autosar, transparent-rpc, opaque-rpc]
summary: "tecsgen プラグイン一覧と分類。5カテゴリ（カーネル対応・mrubyブリッジ・トレース・RPC・Cインタフェース）14プラグインのカタログ。大部分は未記載だが、MrubyInfoBridgePlugin のみ詳細ドキュメントあり。"
confidence: high
volatility: warm
verified: 2026-05-19
created: 2026-05-06
updated: 2026-05-19
sources:
  - raw/articles/2026-05-06-tecs-plugin-reference.md
  - raw/articles/2026-05-19-plugin-c2tecs-bridge.md
  - raw/articles/2026-05-19-plugin-mruby-info-bridge.md
  - raw/articles/2026-05-19-plugin-repeat-cell-join.md
  - raw/articles/2026-05-28-plugin-mruby-bridge-detail.md
---

# tecsgen プラグインリファレンス

tecsgen プラグインは CDL の `[plugin]` 指定子で呼び出し、セルタイプやセルのコード生成を拡張する仕組み。

## プラグイン一覧

### 1. カーネル対応プラグイン

| プラグイン | 説明 |
|-----------|------|
| **ATK1Plugin** | AUTOSAR OS (ATK1) 対応 |
| **HRP2Plugin** | TOPPERS/HRP2 カーネル対応 |
| **ASP3 NotifierPlugin** | ASP3 通知機能対応 |

### 2. mruby ブリッジプラグイン

| プラグイン | 説明 | ドキュメント |
|-----------|------|------------|
| **MrubyBridgePlugin** | mruby ↔ TECS ブリッジ | **詳細あり（下記）** |
| **Mruby2CBridgePlugin** | mruby → C ブリッジ | 未記載 |
| **MrubyInfoBridgePlugin** | mruby インタプリタへの TECS 情報ブリッジ | **[詳細あり](https://tecs-docs.readthedocs.io/ja/latest/tecs/MrubyInfoBridgePlugin.html)** |

MrubyInfoBridgePlugin は TECS V1.7.0 で追加。mruby インタプリタに対して TECS コンポーネント情報を提供する。

### MrubyBridgePlugin 詳細

CDL の signature 記述に基づき、mruby と TECS コンポーネントを橋渡しするシグニチャプラグイン。mruby の C 言語実装クラス（ブリッジセルタイプ）を自動生成する。

**構造:**

```
mruby → [nMruby::tsSignature BridgeCell] → sSignature → [tTargetCelltype TargetCell]
            ↳ mruby クラス: TECS::TSignatureBridge
```

**CDL 記述:**

```cdl
// プラグイン呼出し（signature に適用）
generate( MrubyBridgePlugin, sSignature, "" );

// ブリッジセルの設置
cell nMruby::tsSignature BridgeCell {
    cTECS = Cell.eEnt;
    VMname = "VM2";    // 省略時は "VM"
};
```

**プラグイン引数:**

| 引数 | 説明 |
|---|---|
| `ignoreUnsigned=true` | 無符号整数ポインタ型に有符号ポインタクラスを使用（メモリ節約）。デフォルト false |
| `include=func1,func2` | ブリッジに含める関数を指定（exclude と同時指定不可） |
| `exclude=func99` | ブリッジから除く関数を指定（include と同時指定不可） |

**対応データ型:**

| 種別 | 対応型 | mruby クラス |
|---|---|---|
| スカラー | `bool_t`, `intN_t`, `char_t`, `float32_t`, `double64_t` | `true/false`, `FIXNUM`, `FLOAT` |
| ポインタ | 上記スカラー型へのポインタ | `TECS::*Pointer`（[[mruby-api]] 参照） |
| 構造体 | スカラーメンバのみの struct | `TECS::StructTAG` |
| 不可 | `void *`, `intptr_t`（元型として扱われる） | — |

**mruby からの呼び出し:**

```ruby
bridge = TECS::TsSignature.new( "CellName" )
bridge.someFunction( arg1, arg2 )
```

ブリッジクラス名はシグニチャ名の先頭に `T` を前置（例: `sMotor` → `TECS::TsMotor`）。

> **注意**: `initialize` は Ruby 予約メソッドと重複するため `initialize_cell` に自動置換される。両方が存在する場合はエラー。`TECS_NO_VAL_CHECK` でビルド時に値範囲チェックを無効化できる。

### 3. トレースプラグイン

| プラグイン | 説明 |
|-----------|------|
| **TracePlugin** | 通常トレース |
| **TLVTracePlugin** | TLV（Tag-Length-Value）形式トレース |

### 4. RPC プラグイン

| プラグイン | 説明 |
|-----------|------|
| **TransparentRPCPlugin** | 透過的 RPC（呼び出し元・先コードに変更なし） |
| **OpaqueRPCPlugin** | 不透過 RPC |
| **SharedRPCPlugin** | 共有メモリ経由 RPC |
| **SharedOpaqueRPCPlugin** | 共有メモリ経由・不透過 RPC |

TCD（TECS コンポーネント図）では RPC 接続を二重線で表記する。実際には RPC プラグインにより生成されるチャネルコンポーネントに置き換えられる。

### 5. C インタフェースプラグイン

| プラグイン | 説明 | ドキュメント |
|-----------|------|------------|
| **C2TECSBridgePlugin** | 既存 C コード → TECS 受け口呼び出しブリッジ | **詳細あり（下記）** |
| **TECS2CPlugin** | TECS セル → C コード変換 | 未記載 |

既存 C ライブラリを TECS システムに組み込む際に使用。

### C2TECSBridgePlugin 詳細

既存 C コードから TECS 受け口関数を呼び出せるようにするブリッジセルタイプを生成する。

```tecs-cdl
[generate(C2TECSBridgePlugin, sMyEntry, "entry=eMyEntry, allocator=rMyAllocator")]
celltype tMyBridge { };
```

生成されるブリッジ関数は `tMyBridge_eMyEntry_func(...)` の形式で C コードから呼べる。アロケータ指定で `send`/`receive` 引数を持つシグニチャにも対応。

### 6. セル・結合繰り返しプラグイン

| プラグイン | 説明 |
|-----------|------|
| **RepeatCellPlugin** | セルを `count=N` 回繰り返し生成（連番サフィックス） |
| **RepeatJoinPlugin** | 結合配列の `[0]` エントリを `count=N` 回繰り返し生成 |

```tecs-cdl
[generate(RepeatCellPlugin, "count=3")]
cell tMyCell MyCell {  // MyCell0, MyCell1, MyCell2 が生成される
    ...
};
```

RepeatCellPlugin は末尾の数値部分をインクリメントしてセル名を生成する。RepeatJoinPlugin は配列結合 `cArray[0] = ...` を N 個展開する。

## CDL での使用方法

```cdl
// セルタイププラグインの適用
[generate(ATK1Plugin, sSignature, "option")]
celltype tMyKernelType { ... };

// セルプラグインの適用
cell tMyType MyCell {
    [generate(TransparentRPCPlugin, "...")]
    cCall = RemoteCell.eEntry;
};
```

## ドキュメント状況

| カテゴリ | プラグイン数 | ドキュメント済み |
|---------|-----------|--------------|
| カーネル対応 | 3 | 0 |
| mruby ブリッジ | 3 | 2（MrubyBridgePlugin・MrubyInfoBridgePlugin） |
| トレース | 2 | 0 |
| RPC | 4 | 0 |
| C インタフェース | 2 | 1（C2TECSBridgePlugin） |
| 繰り返し生成 | 2 | 2（RepeatCellPlugin/RepeatJoinPlugin） |

## See Also

- [[cdl-language]] ([CDL 言語](concepts/cdl-language.md)) — CDL の `[plugin]` / `[generate]` 指定子
- [[mruby-api]] ([mruby API](references/mruby-api.md)) — MrubyBridgePlugin が生成する TECS::*Pointer / TECS::StructTAG クラスのAPIリファレンス
- [[tcd-notation]] ([TCD 記法](topics/tcd-notation.md)) — RPC の TCD 表記（二重線接続）
- [[mruby-integration]] ([mruby 連携](topics/mruby-integration.md)) — mruby ブリッジプラグインの利用文脈
- [[advanced-cdl-features]] ([CDL 高度機能](concepts/advanced-cdl-features.md)) — region/domain プラグインとの関係
- [[asp3-kernel-objects]] ([ASP3 カーネルオブジェクト](topics/asp3-kernel-objects.md)) — NotifierPlugin が使われるカーネルオブジェクト（tAlarmNotifier/tCyclicNotifier 等）
- [[tecs-overview]] ([TECS 概要](topics/tecs-overview.md)) — TECS の概要
