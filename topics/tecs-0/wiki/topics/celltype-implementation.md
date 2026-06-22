---
title: "セルタイプ実装モデル"
slug: celltype-implementation
category: topics
summary: "tecsgenが生成するCコードの構造。生成ファイル一覧・アクセスマクロ・CB/INIBデータ構造・ROM/RAM配置パターン・最適化・初期化コード。"
tags: [tecs, implementation-model, tecsgen, celltype-code, macro, cb, inib, rom-ram, optimization, makefile]
confidence: high
volatility: cold
verified: 2026-05-18
created: 2026-05-18
updated: 2026-05-18
aliases: [セルタイプ実装, TECS実装モデル, TECS implementation model]
sources: [raw/articles/2026-05-17-tecs-spec-chap4-implementation-model.md]
---

# セルタイプ実装モデル

tecsgenがCDLから生成するCコードの構造と規則を定める。組込みシステムのROM/RAM最小化を考慮した設計。

## 互換性の2レベル

- **ソースコード互換性**: すべてソースを閲覧・コンパイルしてビルドする場合に重要
- **バイナリコード互換性**: バイナリ流通（ソース非開示・ローダブルモジュール）時に重要

## 生成ファイル一覧

| 種類 | ファイル名 | 自動生成 |
|------|-----------|---------|
| セルタイプコード | `CELLTYPE.c` | △ テンプレート |
| セルタイプヘッダ | `CELLTYPE_tecsgen.h` | ○ |
| セルタイプファクトリヘッダ | `CELLTYPE_factory.h` | ○ |
| セルタイプtecsgenコード | `CELLTYPE_tecsgen.c` | ○ |

セルタイプコードには `CELLTYPE_tecsgen.h` をインクルードして使用する。

## セルタイプコード

セルタイプコードは受け口を通して提供される機能のC言語記述。セルタイプごとにファイルを分けて記述。セルタイプコードから参照可能なもの: 呼び口関数・属性・変数。

## アクセスマクロ

### 短縮形マクロ（p_cellcb が定義されていることが前提）

```c
#define GET_CELLCB(idx)        tAttribute_GET_CELLCB(idx)
#define ATTR_size              ((p_cellcb)->_inib->size)
#define VAR_sz_array           ((p_cellcb)->sz_array)
#define VALID_IDX(IDX)         tAttribute_VALID_IDX(IDX)
```

### 通常形マクロ（他のセルの属性・変数参照用）

```c
#define tAttribute_VALID_IDX(IDX)           (1)
#define tAttribute_GET_CELLCB(idx)          (idx)
#define tAttribute_ATTR_size(p_that)        ((p_that)->_inib->size)
#define tAttribute_GET_size(p_that)         ((p_that)->_inib->size)
#define tAttribute_SET_sz_array(p_that,val) ((p_that)->sz_array=(val))
```

## FOREACH_CELLマクロ

```c
#define FOREACH_CELL(i,p_cb) \
    for((i)=0; (i)<tCt1_N_CELL; (i)++){ (p_cb)=&tCt1_CB_tab[i];
#define END_FOREACH_CELL }
```

多重ループ時、内側では外側の属性・変数に短縮形でアクセス不可。通常形（セルタイプ名付き）を使用。

## 初期化コード

```c
SET_CB_INIB_POINTER(i,p_cb)   // CB→INIBポインタセット（最初に呼出し必須）
INITIALIZE_CB(p_cb)            // varを初期化（初期値なし変数は対象外）
RESET_CB(p_cb)                 // INITIALIZE_CB + 初期値なし変数をクリア
INITILIZE_TECSGEN()            // 全体初期化（global_tecsgen.h）
tCelltype_CB_initialize()      // 各セルタイプの初期化プログラム
```

## アロケータコード

`send`/`receive` 指定子のある引数に対してtecsgenがアロケータ呼び口と結合を自動挿入する。

```c
signature sAlloc {
    ER alloc( [in]size_t len, [out]void *p );
    ER dealloc( [in]void *p );
};
```

## Makefile構成

| ファイル | 内容 |
|---------|------|
| `Makefile.templ` | テンプレート（CC/CFLAGS/リンクコマンド） |
| `Makefile.tecsgen` | 生成ファイル一覧・vpathのセルタイプコード変数定義 |
| `Makefile.depend` | CDLファイル→Cファイルの依存関係 |

## CB/INIBデータ構造

**CB（Cell Block, RAM）**: セルごとのvar変数・INIBへのポインタ  
**INIB（Cell INItial Block, ROM）**: 呼び口結合先受け口ディスクリプタへのポインタ・属性(attribute)

### 4パターン（has_CB × has_INIB）

| パターン | 条件 | CB型 |
|---------|------|------|
| CB+INIB | varあり & attributeあり | `tCt_CB { _inib; var; }` |
| CBのみ | attributeなし・呼び口なし | varのみ |
| INIBのみ | varなし | `typedef tag_CB tag_INIB` |
| 両方なし | varもattributeも呼び口もなし | `GET_CELLCB(idx)` → 0 |

## 最適化

### 呼び口最適化（3種）

| 最適化 | 条件 | 効果 |
|--------|------|------|
| 単一セル最適化 | 全結合先が同じセルの同じ受け口 | 呼び口情報をCB/INIBに置かず関数マクロに埋込み |
| 関数テーブル不要 | 全受け口が同じセルタイプの同じ受け口 | VMTを介さず直接呼出し |
| 受け口ディスクリプタ不要 | 上記＋受け口が配列でない | 受け口ディスクリプタ→IDXに置換 |

### 受け口最適化

VMTテーブル削除・受け口ディスクリプタ削除（呼び元が単一かつ最適化済みの場合）。

`-U` オプションで全最適化を無効にできる。`-v` で最適化情報をverbose出力。

## プリプロセッサ

デフォルト: `gcc -E -DTECS`。環境変数 `TECS_CPP` または `-c` オプションで変更。  
インクルードパス: `-I`。マクロ定義: `-D`。

## See Also

- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](../concepts/tecs-component-model.md)) — セル・CB/INIBの概念的定義
- [[cdl-language-spec|CDL言語仕様]] ([CDL言語仕様](../concepts/cdl-language-spec.md)) — セルタイプコードの元となるCDL記述
- [[tecsgen-command-reference|tecsgenコマンドリファレンス]] ([tecsgenコマンドリファレンス](../references/tecsgen-command-reference.md)) — コード生成コマンドのオプション

## Sources

- [TECS仕様書 第4章：アプリケーション実装モデル](../../raw/articles/2026-05-17-tecs-spec-chap4-implementation-model.md)
