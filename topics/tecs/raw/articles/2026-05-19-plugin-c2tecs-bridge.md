---
title: "C2TECSBridgePlugin — C 言語から TECS 受け口関数を呼び出すシグニチャプラグイン"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\C2TECSBrdigePlugin.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, tecsgen, plugin, c-interface, c2tecs, bridge, signature-plugin]
summary: "C2TECSBridgePlugin の使用方法とオプション。generate() で nC2TECS::tsSignature セルタイプを生成し、C 言語から受け口関数を直接呼び出す。header_name/prefix/suffix オプション。生成されるヘッダ (sSignature.h) のインクルード方法。複数 CDL ファイルにまたがる結合への適用注意点（二重リンク回避）。"
---

# C2TECSBridgePlugin — C 言語から TECS 受け口関数を呼び出すシグニチャプラグイン

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\C2TECSBrdigePlugin.rst`

## 用途

C 言語から直接呼び出せるブリッジセルタイプを生成する。ブリッジセルタイプはネームスペース `nC2TECS` 下に置かれる。

## 使用方法

```tecs-cdl
// signature sSignature, cell CellToBeCalledFromC は定義済みとします
generate(C2TECSBridgePlugin, sSignature, "prefix='Sig'" );
cell nC2TECS::tsSignature C2TECSBridge {
   cCall = CellToBeCalledFromC.eEntry;
};
```

C 言語側:
```c
#include "gen/sSignature.h"   // gen ディレクトリ下に生成される
Sig_funcName(args);           // prefix='Sig' の場合
```

## オプション

| オプション | 説明 |
|-----------|------|
| `header_name=name` | 生成ヘッダファイル名を `name.h` にする（デフォルト: `sSignature.h`）|
| `prefix=PREFIX` | 各関数名の前に PREFIX を付加（名前衝突回避）|
| `suffix=SUFFIX` | 各関数名の後ろに SUFFIX を付加 |

## 注意点

- 名前衝突が発生する可能性があるため `prefix` または `suffix` を指定して関数名をユニークにする
- 複数の CDL ファイルにまたがるコンポーネント結合に使用する場合、両方の CDL ファイルで用いられるセルタイプの `.o` を二重にリンクしないよう注意

## 関連

- `TECS2CBridgePlugin`（TECS から C 言語への逆方向ブリッジ）
- `test/signatureBridge/generate.cdl`
