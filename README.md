# WireMock ハンズオンプロジェクト

このプロジェクトは、WireMockを実際に動かしながら学習できるハンズオン環境です。

## 🚀 クイックスタート

```bash
# WireMockサーバーを起動（ファイルベース設定自動読み込み）
docker compose up -d

# 起動確認
curl http://localhost:8080/__admin/health

# 初期設定されたAPIをテスト
curl http://localhost:8080/api/hello | jq
curl http://localhost:8080/api/users | jq
```

## 📁 プロジェクト構造

```
wiremock-pra/
├── docker-compose.yml      # Docker設定
├── mappings/               # マッピング設定ファイル
│   ├── 01-hello-world.json
│   ├── 02-users-api.json
│   ├── 03-error-handling.json
│   └── 04-performance-test.json
├── __files/                # レスポンスファイル
│   └── users-list.json
├── SETUP.md                # 詳細セットアップガイド
├── wiremock-hands-on.md    # ハンズオンガイド
└── README.md               # このファイル
```

## 🔧 WireMockの特別なディレクトリについて

### 🗂️ 自動スキャンされる特別なディレクトリ

WireMockは起動時に以下のディレクトリを**自動的にスキャン**し、設定を読み込みます：

#### 1. `mappings/` ディレクトリ（マッピング定義）

**役割**: どのリクエストに対して、どのレスポンスを返すかのルールを定義

**特徴**:
- 起動時に `.json` ファイルを自動スキャン・読み込み
- ファイル名順で読み込み（01-xxx.json → 02-yyy.json）
- 単一マッピングまたは複数マッピング配列に対応
- コンテナ削除後も永続化

**マッピングファイル例**:
```json
{
  "name": "Hello World API",
  "request": {
    "method": "GET",
    "url": "/api/hello"
  },
  "response": {
    "status": 200,
    "headers": {
      "Content-Type": "application/json"
    },
    "body": "{\"message\": \"Hello, WireMock!\"}"
  }
}
```

#### 2. `__files/` ディレクトリ（レスポンスファイル）

**役割**: レスポンスボディとして使用するファイルを格納

**特徴**:
- マッピングの `bodyFileName` で参照
- JSON, XML, HTML, テキストファイルなど対応
- 大きなレスポンスデータの管理に便利
- コンテナ削除後も永続化

**使用例**:
```json
{
  "name": "Get User List",
  "request": {
    "method": "GET",
    "url": "/api/users"
  },
  "response": {
    "status": 200,
    "headers": {
      "Content-Type": "application/json"
    },
    "bodyFileName": "users-list.json"  // __files/users-list.json を参照
  }
}
```

### 📂 Docker設定での自動マウント

```yaml
services:
  wiremock:
    image: wiremock/wiremock:latest
    volumes:
      - ./mappings:/home/wiremock/mappings    # ローカル → コンテナ内の特別ディレクトリ
      - ./__files:/home/wiremock/__files      # ローカル → コンテナ内の特別ディレクトリ
```

## 🔄 マッピングの種類と永続性

### ファイルベースマッピング（永続）✅
- `mappings/` ディレクトリのJSONファイルで定義
- **起動時に自動読み込み**
- コンテナ削除・再作成しても保持
- 本番運用や継続的な開発に最適

### Admin API経由のマッピング（一時的）❌
- `curl -X POST http://localhost:8080/__admin/mappings` で追加
- **コンテナ削除で消失**
- 開発中の実験・テストに最適

## 📋 初期設定されるAPI一覧

### 基本API
- `GET /api/hello` - Hello World API
- `GET /api/users` - ユーザー一覧取得（__filesから読み込み）
- `GET /api/users/{id}` - 特定ユーザー取得（動的パラメータ）
- `POST /api/users` - ユーザー作成

### エラーハンドリングAPI
- `GET /api/users/9999` - 404エラー
- `POST /api/error-test` - 500エラー
- `GET /api/admin/secret` - 401エラー

### パフォーマンステストAPI
- `GET /api/slow` - 2秒固定遅延
- `GET /api/random-delay` - 1-3秒ランダム遅延

## 🧪 動作確認

```bash
# 基本API
curl http://localhost:8080/api/hello | jq
curl http://localhost:8080/api/users | jq
curl http://localhost:8080/api/users/123 | jq

# エラーテスト
curl http://localhost:8080/api/users/9999 | jq  # 404
curl -X POST http://localhost:8080/api/error-test | jq  # 500

# パフォーマンステスト
time curl http://localhost:8080/api/slow | jq  # 2秒遅延
time curl http://localhost:8080/api/random-delay | jq  # ランダム遅延

# Admin API
curl http://localhost:8080/__admin/mappings | jq  # 全マッピング確認
curl http://localhost:8080/__admin/requests | jq  # リクエスト履歴
```

## 📚 学習リソース

1. **[SETUP.md](./SETUP.md)** - 詳細セットアップガイド
2. **[wiremock-hands-on.md](./wiremock-hands-on.md)** - 実践ハンズオンガイド
3. **mappings/** - サンプルマッピングファイル
4. **[WireMock公式ドキュメント](https://wiremock.org/docs/)**

## ⚠️ 重要なポイント

### マッピングファイルの注意事項
- IDフィールドは省略可能（自動生成される）
- ファイル名に番号を付けて読み込み順序を制御
- JSON構文エラーがあると起動失敗

### ディレクトリ名の重要性
- `mappings/` と `__files/` は**WireMockが特別に認識する名前**
- 他の名前では自動読み込みされない
- Docker マウント設定でこれらのディレクトリを正しくマップする必要がある

## 🛠️ トラブルシューティング

```bash
# WireMockログ確認
docker compose logs wiremock

# コンテナ再起動
docker compose down
docker compose up -d

# マッピング確認
curl http://localhost:8080/__admin/mappings | jq '.mappings | length'
```

---

**Happy Mocking! 🎭**

WireMockの特別なディレクトリを活用して、効率的な開発環境を構築しましょう！