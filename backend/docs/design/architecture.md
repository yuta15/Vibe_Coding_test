# Architecture

## 1. この文書の役割
- `overview.md` のゴールを実装可能にするため、構成と責務分離のルールを定義する。
- 機能追加時に「どこへ実装するか」を迷わない状態を作る。

## 2. 設計方針（固定事項）
- 依存方向は `router -> service -> repository` の一方向に固定する。
- ルーティング層はHTTP入出力に専念し、業務ロジックを持たない。
- サービス層はユースケースを表現し、外部I/O実装の詳細を知らない。
- リポジトリ層は永続化の責務を持ち、API契約の都合を持ち込まない。
- 共通関心事（設定、例外、ログ）は `core` に集約する。

## 3. 標準ディレクトリ
```text
backend/app/
  api/            # Router
  services/       # Use case
  repositories/   # Persistence
  schemas/        # DTO
  db/             # ORM model / session
  core/           # config / exception / logging
```

## 4. 変更容易性のルール
- レイヤをまたぐ直接参照を禁止する（例: router から db model を直接操作しない）。
- DTO（`schemas`）とORMモデル（`db`）を分離し、外部契約の変更を局所化する。
- FastAPI Depends で実装差し替え可能にし、テストダブルを注入しやすくする。

## 5. 拡張時チェックリスト
- 新規機能は `service` にユースケース単位で追加したか。
- API仕様変更がある場合、`api-contract.md` を先に更新したか。
- 永続化変更がある場合、`data-model.md` とマイグレーション計画を更新したか。
