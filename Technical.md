# Technical

## 🛠️ 技術スタック

| 層 | 技術 |
|----|------|
| **フロントエンド** | Astro + htmx |
| **エディタ** | Drawflow (fork) |
| **レイアウト** | dagre |
| **デプロイ** | GitHub Pages |
| **CI/CD** | GitHub Actions |

## 📁 リポジトリ構成

```
agentflow/
├── src/
│   ├── pages/          # Astroページ
│   ├── components/     # UIコンポーネント
│   └── lib/
│       ├── types.ts    # MOISE+ベースデータモデル
│       └── editor.ts   # Drawflow統合
├── public/             # 静的アセット
├── Dockerfile          # Docker構成
├── docker-compose.yml  # Docker Compose
├── nginx.conf          # nginx設定
└── astro.config.mjs    # Astro設定（環境変数対応）
```

## 🚀 デプロイ方法

### Option A: Docker（推奨）
```bash
git clone https://github.com/Frexida/agentflow.git
cd agentflow
docker compose up -d
# http://localhost:8080 でアクセス
```

### Option B: ローカルビルド
```bash
git clone https://github.com/Frexida/agentflow.git
cd agentflow
npm install
npm run build
# dist/ を任意のWebサーバーに配置
```

### Option C: GitHub Pages
- https://frexida.github.io/agentflow/ をそのまま使用

## 🔧 環境変数

| 変数 | デフォルト | 説明 |
|------|-----------|------|
| `SITE_URL` | (なし) | サイトURL |
| `BASE_PATH` | `/agentflow` | ベースパス（self-hostedは`/`） |

## 📊 データモデル（types.ts）

### MOISE+ベース
- **Structural**: Agent, Group, Link
- **Functional**: Goal, Mission（予約）
- **Deontic**: Permission, ResourceLimit, EscalationRule（予約）

### エクスポート形式
OpenClaw `config.yaml` 互換のJSON/YAML
