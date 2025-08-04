# WireMock 設定ファイルベース起動ガイド

## 📁 ディレクトリ構造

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
└── wiremock-hands-on.md    # ハンズオンガイド
```

## 🚀 起動方法

```bash
# ファイルベース設定でWireMockを起動
docker compose up -d

# 起動確認
curl http://localhost:8080/__admin/health
```

## 📋 初期設定されるAPI一覧

### 基本API
- `GET /api/hello` - Hello World API
- `GET /api/users` - ユーザー一覧取得
- `GET /api/users/{id}` - 特定ユーザー取得
- `POST /api/users` - ユーザー作成

### エラーテスト用API
- `GET /api/users/9999` - 404エラー
- `POST /api/error-test` - 500エラー
- `GET /api/admin/secret` - 401エラー

### パフォーマンステスト用API
- `GET /api/slow` - 2秒遅延API
- `GET /api/random-delay` - 1-3秒ランダム遅延API

## 🧪 動作確認

```bash
# 基本API
curl http://localhost:8080/api/hello | jq
curl http://localhost:8080/api/users | jq
curl http://localhost:8080/api/users/123 | jq

# エラーテスト
curl http://localhost:8080/api/users/9999 | jq
curl -X POST http://localhost:8080/api/error-test | jq

# パフォーマンステスト
time curl http://localhost:8080/api/slow | jq
time curl http://localhost:8080/api/random-delay | jq
```

## 🔄 WireMockの特別なディレクトリについて

### 🗂️ WireMockが自動スキャンする特別なディレクトリ

WireMockは起動時に特定のディレクトリを自動的にスキャンし、設定を読み込みます：

#### 1. `mappings/` ディレクトリ（マッピング定義）
- **機能**: リクエスト-レスポンスのマッピングルールを定義
- **形式**: `.json` ファイル
- **自動読み込み**: 起動時に全ての .json ファイルを自動スキャン
- **永続性**: ✅ コンテナ削除後も保持される
- **読み込み順序**: ファイル名順（例：01-xxx.json, 02-yyy.json）

#### 2. `__files/` ディレクトリ（レスポンスファイル）
- **機能**: レスポンスボディのファイルを格納
- **参照方法**: マッピングの `bodyFileName` で指定
- **対応形式**: JSON, XML, HTML, テキストファイルなど
- **永続性**: ✅ コンテナ削除後も保持される

### マッピングの永続化について

### ファイルベースマッピング（永続）
- `mappings/` ディレクトリ内のJSONファイルで定義
- コンテナを削除・再作成しても設定が保持される
- 起動時に自動的に読み込まれる

### Admin API経由のマッピング（一時的）
- Admin API（`/__admin/mappings`）で追加したマッピング
- コンテナを削除すると消失する
- 開発中の一時的なテスト用途に最適

### 設定の追加・変更方法

1. **ファイルベース（推奨）**: `mappings/` ディレクトリにJSONファイルを追加
2. **Admin API**: ハンズオンガイドのように実行時に追加

## ⚠️ 注意事項

- ファイル名は実行順序を制御するため番号を付ける（例：01-xxx.json）
- JSONファイルは単一マッピングまたは複数マッピング配列の両方をサポート
- 重複するIDがある場合は後から読み込まれたものが優先される
- `priority` が設定されている場合は数値の小さいものが優先される