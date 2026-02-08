# Versioned Design Template (`version-diffs/vX.Y.Z/`)

## ディレクトリ構成
```text
<domain>/docs/version-diffs/vX.Y.Z/
  00-scope.md
  10-change-plan.md
  design/                       # 必要な場合のみ
    20-contracts.md
    30-data-state-model.md
```

## `00-scope.md` テンプレート
```markdown
# vX.Y.Z Scope

## 1. 目的
- このバージョンで達成する目的

## 2. 対象
- 対象機能
- 対象コンポーネント

## 3. 非対象
- 今回含めない機能
- 次期バージョンへ送る項目

## 4. 完了条件（DoD）
- リリース判定に必要な条件
- 必須テスト条件

## 5. 関連ドキュメント
- `../../design/00-overview.md`
- `<関連設計書>`

## 6. 変更履歴
| 日付 | 変更者 | 変更内容 | 関連Issue/PR |
| --- | --- | --- | --- |
| YYYY-MM-DD | <name> | <summary> | <link> |
```

## `10-change-plan.md` テンプレート
```markdown
# vX.Y.Z Change Plan

## 1. 何をするか
| ID | 種別 | 変更タイトル | 概要 | 関連設計 | 対応PR/Issue |
| --- | --- | --- | --- | --- | --- |
| CHG-001 | 機能追加 | <title> | <summary> | <path> | <link> |
| CHG-002 | バグ修正 | <title> | <summary> | <path> | <link> |

## 2. どのように変更するか
- 設計変更方針
- 実装手順（段階適用）
- ロールバック方針

## 3. 影響範囲
- 契約影響（API/イベント）
- データ影響（スキーマ/移行）
- 運用影響（監視/手順）

## 4. 移行計画
- 事前作業
- リリース手順
- 事後確認

## 5. リスクと対策
- リスク
- 緩和策

## 6. 未解決事項
- Open Questions
```
