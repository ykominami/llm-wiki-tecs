---
title: "ボタン - Battery"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\_build\\html\\mruby-on-ev3rt+tecs\\button.html"
type: articles
ingested: 2026-06-12
tags: [tecs, mruby, ev3rt, button]
summary: "# ボタン - Battery ボタンに関するAPIです． ## 特異メソッド一覧 - Button[button].pressed? ## シンボル - **button** ボタンを表わすシンボル | | シンボル | | :left | 左ボタン | | :right | 右ボタン | | :up | 上ボタン | | :down | 下ボタン | | :enter | 中央ボタン | | "
---

# ボタン - Battery

ボタンに関するAPIです．


## 特異メソッド一覧


- Button[button].pressed?


## シンボル


- **button**


ボタンを表わすシンボル


| | シンボル


| | :left


 | 左ボタン


| | :right


 | 右ボタン


| | :up


 | 上ボタン


| | :down


 | 下ボタン


| | :enter


 | 中央ボタン


| | :back


 | 戻るボタン


## 特異メソッド


### Button[ button ].pressed? -> bool

ボタンの押下状態を取得する．
不正のボタン番号を指定した場合，常に `false` を返す （エラーログが出力される）．


**引数**なし


**戻り値**`true` 押されている状態


`false` 押されていない状態


button_sample.rb

```

```


 
 
 
 
 
 Next 
 Previous
 

 

 
 
 Copyright 2016-2018, TOPPERS Project.

 


 
 
 
 
 Built with Sphinx using a
 
 theme
 
 provided by Read the Docs.