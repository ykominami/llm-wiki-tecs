---
title: "TINET+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/tinet+tecs/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, tinet, tcp-ip, network, protocol-stack, toppers, embedded, component]
summary: "TINET（TOPPERS 組込み TCP/IP プロトコルスタック）を TECS でコンポーネント化した TINET+TECS の概要ページ。TCP/IP の各層をコンポーネント化しコンポーネントを結合することでコンフィギュレーションを行う。開発中・未リリース。"
---

# TINET+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tinet+tecs/index.html  
**ステータス**: **開発中（未リリース）**

## 概要（原文）

> TINET+TECS は、「TINET」を TECS でコンポーネント化した組込み向け TCP/IP プロトコルスタックです。コンポーネント化することで、TINET のコンフィグラビリティを向上させています。

> TCP/IP プロトコルの各層をコンポーネント化しており、コンポーネントをそれぞれ結合することでコンフィギュレーションを行なっています。

## アーキテクチャ

- **TCP/IP の各層がコンポーネント** — IPv4/IPv6・TCP・UDP・ARP 等の各プロトコル層を TECS セルとして実装
- **コンポーネント結合によるコンフィギュレーション** — CDL の組上げ記述でプロトコルスタックの構成を定義
- **TINET のコンフィグラビリティ向上** — 元の TINET より柔軟な構成が可能

## TINET について

TINET（TOPPERS Inet）は TOPPERS プロジェクトの組込み向け TCP/IP プロトコルスタック。TINET+TECS はこれを TECS コンポーネントシステムで再実装したもの。

## 備考

- ドキュメントは目次構造が未整備（詳細セクション未記載）
- 未リリースのため実装詳細は未公開
- GitHub: https://github.com/toppers/tecs-docs/blob/master/docs/tinet+tecs/
