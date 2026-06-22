---
title: "CDL リージョン記述 — セルレイアウト・アクセス制御"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_region.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, region, linkunit, node, domain, through-plugin, access-control, hrp2, hrp3]
summary: "region キーワードによるセルのレイアウト制御とリージョン間アクセス制御。慣習: 'r' で始める。デフォルトはリージョン間の結合禁止。in_through/out_through/to_through 指定子でリージョン間結合を許可しスループラグインを適用。リージョン属性: node（プロセッサ単位）/linkunit（リンカーモジュール単位）/domain（保護ドメイン、HRP2/HRP3対応）/class（FMP用、仕様未定）。$source$/$destination$/$start_region$ 等のスルー指定子オプション文字列置換。"
---

# CDL リージョン記述 — セルレイアウト・アクセス制御

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_region.rst`

## 基本構文

```tecs-cdl
[linkunit]
region rServer {
    cell tSysLog ServerSysLog {};
    [in_through(GuardCheckPlugin,""), out_through()]
    region rGuardedRegion {              // 子リージョン
        cell tGuardedCodeHolder GuardedCell {
            cSysLog = ServerSysLog.eSysLog;   // 外側リージョンのセルを参照可
        };
    };
};
```

**慣習**: リージョン名は `r` で始める。

- 同じリージョン名を複数回記述可能（指定子は最初の出現時のみ）
- 異なるリージョンのセルを参照するにはネームスペース識別子を使う
- デフォルトでは**リージョン間の結合は禁止**

## リージョン指定子

| 指定子 | 説明 |
|--------|------|
| `in_through(plugin,"opt")` | 外部→内部への結合許可 + スループラグイン適用 |
| `in_through()` | 外部→内部への結合許可（スルーセルなし） |
| `out_through(plugin,"opt")` | 内部→外部への結合許可 + スループラグイン適用 |
| `out_through()` | 内部→外部への結合許可 |
| `to_through(rRegion,"opt")` | 兄弟リージョン間の結合許可（親/子/甥などは不可） |
| `node` | ノード属性（1プロセッサ+メモリ単位） |
| `linkunit` | リンク単位属性（リンカーモジュール単位） |
| `domain(DomainType,"opt")` | ドメイン属性（保護ドメイン用） |
| `class(ID)` | クラス属性（FMP用、仕様未定） |

## スルー指定子オプションの文字列置換

| 置換文字列 | 内容 |
|-----------|------|
| `$source$` | 呼び元セル名 |
| `$destination$` | 呼び先セル名 |
| `$SOURCE$` | 呼び元セルのグローバル名（リージョン名を `_` で連結） |
| `$DESTINATION$` | 呼び先セルのグローバル名 |
| `$start_region$` | 呼び元セルのリージョングローバル名 |
| `$end_region$` | 呼び先セルのリージョングローバル名 |
| `$count$` | スルー指定子の適用数 |

## リージョン属性

| 属性 | 説明 |
|------|------|
| `node` | 1プロセッサ+メモリ単位。ノード間直接結合不可。ポインタ透過性なし。 |
| `linkunit` | リンカーモジュール単位。境界を超える直接結合不可。 |
| `domain(HRP2,"trusted")` | TOPPERS/HRP2 保護ドメイン。`ドメインタイプ名 + Plugin` がプラグイン名。 |
| `class` | FMP カーネルのクラス相当（仕様未定） |

## セルタイプとリージョンの使い分け

- **ネームスペース**: セルタイプ・シグニチャの名前衝突回避
- **リージョン**: セルのレイアウト制御 + アクセス制御  
  （セルタイプコードの所在もリージョンが決定するため、セルはリージョン、セルタイプはネームスペースに置く）
