---
title: "TECS::StructTAG クラスリファレンス（mruby）"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\tecs\\mrubyTECSStruct.rst"
type: articles
ingested: 2026-05-28
tags: [tecs, mruby, struct, class, reference]
summary: "MrubyBridgePlugin が signature の構造体型に合わせて生成する TECS::StructTAG クラス。new()・MEMBER（読み出し）・MEMBER=val（書き込み）の3メソッド。TAGは構造体タグ名に置き換える。"
---

# TECS::StructTAG クラスリファレンス

C 言語の構造体を扱うためのクラス。signature に現れる構造体に合わせて MrubyBridgePlugin により生成される。  
`TAG` の部分は構造体のタグ名に置き換える（例: `TECS::StructMyData`）。

## スーパークラス

`Object`

## クラスメソッド

### `new()`

新しい構造体インスタンスを生成して返す。

## インスタンスメソッド

| メソッド | 説明 |
|---|---|
| `MEMBER` | 構造体メンバの値を読み出す。MEMBER はメンバ名に置き換える。 |
| `MEMBER = val` | 構造体メンバの値を書き込む。MEMBER はメンバ名に置き換える。 |
