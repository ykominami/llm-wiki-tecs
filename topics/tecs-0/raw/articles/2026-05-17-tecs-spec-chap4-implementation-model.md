---
title: "TECS仕様書 第4章：アプリケーション実装モデル"
source: "C:/Users/ykomi/Downloads/DL_/_/Chap4/"
type: articles
ingested: 2026-05-17
tags: [tecs, implementation-model, celltype-code, macro, cellidx, cellcb, inib, rom-ram, makefile, tecsgen, allocator, optimization]
summary: "TECSアプリケーション実装モデルの仕様。ソースコード互換性・バイナリ互換性の定義、生成ファイル一覧（CELLTYPE.c/CELLLTYPE_tecsgen.h/factory.h/tecsgen.c）、セルタイプコードの記述規則、短縮形/通常形マクロ（GET_CELLCB/ATTR_*/VAR_*/VALID_IDX）、FOREACH_CELLマクロの使用例、初期化マクロ（SET_CB_INIB_POINTER/INITIALIZE_CB/RESET_CB）、アロケータコード（send/receiveアロケータ呼び口の自動挿入）、Makefile構成（Makefile.tecsgen/depend/templ）、CB/INIBデータ構造とROM/RAM配置の詳細（4パターン）、最適化（単一セル/関数テーブル不要/受け口ディスクリプタ不要）、tecsgenコマンドの全オプション（-D/-I/-R/-U/-r/-g/-i/-d/-s/-t/-v等）。"
---

# 第4章：アプリケーション実装モデル

## 01-implementation.txt — アプリケーションの実装

互換性の2レベル：
- **ソースコード互換性**: すべてソースを閲覧・コンパイルしてビルドする場合に重要
- **バイナリコード互換性**: バイナリ流通（ソース非開示・ローダブルモジュール）時に重要

ヘッダファイル: セルタイプコードには `CELLLTYPE_tecsgen.h` をインクルード。
ファクトリヘッダ名: `CELLTYPENAME_factory.h`

## 02-files.txt — ファイル一覧

| 種類 | ファイル名 | 自動生成 |
|------|-----------|---------|
| セルタイプコード | `CELLTYPE.c` | △ (テンプレート) |
| セルタイプヘッダ | `CELLLTYPE_tecsgen.h` | ○ |
| セルタイプファクトリヘッダ | `CELLLTYPE_factory.h` | ○ |
| セルタイプtecsgenコード | `CELLLTYPE_tecsgen.c` | ○ |

## 05-definition.txt — 定義

IDX / ID / セルCB / セルINIB / 受け口ディスクリプタ / 受け口スケルトン関数 / 受け口関数 / 呼び口関数 / アクセスマクロ / VMT

## 10-celltype-code.txt — セルタイプコード

セルタイプコードは受け口を通して提供される機能のC言語記述。
セルタイプごとにファイルを分けて記述。参照可能なもの: 呼び口関数・属性・変数。

## 11-macros.txt — マクロ（短縮形・通常形）

### 短縮形マクロ（p_cellcb が定義されていることが前提）

```c
#define GET_CELLCB(idx)        tAttribute_GET_CELLCB(idx)
#define ATTR_size              ((p_cellcb)->_inib->size)
#define VAR_sz_array           ((p_cellcb)->sz_array)
#define VALID_IDX(IDX)         tAttribute_VALID_IDX(IDX)
```

### 通常形マクロ（他のセルの属性・変数参照用）

```c
#define tAttribute_VALID_IDX(IDX) (1)
#define tAttribute_GET_CELLCB(idx) (idx)
#define tAttribute_ATTR_size(p_that) ((p_that)->_inib->size)
#define tAttribute_GET_size(p_that)  ((p_that)->_inib->size)
#define tAttribute_SET_sz_array(p_that,val) ((p_that)->sz_array=(val))
```

## 12-foreach.txt — FOREACH_CELLマクロ

```c
#define FOREACH_CELL(i,p_cb) \
    for((i)=0; (i)<tCt1_N_CELL; (i)++){ (p_cb)=&tCt1_CB_tab[i];
#define END_FOREACH_CELL }
```

多重ループ時、内側では外側の属性・変数に短縮形でアクセス不可。通常形（セルタイプ名付き）を使用。

