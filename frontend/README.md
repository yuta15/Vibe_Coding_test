# Frontend 概要

このディレクトリはフロントエンド実装を管理する。

## 主要ファイル
- `package.json`: Node.js プロジェクト設定

## ドキュメント導線
フロントエンドの詳細ルールは `docs` 配下を参照する。

- `docs/design/00-overview.md`: 設計ハブ（最初に読む）
- `docs/design/10-architecture.md`: アーキテクチャ方針
- `docs/design/20-contracts.md`: API/画面インターフェース契約
- `docs/design/30-data-state-model.md`: 状態管理モデル
- `docs/design/40-security.md`: セキュリティ方針
- `docs/design/50-non-functional.md`: 非機能要件
- `docs/design/60-operations.md`: 運用/監視方針
- `docs/design/70-testing-strategy.md`: テスト戦略
- `docs/tests/README.md`: 機能別テスト詳細の運用ルール
- `docs/coding/README.md`: コーディング規約（実装時ルール）
- `docs/security/README.md`: セキュリティ実装補足

## 運用方針
- UI/仕様変更時は、実装変更と同時に該当ドキュメントを更新する。
- バックエンド API 仕様変更を取り込む際は、契約差分を明示して追従する。
