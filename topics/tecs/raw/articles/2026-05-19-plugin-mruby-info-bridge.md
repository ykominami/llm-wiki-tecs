---
title: "MrubyInfoBridgePlugin — TECSInfo を使った mruby ブリッジ"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\MrubyInfoBridgePlugin.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, plugin, mruby, bridge, tecsinfo, dynamic-join, tecs-info-compo]
summary: "TECSInfo 版 mruby ブリッジプラグイン。nTECSInfo::tTECSInfoCompo セルに MrubyBridgePlugin + MrubyInfoBridgePlugin を generate() で適用。mruby コード側では TECS::Bridge.join('CellName.eEntry') でセル名・受け口名を指定して動的結合。ネームスペース下のシグニチャは join2(name, sig_global_name) を使用。マルチVM非対応（同じシグニチャのセルが1つだけで動的結合を切り替えるためリエントラント性なし）。"
---

# MrubyInfoBridgePlugin — TECSInfo を使った mruby ブリッジ

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\MrubyInfoBridgePlugin.rst`

## 概要

TECSInfo 実行時情報機能を使った mruby ブリッジ。mruby コードからセル名・受け口名を文字列で指定して動的結合し、受け口関数を呼び出せる。

## CDL 記述

```tecs-cdl
import( <TECSInfoAccessor.cdl> );
cell nTECSInfo::tTECSInfoCompo TECSInfo {};

import( <mruby.cdl> );
generate( MrubyBridgePlugin,     TECSInfo, "exclude_port=eTECSInfo");
generate( MrubyInfoBridgePlugin, TECSInfo, "");

cell nMruby::tTECSInitializer VM_TECSInitializer;
cell nMruby::tMrubyProc VM {
    cInit = VM_TECSInitializer.eInitialize;
};
```

## mruby コード

```ruby
# 追加定型コード（一度だけ記述）
module TECS
  module Bridge
    @@accessor = TECS::TnTECSInfo_sAccessor.new( 'TECSInfoeAccessorBridge' )
    @@cp = TECS::CharPointer.new( 256 );
    def self.join( cell_ent_name )
      # ...シグニチャ名を取得して join2 を呼ぶ
    end
    def self.join2( cell_ent_name, signature_global_name )
      bridgeClass = Object.const_get( 'TECS::Info' + signature_global_name.to_s )
      bridgeClass.new( cell_ent_name )
    end
  end
end

# 使い方
bridge = TECS::Bridge.join( "Sample.eEnt" )       # 非配列
bridge2 = TECS::Bridge.join( "Sample.eEntArray[1]" )  # 受け口配列
bridge3 = TECS::Bridge.join2( "Sample.eEnt", "nBridge_sSample" )  # NS下シグニチャ
```

## 制限事項

- **マルチ VM 非対応**: 同じシグニチャに対してブリッジセルが1つだけで動的結合を切り替えるため、同時呼び出し時に他方の結合先を呼ぶ可能性がある
- `join` メソッドのみ使う場合は `MrubyBridgePlugin` の `generate()` 行が必須。`join2` のみなら不要
