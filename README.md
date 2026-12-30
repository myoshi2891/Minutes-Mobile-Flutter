# MinutesMobile Flutter

iPhone と Android スマートフォンだけで会議を録音し、アプリ自身は端末の外へデータを送らずに文字起こしまで行う議事録アプリ。PC/Web 版 Minutes の原則（Recording is Source of Truth / Zero External Data Egress）をスマートフォンへ移植する。別々に作っていた iOS 版と Android 版を、1 つの Flutter アプリに置き換える後継である。

## 現在の状態

- 要件定義の 4 文書と、基本設計の 7 文書の初版（2026-12-30）。
- 詳細設計・Flutter のプロジェクト・アプリは未着手。
- 詳細設計の前に、実機での試作を行う。順番は [基本設計書の索引](docs/02-basic-design/README.md) の §6 に、オーナーの決定で残っているもの（アプリ ID の値など）は同 §5.1 にまとめた。最初に確かめるのは、手元の Android が日本語の音声ファイルを端末内で認識できるか（OQ-05）である。結果によって MVP の範囲が変わる。

## 対象

| 項目 | 内容 |
| --- | --- |
| iPhone | iOS 27.2 以上 |
| Android スマートフォン | Android 14 以上 |
| 配布 | 自分の端末への導入だけ（ストアでは配布しない） |
| MVP | 録音・保存・割り込みへの対応・復旧・確定後の文字起こし・書き出し。AI 要約と手動ノートは次の段階 |

## ドキュメント

- [docs/README.md](docs/README.md) — 文書の索引・ディレクトリ規約・要件 ID の体系・オーナー決定
- [要件定義書](docs/01-requirements/requirements.md)
- [セキュリティ・プライバシー要件](docs/01-requirements/security-requirements.md)
- [テスト要件](docs/01-requirements/test-requirements.md)
- [依存・ライセンス・費用の台帳](docs/01-requirements/dependencies-and-costs.md)
- [基本設計書](docs/02-basic-design/README.md) — 構成・保存・録音・文字起こし・書き出し・画面・開発環境の 7 文書の索引
