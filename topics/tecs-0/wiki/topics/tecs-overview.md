---
title: "TECS 概要"
slug: tecs-overview
category: topics
summary: "TECS（TOPPERS Embedded Component System）の目的・開発背景・アーキテクチャ全体像。TECSコンポーネントモデル・TCD・CDL・実装モデルの4要素の関係。"
tags: [tecs, toppers, overview, component-system, embedded]
confidence: high
volatility: cold
verified: 2026-05-18
created: 2026-05-18
updated: 2026-05-18
aliases: [TOPPERS Embedded Component System]
sources: [raw/articles/2026-05-17-tecs-spec-chap0-chap1-intro.md, raw/articles/2026-05-17-tecs-spec-chap2-component-model.md, raw/articles/2026-05-17-tecs-toppers-embedded-component-system-spec-index.md]
---

# TECS 概要

TECS（TOPPERS Embedded Component System）は NPO 法人 TOPPERS プロジェクト コンポーネント仕様ワーキンググループが開発した、組込みシステム向けソフトウェアコンポーネントシステムである。TOPPERS/ASP カーネルに最適化して設計されているが、他の RTOS でも利用可能。ソフトウェア部品の構成方法と使用方法を静的かつ形式的に規定することで、コンポーネントの再利用性・保守性・接続の透明性を高める。

## 背景と位置づけ

TECS は TOPPERS プロジェクト内のコンポーネント仕様ワーキンググループ（TECS WG）による成果物である。TOPPERS/ASP カーネルとの親和性が高く、TOPPERS 関連の RTOS（ASP3、ATK2、mruby on ev3rt/GR-PEACH など）に対する TECS コンポーネントが提供されている。

**重要な制約**: 仕様書は TOPPERS プロジェクト会員限定の非公開文書（著作権 © 2008 TOPPERS Project）。作成途中の文書であり `【制限】` タグが多数存在する。

## 4つの開発物

TECS 仕様は以下の4要素で構成される：

| 要素 | 内容 |
|------|------|
| **TECSコンポーネントモデル** | セル・セルタイプ・シグニチャ・ポート・結合の概念定義 |
| **TECSコンポーネント図（TCD）** | コンポーネント構造の視覚的記法 |
| **コンポーネント記述言語（CDL）** | 組上げ記述と型定義のための形式言語 |
| **コンポーネント実装モデル** | tecsgen が生成するC言語コードの構造規定 |

## 設計方針

- **静的な生成と結合**: コンポーネントのインスタンス生成と結合はコンパイル時に確定する。実行時の動的な生成・結合は基本的に対象外。
- **関数インタフェース基本**: コンポーネント間通信は関数呼出しを基本とする。RPC（リモートプロシージャコール）により分散環境にも対応。
- **形式的な整合性**: シグニチャにより呼び口と受け口の型整合性を形式的に保証する（意味的整合性は各シグニチャの仕様書が担う）。
- **ROM/RAM 最適化**: 組込み環境を考慮し、属性（読出し専用）はROM配置、内部変数はRAM配置を基本とする。

## ツールチェーン

- **tecsgen**: CDL ファイルから C 言語インタフェースコードを生成する主ツール（Ruby製）
- **tecsmerge**: テンプレートコードのマージ
- **tecsflow**: フロー解析

## 関連記事

- [[tecs-component-model|TECSコンポーネントモデル]] ([TECSコンポーネントモデル](../concepts/tecs-component-model.md)) — セル・シグニチャ・結合の詳細
- [[cdl-language-spec|CDL言語仕様]] ([CDL言語仕様](../concepts/cdl-language-spec.md)) — コンポーネント記述言語の構文
- [[celltype-implementation|セルタイプ実装モデル]] ([セルタイプ実装モデル](celltype-implementation.md)) — tecsgen生成コードの構造
- [[tecsgen-command-reference|tecsgenコマンドリファレンス]] ([tecsgenコマンドリファレンス](../references/tecsgen-command-reference.md)) — コマンドオプション一覧

## Sources

- [TECS仕様書 第0〜1章](../../raw/articles/2026-05-17-tecs-spec-chap0-chap1-intro.md)
- [TECS仕様書 第2章：コンポーネントモデル](../../raw/articles/2026-05-17-tecs-spec-chap2-component-model.md)
- [TECS仕様書 目次](../../raw/articles/2026-05-17-tecs-toppers-embedded-component-system-spec-index.md)
