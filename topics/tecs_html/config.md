---
title: "TECS HTML Build ドキュメント"
description: "TECS 公式ドキュメント HTML ビルド（tecs-docs）のナレッジベース。CDL リファレンス・実装リファレンス・SPCref・TCD リファレンス・ASP3/ATK2 ドキュメントを収録。"
created: 2026-06-12
freshness_threshold: 60
---

# TECS HTML Build Wiki

## Scope

tecs-docs リポジトリ（`E:\Crepo\github-toppers\tecs-docs`）の HTML ビルド出力を取り込んだウィキ。
CDL 言語リファレンス・実装リファレンス・TCD・SPCref・各プラットフォーム（ASP3/ATK2/mruby/TINET/TLSF）ドキュメントを対象とする。

ソースディレクトリ: `E:\Crepo\github-toppers\tecs-docs\docs\_build\html`

## Source Categories

| ディレクトリ | 内容 | ファイル数 |
|-------------|------|---------|
| `tecs/` | CDLref・IMPref・SPCref・TCDref・Plugin 等 | ~35 |
| `asp3/` | ASP3+TECS カーネルオブジェクト | ~13 |
| `atk2+tecs/` | ATK2+TECS | ~8 |
| `mruby-on-ev3rt+tecs/` | mruby on EV3RT+TECS | ~14 |
| `mruby-on-gr-peach+tecs/` | mruby on GR-PEACH+TECS | ~5 |
| `tinet+tecs/` | TINET+TECS | ~1 |
| `tlsf+tecs/` | TLSF+TECS | ~1 |

## Conventions

- raw/articles/ にカテゴリ別で格納
- タグ: `tecs`, `cdl`, `implementation`, `asp3`, `atk2`, `mruby` 等を使用
- ソースパス: `source:` フィールドに HTML ファイルの絶対パスを記録
