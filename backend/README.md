# Backend 概要

このディレクトリはバックエンド実装を管理する。

## 最初に読む
設計の全体像とゴールは、まず以下を参照する。

- `docs/design/todo-fastapi-design-overview.md`

## 主要ファイル
- `main.py`: エントリポイント
- `pyproject.toml`: Python プロジェクト設定

## ドキュメント導線
詳細仕様は overview から辿る。個別詳細を直接編集する場合も、先に overview で位置づけを確認する。

- `docs/design/todo-fastapi-design-overview.md`: 全体ゴールと詳細設計への配線
- `docs/design/architecture.md`: アーキテクチャ方針
- `docs/design/api-contract.md`: API契約
- `docs/design/data-model.md`: データモデル
- `docs/design/auth.md`: 認証/認可
- `docs/design/non-functional.md`: 非機能要件
- `docs/design/operations.md`: 運用/監視
- `docs/tests/testing-strategy.md`: テスト戦略

## 運用方針
- 仕様変更時は、実装変更と同時に該当ドキュメントを更新する。
- API 変更時は、フロントエンドとの契約整合を確認する。
