---
title: "TECS仕様書 第0〜1章：表紙・序・概要"
source: "C:/Users/ykomi/Downloads/DL_/_/Chap0/, Chap1/"
type: articles
ingested: 2026-05-17
tags: [tecs, toppers, specification, overview, license, copyright]
summary: "TECS仕様書の第0章（表紙・著作権・免責規定・ステータス）と第1章（概要：名前の由来・開発母体・TOPPERSにおける位置づけ・目標・開発物一覧）。仕様書はTOPPERSプロジェクト会員限定・作成途中であることが明記されている。"
---

# 第0章：表紙・前文

## 00-cover.txt — 表紙

《TECS: TOPPERS Embedded Component System 仕様書》

NPO 法人 TOPPERS プロジェクト
コンポーネント仕様ワーキンググループ編

## 01-incover.txt — 裏表紙

copyright(c) 2008 TOPPERS Project

## 10-preface.txt — 序

《序》

### 著作権と利用条件

本仕様書の著作権は、NPO 法人 TOPPERS プロジェクトに帰属します。

本仕様書は、TOPPERS プロジェクトの会員に限定して公開したものです。
非会員に配布することはできません。また、非会員は本書を参照することはできません。

本書の利用ライセンスについては、未定です。

【制限】改変したものの再配布の際に TECS という名称が利用できるかどうかが問題です。TOPPERS/ASP の仕様書のライセンスに従うことになるでしょう。

### 免責規定

本仕様書の利用により直接的または間接的に生じたいかなる損害にも，上記著作権者およびTOPPERSプロジェクトは責を負いません。

### 本仕様書のステータス

本仕様書は、まだ作成途中です。

---

# 第1章：概要

## 10-1st.txt — TECS 仕様の概要

《TECS 仕様の概要》

### 名前の由来

TECS は TOPPERS Embedded Component System の各単語の頭文字を取ったものです。

### TECS の開発母体

TECS は NPO 法人 TOPPERS プロジェクトコンポーネント仕様ワーキンググループにより開発されました。

### TOPPERS プロジェクトにおける位置づけ

TECS は TOPPERS/ASP カーネルに最適化して設計されています。
ただし、その利用は TOPPERS/ASP カーネルに限定するものではありません。

### 目標・方針

（未記述）

### 開発物

TECS 仕様は、ソフトウェアコンポーネントの構成方法、使用方法を規定します。

- TECS コンポーネントモデル
- TECS コンポーネント図
- TECS コンポーネント記述言語
- TECS コンポーネント実装モデル

### TECS 仕様の概要

TECS コンポーネントは関数インタフェースを基本とするソフトウェア部品です。
TECS コンポーネントは静的な生成と結合を基本とします。
