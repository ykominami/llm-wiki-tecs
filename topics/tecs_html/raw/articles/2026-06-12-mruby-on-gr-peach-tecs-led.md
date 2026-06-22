---
title: "LED - LED"
source: "E:\\Crepo\\github-toppers\\tecs-docs\\docs\\_build\\html\\mruby-on-gr-peach+tecs\\led.html"
type: articles
ingested: 2026-06-12
tags: [tecs, mruby, gr-peach, led]
summary: "# LED - LED LEDに関するAPIです． ## 特異メソッド一覧 - LED.color = (clr) - LED.off ## シンボル - **clr** 設定できるLEDライトのカラーを表わすシンボル | | シンボル | | :user | | | :red | 赤 | | :green | 緑 | | :blue | 青 ## 特異メソッド ### LED.color = ("
---

# LED - LED

LEDに関するAPIです．


## 特異メソッド一覧


- LED.color = (clr)


- LED.off


## シンボル


- **clr**


設定できるLEDライトのカラーを表わすシンボル


| | シンボル


| | :user


 | 


| | :red


 | 赤


| | :green


 | 緑


| | :blue


 | 青


## 特異メソッド


### LED.color = ( clr ) -> nil

LEDライトのカラーを設定する.
不正の設定値を指定した場合，LEDライトのカラーを変えない．


**引数**`clr` : LEDカラーの設定値 （シンボル）


**戻り値**nil


### LED.off -> nil

LEDをオフにする．


**引数**なし


**戻り値**nil


led_sample.rb

```

```


 
 
 
 
 
 Next 
 Previous
 

 

 
 
 Copyright 2016-2018, TOPPERS Project.

 


 
 
 
 
 Built with Sphinx using a
 
 theme
 
 provided by Read the Docs.