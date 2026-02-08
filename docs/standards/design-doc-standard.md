# 設計ドキュメント標準（Backend / Frontend 共通）

## 1. 目的
- Backend/Frontend の設計書を同じ型で読めるようにし、探索・比較・レビューのコストを下げる。
- 設計追加時にも破綻しない章立て・命名・リンク・更新ルールを定義する。
- 実装/運用/レビューに必要な最小情報セットを明確化する。

## 2. As-Is差分（2026-02-08時点）

| 観点 | Backend | Frontend | 備考 |
| --- | --- | --- | --- |
| 設計ハブ | `backend/docs/design/00-overview.md` | `frontend/docs/design/00-overview.md` | 入口は統一済み |
| 設計粒度 | `00`〜`70` の共通命名 | `00`〜`70` の共通命名 | 章立て統一済み |
| テスト戦略配置 | `design/70-testing-strategy.md` | `design/70-testing-strategy.md` | 全体方針は design 配下 |
| テスト詳細配置 | `docs/tests/README.md`（機能別詳細） | `docs/tests/README.md`（機能別詳細） | 詳細は tests 配下に分離 |

## 3. 標準ディレクトリ構成

```text
<domain>/docs/
  design/
    00-overview.md
    10-architecture.md
    20-contracts.md
    30-data-state-model.md
    40-security.md
    50-non-functional.md
    60-operations.md
    70-testing-strategy.md      # 全体方針（原則・品質ゲート）
  version-diffs/
    README.md                   # バージョン別設計の運用ルール
    vX.Y.Z/                     # 例: v1.0.0
      00-scope.md               # そのバージョンのスコープ
      10-change-plan.md         # 何をどう変更するか
      design/                   # 必要な設計書を配置（任意）
        20-contracts.md
        30-data-state-model.md
  tests/
    README.md                   # 機能別テスト詳細の運用ルール
    <feature>/test-plan.md      # 具体テストケース
```

`<domain>` は `backend` または `frontend`。

## 4. 命名規則
- `NN-name.md` 形式（`NN` は10刻みの2桁固定）。
- Overviewは `00-overview.md`。
- 契約は `20-contracts.md`。
- テスト戦略（基本方針）は `design/70-testing-strategy.md`。
- 機能別テスト詳細は `tests/<feature>/test-plan.md`。

## 5. リンク規約
- ドキュメント間リンクは相対パスのみを使用する。
- `00-overview.md` から全詳細文書（`10`〜`70`）へリンクする。
- 各詳細文書は `00-overview.md` へ逆リンクを持つ。
- `70-testing-strategy.md` は `../tests/README.md` を参照する。
- 設計本文に版間差分を直接書かず、`../version-diffs/README.md` を参照する。
- すべての文書先頭に `related_issues` / `related_prs` を記載する。

## 6. 更新規約
- 実装PRで仕様変更がある場合、該当設計書を同PRで更新する。
- 更新時は `last_updated` と「変更履歴」を必ず更新する。
- 機能別テストケースの追加/変更は `docs/tests/` 配下に記録する。
- バージョンに関わる変更は `docs/version-diffs/` を同PRで更新する。
- バージョンごとに `version-diffs/vX.Y.Z/` を作成し、スコープと変更計画を明記する。
  - 最低必須: `00-scope.md` と `10-change-plan.md`
  - 必要に応じて `design/` 配下に設計書を追加する。

### 6.1 同時更新マトリクス
- 契約変更あり: `20-contracts.md` + `70-testing-strategy.md` + 影響機能の `docs/tests/<feature>/test-plan.md`
- データ/状態変更あり: `30-data-state-model.md` + 影響機能の `docs/tests/<feature>/test-plan.md`
- 非機能変更あり: `50-non-functional.md` + `60-operations.md` + 必要に応じ `70-testing-strategy.md`
- セキュリティ変更あり: `40-security.md` + 影響機能の `docs/tests/<feature>/test-plan.md`
- バージョン設計あり: 影響する設計文書 + `version-diffs/vX.Y.Z/`

## 7. 最小情報セット（必須）
各 design 文書に次を必須で含める。
- 目的とスコープ
- 要求事項（機能/非機能）
- 設計方針
- 構成と責務分割
- 契約/インターフェース
- データ/状態モデル
- セキュリティ設計
- テスト戦略
- 運用・監視
- リリース計画
- リスク・未解決事項
- 変更履歴

テンプレート本体は `docs/templates/design-document-template.md` を参照。
- 版間差分テンプレートは `docs/templates/version-diff-template.md` を参照。

### 7.1 version-diffs 最小情報セット（必須）
- `00-scope.md`: このバージョンの目的、対象、非対象、完了条件
- `10-change-plan.md`: 何をするか、どのように変更するか、移行手順、リスク
- `design/`（任意）: 変更が大きい場合の詳細設計

## 8. 補足
- `design/70-testing-strategy.md`: 基本方針（原則・ゲート・判定基準）
- `tests/`: 機能単位の具体テスト設計（ケース、データ、手順）
- `version-diffs/`: Backend/Frontend 共通のバージョン別設計の正本
