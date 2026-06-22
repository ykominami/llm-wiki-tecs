# References Index

> Reference materials — CDL syntax reference, API specs, command references

Last updated: 2026-05-29

## Contents

| File | Summary | Tags | Updated |
|------|---------|------|---------|
| [external-resources.md](external-resources.md) | TECS 関連の公式・参考リンク集。TECS WG ホームページ・TOPPERS カンファレンス資料・CodeZine 入門記事・開発ブログ・ET2010 適用事例 PDF の5リソース。 | tecs, toppers, tecs-wg, reference, links | 2026-05-06 |
| [plugins.md](plugins.md) | tecsgen プラグイン全リファレンス。MrubyBridgePlugin 詳細（CDL記述・引数・型対応）追加。C2TECSBridgePlugin・MrubyInfoBridgePlugin・RepeatCellPlugin/RepeatJoinPlugin の詳細を含む。6カテゴリ16プラグインのカタログ。 | tecs, tecsgen, plugin, rpc, mruby, c2tecs, repeat | 2026-05-28 |
| [tecsgen-commands.md](tecsgen-commands.md) | TECS ツールチェーン3コマンドの完全リファレンス。tecsgen（全18オプション・出力ファイル・環境変数）、tecsmerge（マージキーワード詳細・制限事項）、tecsflow（Makefile例・3パート出力形式）。 | tecs, tecsgen, tecsmerge, tecsflow, cli | 2026-05-28 |
| [cdl-naming-conventions.md](cdl-naming-conventions.md) | CDL 名前付け規則。シグニチャ（s/si/sn）・セルタイプ（t）・セル・呼び口（c）・受け口（e）の接頭文字、キャメルケース、型情報（p_/pk_/ppk_）、グローバル名生成規則。 | tecs, cdl, naming, convention | 2026-05-28 |
| [mruby-api.md](mruby-api.md) | MrubyBridgePlugin が生成する mruby クラスの API リファレンス。TECS::*Pointer クラス群（new/self[nth]/value/length/to_s/from_s）、TECS::StructTAG（new/MEMBER getter/setter）。 | tecs, mruby, pointer, struct, api | 2026-05-28 |
| [cdl-signature-examples.md](cdl-signature-examples.md) | CDL シグニチャの完全構文例集。基本形・oneway・size_is/string・send/receive・nullable・callback・context・ASP3実例（sTask/sSemaphore）・セルタイプ組み合わせスニペット。 | tecs, cdl, signature, example, syntax, asp3 | 2026-06-08 |

## Recent Changes

- 2026-05-06: Created — external-resources.md
- 2026-05-06: Created — plugins.md
- 2026-05-06: Created — tecsgen-commands.md
- 2026-05-28: Updated — plugins.md (MrubyBridgePlugin 詳細追加)
- 2026-05-28: Updated — tecsgen-commands.md (全18オプション・環境変数・Makefile例追加)
- 2026-05-28: Created — cdl-naming-conventions.md
- 2026-05-28: Created — mruby-api.md
