# コードレビュー運用ガイド

このファイルは、`/Users/anzai/.codex/worktrees/bd8f/vibe_codeing_test` でコードレビューを依頼・実施する際の共通ルールです。

## 1. 目的
- レビュー時の観点を統一し、見落としを減らす。
- 実装変更と設計/契約/テスト文書の同期漏れを防ぐ。
- 指摘の優先度を揃えて、修正判断を早くする。

## 2. レビュー依頼テンプレート
レビュー依頼時は以下を埋めて共有する。

```md
## レビュー依頼
- 対象: <PR番号 or ブランチ or コミット範囲>
- 変更概要: <何を変えたか>
- 重点確認ポイント: <特に見てほしい点>
- 影響範囲: <Backend / Frontend / 両方>
- 参照したコーディング規約:
  - Backend: `backend/docs/coding/README.md`（対象時）
  - Frontend: `frontend/docs/coding/README.md`（対象時）
- 検証結果:
  - 実行コマンド: <例: uv run pytest / npm test / playwright>
  - 結果: <成功/失敗 + 要約>
- 関連ドキュメント更新:
  - design更新: <有/無 + ファイル>
  - tests更新: <有/無 + ファイル>
  - contracts更新: <有/無 + ファイル>
```

## 3. レビュー観点チェックリスト
### 3.1 バグ・回帰
- 仕様に対して誤動作がないか。
- 既存機能に副作用がないか。
- 例外系/境界値/入力不正時の挙動が妥当か。

### 3.2 コーディング規約準拠（必須）
- 対象領域のコーディング規約をレビュー前に確認しているか。
- 命名、責務分割、レイヤ分離、例外処理、テスト方針が規約に反していないか。

確認先:
- `backend/docs/coding/README.md`
- `frontend/docs/coding/README.md`

### 3.3 契約整合（必須）
- APIやイベント契約の変更がある場合、契約文書が同PRで更新されているか。
- Frontend/Backendの契約差分が明示されているか。

確認先:
- `backend/docs/design/20-contracts.md`
- `frontend/docs/design/20-contracts.md`

### 3.4 テスト妥当性（必須）
- 新規機能に正常系・異常系の観点があるか。
- バグ修正に再発防止テストがあるか。
- 変更範囲に応じてUnit/Integration/E2Eの不足がないか。

確認先:
- `backend/docs/design/70-testing-strategy.md`
- `frontend/docs/design/70-testing-strategy.md`
- `backend/docs/tests/README.md`
- `frontend/docs/tests/README.md`

### 3.5 設計/文書同期
- 仕様変更がある場合、該当設計書が更新されているか。
- 変更履歴や関連リンクが壊れていないか。

確認先:
- `docs/standards/design-doc-standard.md`
- `backend/docs/design/00-overview.md`
- `frontend/docs/design/00-overview.md`

## 4. 指摘の優先度
- `P0`: リリース不可。重大障害・セキュリティ欠陥・データ破壊。
- `P1`: 高優先。機能不全や明確な仕様違反。
- `P2`: 中優先。将来バグ化しやすい実装不備、保守性低下。
- `P3`: 低優先。改善提案、軽微な可読性/一貫性の問題。

## 5. レビュー結果の出力フォーマット
レビュー結果は「指摘を優先度順で先に列挙」する。

```md
## Findings
1. [P1] <タイトル>
   - ファイル: `<path:line>`
   - 問題: <何が問題か>
   - 根拠: <仕様/設計/契約/テスト観点>
   - 修正案: <具体案>

2. [P2] <タイトル>
   - ファイル: `<path:line>`
   - 問題: <何が問題か>
   - 根拠: <仕様/設計/契約/テスト観点>
   - 修正案: <具体案>

## Open Questions
- <前提不足や確認事項>

## Summary
- <全体所見を短く>
```

## 6. 最低運用ルール
- 指摘が0件でも「確認した範囲」と「未確認リスク」を明記する。
- 推測ではなく、差分・実装・テスト・文書を根拠に指摘する。
- 契約変更時は `20-contracts.md` と `70-testing-strategy.md` の同時更新を必須とする。
