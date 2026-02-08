---
doc_id: DOC-FE-020
status: Draft
owner: frontend-team
last_updated: 2026-02-08
scope: Frontend
related_docs:
  - ./00-overview.md
  - ./10-architecture.md
  - ./30-data-state-model.md
  - ../../../backend/docs/design/20-contracts.md
  - ./70-testing-strategy.md
related_issues:
  - <to-be-filled>
related_prs:
  - <to-be-filled>
---

# Frontend Contracts

## 1. 目的とスコープ（必須）
> 必須理由: Backend/Frontend間の契約整合を維持する。
- API I/F、エラー契約、バージョン互換方針を管理する。

## 2. 契約/インターフェース（必須）
> 必須理由: 変更影響を明示し、破壊的変更を制御する。
- 連携API一覧
- リクエスト/レスポンス項目
- エラー形式（`code`, `message`, `details`, `request_id`）
- 後方互換ルール

## 3. 変更時ルール（必須）
> 必須理由: 契約変更漏れによる障害を防ぐ。
- 契約変更時は `./70-testing-strategy.md` を同時更新する。
- Backend契約との差分をPRで明示する。

## 4. 関連リンク
- [Overview](./00-overview.md)
- [Backend API Contract](../../../backend/docs/design/20-contracts.md)
- [Testing Strategy](./70-testing-strategy.md)

## 5. 変更履歴（必須）
> 必須理由: 契約の変更経緯を追跡可能にする。
| 日付 | 変更者 | 変更内容 | 関連Issue/PR |
| --- | --- | --- | --- |
| 2026-02-08 | codex | 初版作成 | <to-be-filled> |
