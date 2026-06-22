---
title: "CDL シグニチャ記述 — 詳細リファレンス"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\CDLref_signature.rst"
type: articles
ingested: 2026-05-19
tags: [tecs, cdl, signature, callback, context, deviate, specifier]
summary: "CDL シグニチャ記述の詳細リファレンス。callback/context/deviate 指定子の構文と意味。コールバック逆結合の条件、コンテキスト（task/non-task/any）の指定方法、逸脱指定子の用途。関数個数0のシグニチャが表す意味（結合関係があるが関数呼び出しなし）も含む。"
---

# CDL シグニチャ記述 — 詳細リファレンス

**ソース**: `E:\Crepo\github-toppers\tecs-docs\docs\tecs\CDLref_signature.rst`

## 基本構文

```tecs-cdl
signature sInputOutput {
   ER  setOutput( [in]int8_t val );       // in 基本指定子
   ER  getInput( [out]int8_t *val );      // out 基本指定子
   ER  noParameter( void );               // 引数なし
};
```

- `signature` キーワード＋シグニチャ名（慣習: `s` で始める）
- `{`, `}` 内に `;` 区切りで0個以上の関数頭部
- 関数個数が0の場合: コンポーネント間に関係があるが実際の関数呼び出しはない（スループラグイン不適用）

## 指定子

### callback 指定子
- コールバックに用いられるシグニチャであることを示す
- 対応付けられた受け口から呼び口への**逆結合**が可能になる
- 通常の結合も使用可能

### context 指定子
シグニチャが使用されるコンテキストを指定:
- `"task"` — タスク部（デフォルト）
- `"non-task"` — 非タスク部（割り込みハンドラ等）
- `"any"` — 両コンテキスト可

```tecs-cdl
[context( "task" )]
  signature sSignature {
};
```

> 注意: tecsgen はこの指定に基づく検査を行わない。設計者・利用者へのメモ。

### deviate 指定子
逸脱（TECS の規則に従わない特殊なシグニチャであること）を示す。
