---
title: "tecsflow コマンドリファレンス"
summary: "TECS呼出しフロー解析器 tecsflow のリファレンス。CDLから呼び口→受け口の呼出しフローを静的解析してグラフ/テキスト形式で出力するツール。V1.7.0新機能。"
tags: [tecs, tecsflow, cli, reference, call-flow, analysis, visualization]
category: reference
created: 2026-06-18
updated: 2026-06-18
sources:
  - raw/articles/2026-06-18-tecs-documentation.md
volatility: stable
---

# tecsflow コマンドリファレンス

## 名前

`tecsflow` — TECS 呼出しフロー解析器

CDL からコンポーネント間の呼び口→受け口の呼出しフローを静的解析してグラフまたはテキスト形式で出力するツールです。TECS V1.7.0 で追加されました。ソース: TECS Documentation Chapter 14 (tecscmd-tecsflow)。

## 使用方法

```
tecsflow [OPTION...] CDL-File
```

## 機能

- CDL ファイルを解析し、呼び口から受け口への呼出しフローを追跡
- コンポーネント間の依存グラフを生成
- 静的解析によりデッドコードや未結合呼び口の検出が可能

## 出力形式

| 形式 | 説明 |
|------|------|
| グラフ形式 | DOT言語（Graphviz対応）での出力 |
| テキスト形式 | 人間が読みやすいテキスト出力 |

## See Also

- [[tecsgen-reference|tecsgen コマンドリファレンス]] ([tecsgen-reference](tecsgen-reference.md)) — CDL処理ジェネレータ
- [[tecsmerge-reference|tecsmerge コマンドリファレンス]] ([tecsmerge-reference](tecsmerge-reference.md)) — テンプレートマージャー
- [[plugin-reference|プラグインリファレンス]] ([プラグインリファレンス](plugin-reference.md)) — tecsgenプラグイン
