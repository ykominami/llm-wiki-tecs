---
title: "TECS 拡張コンポーネント（TLSF / TINET）"
category: topics
tags: [tecs, tlsf, tinet, memory-allocator, tcp-ip, network, dynamic-memory, real-time, protocol-stack]
summary: "TLSF（O(1) 動的メモリアロケータ）と TINET（TCP/IP スタック）の TECS コンポーネント化まとめ。TLSF は mruby マルチVM での独立ヒープ管理に使用。TINET は開発中・未リリース。"
confidence: medium
volatility: warm
verified: 2026-06-11
created: 2026-05-06
updated: 2026-05-06
sources: [raw/articles/2026-05-06-tlsf-tecs-index.md, raw/articles/2026-05-06-tinet-tecs-index.md]
---

# TECS 拡張コンポーネント（TLSF / TINET）

TECS の RTOS 連携以外の拡張コンポーネント群。動的メモリ管理（TLSF）と TCP/IP ネットワーク（TINET）を提供する。

## TLSF + TECS

### TLSF とは

**TLSF = Two-Level Segregated Fit**

リアルタイムシステム向けに設計された動的メモリアロケータ。

| 特性 | 値 |
|------|---|
| メモリ確保時間 | O(1)（確定的） |
| メモリ解放時間 | O(1)（確定的） |
| フラグメンテーション | 少ない |
| 設計目標 | リアルタイム組み込みシステム |

### TECS コンポーネント化の特徴

| 特性 | 内容 |
|------|------|
| **ヒープ領域** | TLSF コンポーネントの内部変数（Variable）として保持 |
| **タスク独立性** | タスクごとに独立したメモリ管理が可能 |
| **共有時の注意** | 複数タスクで同一コンポーネントを共有する場合は排他制御が必要 |
| **TECS 実装** | CDL のセルタイプ記述でコンポーネント化 |

### 使用例：mruby マルチ VM

TECS V1.5.0 以降、mruby-on-ev3rt+tecs-package-beta2.0.1 以降で使用:

```
mruby VM1 ←→ TLSF Cell 1 (独立ヒープ)
mruby VM2 ←→ TLSF Cell 2 (独立ヒープ)
mruby VM3 ←→ TLSF Cell 3 (独立ヒープ)
```

各 mruby VM インスタンスに TLSF コンポーネントを個別に割り当て、VM 間のヒープ干渉を完全に排除する。

### ドキュメント状態

詳細セクションは「to be filled in」（未記載）。基本的な使用方法とアーキテクチャのみドキュメント化済み。

---

## TINET + TECS

### TINET とは

TINET は TOPPERS プロジェクトが提供する TCP/IP スタック。TINET+TECS はそれを TECS コンポーネントとして再構成したもの。

### アーキテクチャ

TCP/IP の各レイヤをそれぞれ TECS コンポーネントとして実装:

```
アプリケーション層
    ↕ (TECS 呼び口・受け口)
TCP / UDP 層
    ↕ (TECS 呼び口・受け口)
IP 層
    ↕ (TECS 呼び口・受け口)
デバイスドライバ層
```

CDL の組上げ記述でプロトコルスタック全体の構成を宣言的に記述できる。

### 開発状態

**未リリース・開発中**。ドキュメントも詳細未記載（「to be filled in」）。

| 状態 | 内容 |
|------|------|
| コンポーネント化設計 | 完了 |
| 実装 | 開発中 |
| リリース | 未定 |
| ドキュメント | 最小限のみ |

## 比較

| 拡張コンポーネント | 状態 | 主な用途 |
|-------------|------|---------|
| **TLSF+TECS** | リリース済 | mruby マルチVM・リアルタイムメモリ管理 |
| **TINET+TECS** | 開発中 | TCP/IP ネットワーク通信 |

## See Also

- [[tecs-overview]] — TECS の全体概要
- [[mruby-integration]] — mruby マルチVM での TLSF 活用
- [[rtos-integration]] — RTOS（ASP3/ATK2）連携
- [[cdl-language]] — CDL のアロケータ記述
