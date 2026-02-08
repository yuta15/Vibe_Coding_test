---
doc_id: DOC-FE-010
status: Draft
owner: frontend-team
last_updated: 2026-02-08
scope: Frontend
related_docs:
  - ./00-overview.md
  - ./20-contracts.md
  - ./30-data-state-model.md
  - ./70-testing-strategy.md
related_issues:
  - <to-be-filled>
related_prs:
  - <to-be-filled>
---

# Frontend Architecture

## 1. 目的とスコープ（必須）
> 必須理由: 構成と責務分割を固定し、変更容易性を担保する。
- 画面、状態管理、API連携、共通UI基盤の責務を定義する。

## 2. 構成と責務分割（必須）
> 必須理由: レイヤ逸脱を防ぎ、実装位置を明確化する。
- `presentation`: 画面表示とイベントハンドリング
- `application`: ユースケース調停
- `infrastructure`: APIクライアント・外部連携
- `shared`: 共通部品/ユーティリティ

## 3. 依存ルール（必須）
> 必須理由: 循環依存と密結合を防ぐ。
- `presentation -> application -> infrastructure` の一方向依存
- API呼び出しを画面層へ直接記述しない

## 4. 関連リンク
- [Overview](./00-overview.md)
- [Contracts](./20-contracts.md)
- [Testing Strategy](./70-testing-strategy.md)

## 5. 変更履歴（必須）
> 必須理由: 意思決定の履歴を残す。
| 日付 | 変更者 | 変更内容 | 関連Issue/PR |
| --- | --- | --- | --- |
| 2026-02-08 | codex | 初版作成 | <to-be-filled> |
