# AgentFlow v2 設計ドキュメント一覧

v2開発にあたり、以下の8ドキュメントを作成完了。

## PM担当（鬼畜）

| ドキュメント | ファイル | 説明 |
|-------------|----------|------|
| システム機能構成図 | [SYSTEM_ARCHITECTURE.md](../docs/SYSTEM_ARCHITECTURE.md) | 全体構成、フロントエンド/バックエンド構成、データフロー |
| ER図 | [ER_DIAGRAM.md](../docs/ER_DIAGRAM.md) | エンティティ関連図、テーブル定義、インデックス |
| 外部I/F仕様書 | [EXTERNAL_INTERFACE.md](../docs/EXTERNAL_INTERFACE.md) | OpenClaw Gateway連携、WebSocket + JSON-RPC 2.0 |
| バッチ処理設計書 | [BATCH_PROCESSING.md](../docs/BATCH_PROCESSING.md) | ポーリング処理、履歴クリーンアップ |

## nix担当

| ドキュメント | ファイル | 説明 |
|-------------|----------|------|
| インフラ構成図 | [01_infrastructure.md](../docs/01_infrastructure.md) | SaaS/セルフホスト両モード、デプロイ構成 |
| ミドルウェア設定書 | [02_middleware.md](../docs/02_middleware.md) | Next.js, Drizzle, React Flow, Tailwind設定 |
| DB設計書 | [03_database.md](../docs/03_database.md) | Drizzleスキーマ、SQLite/PostgreSQL両対応 |
| クラス・メソッド定義書 | [04_class_method.md](../docs/04_class_method.md) | 型定義、Zustandストア、APIルート |

## 関連ドキュメント

| ドキュメント | ファイル | 説明 |
|-------------|----------|------|
| V2アーキテクチャ | [V2_ARCHITECTURE.md](../docs/V2_ARCHITECTURE.md) | スタック選定、ディレクトリ構成 |
| V2マイルストーン | [V2_MILESTONES.md](../docs/V2_MILESTONES.md) | 開発スケジュール |
| V2画面設計 | [V2_SCREEN_DESIGN.md](../docs/V2_SCREEN_DESIGN.md) | ワイヤーフレーム |
| V2技術選定 | [V2_TECH_SELECTION.md](../docs/V2_TECH_SELECTION.md) | ライブラリ選定理由 |

## ステータス

- **作成日**: 2026-02-18
- **レビュー**: 相互レビュー完了
- **承認**: leith18 CEO承認済み
- **開発着手**: GO