## 13-initialize-code.txt — 初期化コード

```c
SET_CB_INIB_POINTER(i,p_cb)   // CB→INIBポインタセット（最初に呼出し必須）
INITIALIZE_CB(p_cb)            // varを初期化（初期値なし変数は対象外）
RESET_CB(p_cb)                 // INITIALIZE_CB + 初期値なし変数をクリア
INITILIZE_TECSGEN()            // 全体初期化（global_tecsgen.h）
tCelltype_CB_initialize()      // 各セルタイプの初期化プログラム
```

## 20-import.txt — プリプロセッサ

デフォルト: `gcc -E -DTECS`。環境変数 `TECS_CPP` または `-c` オプションで変更。
インクルードパス: `-I`。マクロ定義: `-D`。

## 21-allocator.txt — アロケータコード

`send`/`receive` 指定子のある引数に対してジェネレータがアロケータ呼び口と結合を自動挿入。

```c
signature sAlloc {
    ER alloc( [in]size_t len, [out]void *p );
    ER dealloc( [in]void *p );
};
```

## 30-makefile.txt — Makefile構成

| ファイル | 内容 |
|---------|------|
| `Makefile.templ` | テンプレート（CC/CFLAGS/リンクコマンド） |
| `Makefile.tecsgen` | 生成ファイル一覧・vpathのセルタイプコード変数定義 |
| `Makefile.depend` | CDLファイル→Cファイルの依存関係 |

## 40-data-struct.txt — データ構造

基本データ構造図 / idx_is_id の場合 / 受け口配列の場合

## 41-romram.txt — ROM/RAM配置

**CB（RAM）**: セルごとのvar変数・INIBへのポインタ  
**INIB（ROM）**: 呼び口結合先受け口ディスクリプタへのポインタ・属性(attribute)

4パターン（has_CB × has_INIB）:

| パターン | 条件 | CB型 |
|---------|------|------|
| CB+INIB | varあり & attributeあり | `tCt_CB { _inib; var; }` |
| CBのみ | attributeなし・呼び口なし | varのみ |
| INIBのみ | varなし | `typedef tag_CB tag_INIB` |
| 両方なし | varもattributeも呼び口もなし | `GET_CELLCB(idx)` → 0 |

## 42-optimize.txt — 最適化

### 呼び口最適化3種

| 最適化 | 条件 | 効果 |
|--------|------|------|
| 単一セル最適化 | 全結合先が同じセルの同じ受け口 | 呼び口情報をCB/INIBに置かず関数マクロに埋込み |
| 関数テーブル不要 | 全受け口が同じセルタイプの同じ受け口 | VMTを介さず直接呼出し |
| 受け口ディスクリプタ不要 | 上記＋受け口が配列でない | 受け口ディスクリプタ→IDXに置換 |

### 受け口最適化

- VMTテーブル削除・受け口ディスクリプタ削除（呼び元が単一かつ最適化済みの場合）

## A1-tecsgen.txt — tecsgenコマンド

```
tecsgen [OPTION] CDL-File
```

主要オプション:

| オプション | 説明 |
|-----------|------|
| `-D def` | import_C時のプリプロセッサdefine |
| `-I path` | import_C時のincludeパス |
| `-R` | RAM初期化コード生成（INITILIZE_TECSGEN()要呼出し） |
| `-U` | 最適化無効 |
| `-c cpp_cmd` | Cプリプロセッサコマンド指定 |
| `-d` | ドライラン（文法チェックのみ） |
| `-g dir` | 出力ディレクトリ（デフォルト: gen/） |
| `-i` | 全セルタイプをidx_is_idとして扱う |
| `-r` | RAM onlyコード生成 |
| `-s` | パースツリー表示 |
| `-t` | ジェネレータデバッグ |
| `-u` | 全セルで一意なIDを割付け |
| `-v` | verbose出力（最適化情報等） |

## A2-verbose.txt — verboseメッセージ

```
SYMBOL: only prototype, unused and undefined cell
load 'PLUGIN.rb'
new through THROUGH_CMD
CPP: cpp_cmd
optimizing celltype: CELLTYPE
optimizing port: CALL_PORT
cell_unique, VMT_useless & skelton_useless optimize
```
