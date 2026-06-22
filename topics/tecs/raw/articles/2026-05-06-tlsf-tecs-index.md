---
title: "TLSF+TECS ドキュメント概要"
source: "https://tecs-docs.readthedocs.io/ja/latest/tlsf+tecs/index.html"
type: articles
ingested: 2026-05-06
tags: [tecs, tlsf, memory-allocator, dynamic-memory, real-time, heap, mruby, multi-vm, toppers, embedded]
summary: "TLSF（Two-Level Segregated Fit）動的メモリアロケータを TECS でコンポーネント化した TLSF+TECS の概要。TLSF コンポーネントは内部変数として独自のヒープ領域を保持しタスク毎に独立したメモリ管理が可能。mruby マルチVM（ev3rt+tecs-package-beta2.0.1以降）での使用例あり。"
---

# TLSF+TECS ドキュメント概要

**URL**: https://tecs-docs.readthedocs.io/ja/latest/tlsf+tecs/index.html  
**TLSF 公式**: http://www.gii.upv.es/tlsf/

## 概要（原文）

> TLSF+TECS は、「TLSF」を TECS でコンポーネント化した動的メモリアロケータです。

> TLSF コンポーネントは、内部変数として独自のヒープ領域を保持しているため、タスク毎に独立してメモリ管理を行えます。

> ただし、複数のタスクで同時に同じ TLSF コンポーネントを使用する場合は、排他制御が必要です。

## TLSF について

**TLSF = Two-Level Segregated Fit**

リアルタイムシステム向けに設計された動的メモリアロケータ。O(1) の確保・解放時間を保証し、フラグメンテーションが少ない。

## アーキテクチャ上の特性

| 特性 | 内容 |
|------|------|
| **ヒープ領域** | TLSF コンポーネントの内部変数として保持 |
| **タスク独立性** | タスクごとに独立したメモリ管理が可能 |
| **共有時の制約** | 複数タスクで同一コンポーネントを使用する場合は排他制御が必要 |
| **TECS 実装** | CDL のセルタイプ記述でコンポーネント化 |

## 使用例

- **mruby マルチ VM** — mruby-on-ev3rt+tecs-package-beta2.0.1 以降で使用
  - 各 mruby VM のヒープ領域を TLSF コンポーネントで独立管理
  - TECS V1.5.0 の新機能「TLSF アロケータと mruby のマルチ VM 対応」に対応

## 備考

- ドキュメントは詳細セクション未記載（「課題: to be filled in」あり）
- GitHub: https://github.com/toppers/tecs-docs/blob/master/docs/tlsf+tecs/
