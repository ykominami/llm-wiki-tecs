---
title: "RTOS機能 - RTOS"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\_build\\html\\mruby-on-gr-peach+tecs\\rtos.html"
type: articles
ingested: 2026-06-12
tags: [tecs, mruby, gr-peach, rtos]
summary: "# RTOS機能 - RTOS RTOS機能に関するAPIです． ## 特異メソッド一覧 - RTOS.delay( msec ) - RTOS.usec - RTOS.msec ## 特異メソッド ### RTOS.delay ( msec ) -> nil 指定された時間遅延する （指定された時間後に実行が再開される）． **引数**msec : 遅延時間 (ミリ秒) **戻り値**nil #"
---

# RTOS機能 - RTOS

RTOS機能に関するAPIです．


## 特異メソッド一覧


- RTOS.delay( msec )


- RTOS.usec


- RTOS.msec


## 特異メソッド


### RTOS.delay ( msec ) -> nil

指定された時間遅延する （指定された時間後に実行が再開される）．


**引数**msec : 遅延時間 (ミリ秒)


**戻り値**nil


### RTOS.usec -> Fixnum

性能評価用システム時刻の参照．


**引数**なし


**戻り値**性能評価用システム時刻の現在値 （マイクロ秒）


### RTOS.msec-> Fixnum

システム時刻の参照．


**引数**なし


**戻り値**システム時刻の現在値 （ミリ秒）


rtos_sample.rb

```

```


 
 
 
 
 
 Next 
 Previous
 

 

 
 
 Copyright 2016-2018, TOPPERS Project.

 


 
 
 
 
 Built with Sphinx using a
 
 theme
 
 provided by Read the Docs.