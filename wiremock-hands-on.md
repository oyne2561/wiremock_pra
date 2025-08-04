# WireMock ハンズオン実践ガイド

## 📖 jqコマンドについて

このガイドでは、JSONレスポンスを見やすく整形・抽出するために`jq`コマンドを使用します。

### 基本的な使い方：
- `| jq` : JSONを整形して表示
- `| jq '.property'` : 特定のプロパティを抽出
- `| jq '.array[]'` : 配列の各要素を展開
- `| jq '.array[] | {key1: .key1, key2: .key2}'` : 必要なフィールドのみ抽出して新しいオブジェクト作成

## 🚀 環境準備

### 1. WireMockサーバーの起動

```bash
# 現在のディレクトリでWireMockを起動（ファイルベース設定含む）
docker compose up -d

# 起動確認
curl http://localhost:8080/__admin/health
# 期待結果: {"status":"UP"}
```

💡 **ファイルベース設定について**  
このプロジェクトでは `mappings/` ディレクトリに初期APIが設定済みです：
- Hello World API
- ユーザー管理API
- エラーハンドリングAPI
- パフォーマンステストAPI

詳細は `SETUP.md` を参照してください。

### 2. 初期状態の確認

```bash
# 現在のマッピング一覧を確認（ファイルベース設定が読み込み済み）
curl http://localhost:8080/__admin/mappings | jq

# サーバー情報を確認
curl http://localhost:8080/__admin/info | jq
```

### 3. 初期設定されたAPIのテスト

```bash
# Hello World API
curl http://localhost:8080/api/hello | jq

# ユーザー一覧API
curl http://localhost:8080/api/users | jq

# 特定ユーザーAPI（動的パラメータ）
curl http://localhost:8080/api/users/123 | jq

# エラーテスト
curl http://localhost:8080/api/users/9999 | jq  # 404エラー
curl -X POST http://localhost:8080/api/error-test | jq  # 500エラー

# パフォーマンステスト
time curl http://localhost:8080/api/slow | jq  # 2秒遅延
time curl http://localhost:8080/api/random-delay | jq  # ランダム遅延
```

---

## 📝 基本的なマッピング登録

### 4. 最初のシンプルなマッピングを作成

```bash
# Hello World API を登録
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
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
      "body": "{\"message\": \"Hello, WireMock!\", \"timestamp\": \"2024-01-01T00:00:00Z\"}"
    }
  }'

# 動作確認
curl http://localhost:8080/api/hello | jq
```

### 5. ユーザー情報取得APIを作成

```bash
# 固定ユーザー情報API
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Get User 123",
    "request": {
      "method": "GET",
      "url": "/api/users/123"
    },
    "response": {
      "status": 200,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"id\": 123, \"name\": \"田中太郎\", \"email\": \"tanaka@example.com\", \"department\": \"開発部\"}"
    }
  }'

# 動作確認
curl http://localhost:8080/api/users/123 | jq
```

### 6. 登録されたマッピングを確認

```bash
# 全マッピング一覧を表示
# jq '.mappings[]': mappings配列の各要素を展開
# jq '| {id: .id, name: .name, ...}': 必要なフィールドのみ抽出して新しいオブジェクト作成
curl http://localhost:8080/__admin/mappings | jq '.mappings[] | {id: .id, name: .name, method: .request.method, url: .request.url}'

# 特定の名前のマッピングIDを取得
curl http://localhost:8080/__admin/mappings | jq -r '.mappings[] | select(.name == "Hello World API") | .id'

# 特定のマッピングの詳細を確認（実際のUUIDに置き換えて実行）
# 例: curl http://localhost:8080/__admin/mappings/a30f5e78-c2c6-4347-9b89-e29ee09a9b2d | jq
# 実際のIDを確認してから実行してください
curl http://localhost:8080/__admin/mappings | jq '.mappings[0]'
```

---

## 🔄 動的なマッピング

### 7. 動的URLパラメータ対応

```bash
# 任意のユーザーIDに対応するAPI
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Get Any User",
    "request": {
      "method": "GET",
      "urlPattern": "/api/users/([0-9]+)"
    },
    "response": {
      "status": 200,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"id\": {{request.pathSegments.[2]}}, \"name\": \"ユーザー{{request.pathSegments.[2]}}\", \"email\": \"user{{request.pathSegments.[2]}}@example.com\"}"
    }
  }'

# 動作確認（複数の異なるIDで）
curl http://localhost:8080/api/users/456 | jq
curl http://localhost:8080/api/users/789 | jq
curl http://localhost:8080/api/users/999 | jq
```

### 8. POSTリクエストの処理

```bash
# ユーザー作成API
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Create User",
    "request": {
      "method": "POST",
      "url": "/api/users",
      "headers": {
        "Content-Type": {
          "equalTo": "application/json"
        }
      },
      "bodyPatterns": [
        {
          "matchesJsonPath": "$.name"
        },
        {
          "matchesJsonPath": "$.email"
        }
      ]
    },
    "response": {
      "status": 201,
      "headers": {
        "Content-Type": "application/json",
        "Location": "/api/users/{{randomValue length=6 type='NUMERIC'}}"
      },
      "body": "{\"id\": {{randomValue length=6 type='NUMERIC'}}, \"name\": \"{{jsonPath request.body '$.name'}}\", \"email\": \"{{jsonPath request.body '$.email'}}\", \"created_at\": \"{{now}}\"}"
    }
  }'

# 動作確認
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "新規ユーザー", "email": "newuser@example.com"}' | jq
```

---

## 🔍 リクエスト履歴とデバッグ

### 9. リクエスト履歴の確認

```bash
# これまでのリクエスト履歴を確認
# jq '.requests[]': requests配列の各要素を展開
# jq '| {method: .method, url: .url, timestamp: .loggedDate}': 必要な情報のみ抽出
curl http://localhost:8080/__admin/requests | jq '.requests[] | {method: .method, url: .url, timestamp: .loggedDate}'

# 最新5件のリクエストのみ表示
# jq '.requests[]': requests配列の各要素を展開
# jq '| {method: .method, url: .url}': メソッドとURLのみ抽出
curl "http://localhost:8080/__admin/requests?limit=5" | jq '.requests[] | {method: .method, url: .url}'
```

### 10. 存在しないエンドポイントをテスト

```bash
# 存在しないエンドポイントにアクセス
curl http://localhost:8080/api/nonexistent

# マッチしなかったリクエストを確認
curl http://localhost:8080/__admin/requests/unmatched | jq
```

---

## ⚠️ エラーハンドリング

### 11. 404エラーの設定

```bash
# 404エラーのシミュレーション
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "User Not Found",
    "request": {
      "method": "GET",
      "urlPattern": "/api/users/999[0-9]+"
    },
    "response": {
      "status": 404,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"error\": \"User not found\", \"code\": \"USER_NOT_FOUND\", \"message\": \"指定されたユーザーは存在しません\"}"
    }
  }'

# 動作確認
curl http://localhost:8080/api/users/9999 | jq
```

### 12. 500エラーの設定

```bash
# サーバーエラーのシミュレーション
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Server Error",
    "request": {
      "method": "POST",
      "url": "/api/users/error-test"
    },
    "response": {
      "status": 500,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"error\": \"Internal Server Error\", \"timestamp\": \"{{now}}\", \"path\": \"/api/users/error-test\"}"
    }
  }'

# 動作確認
curl -X POST http://localhost:8080/api/users/error-test | jq
```

---

## ⏱️ パフォーマンステスト

### 13. レスポンス遅延の設定

```bash
# 遅延のあるAPI（2秒固定）
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Slow API",
    "request": {
      "method": "GET",
      "url": "/api/slow"
    },
    "response": {
      "status": 200,
      "fixedDelayMilliseconds": 2000,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"message\": \"2秒後に返されるレスポンス\", \"delay\": \"2000ms\"}"
    }
  }'

# 動作確認（時間を測定）
# time: コマンドの実行時間を測定
time curl http://localhost:8080/api/slow | jq
```

### 14. ランダム遅延の設定

```bash
# ランダム遅延API（1-3秒）
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Random Delay API",
    "request": {
      "method": "GET",
      "url": "/api/random-delay"
    },
    "response": {
      "status": 200,
      "delayDistribution": {
        "type": "uniform",
        "lower": 1000,
        "upper": 3000
      },
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"message\": \"ランダム遅延レスポンス\", \"delay\": \"1-3秒\"}"
    }
  }'

# 動作確認（複数回実行して遅延を体感）
# time: 実行時間測定（毎回異なる遅延時間になる）
time curl http://localhost:8080/api/random-delay | jq
time curl http://localhost:8080/api/random-delay | jq
time curl http://localhost:8080/api/random-delay | jq
```

---

## 🔄 ステートフル機能

### 15. シナリオベースの状態管理

```bash
# シナリオリセット
curl -X POST http://localhost:8080/__admin/scenarios/reset

# ログイン前状態の設定
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Login Required",
    "scenarioName": "user-session",
    "requiredScenarioState": "Started",
    "request": {
      "method": "GET",
      "url": "/api/profile"
    },
    "response": {
      "status": 401,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"error\": \"Unauthorized\", \"message\": \"ログインが必要です\"}"
    }
  }'

# ログイン処理の設定
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Login Success",
    "scenarioName": "user-session",
    "requiredScenarioState": "Started",
    "newScenarioState": "LoggedIn",
    "request": {
      "method": "POST",
      "url": "/api/login"
    },
    "response": {
      "status": 200,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"token\": \"{{randomValue length=32}}\", \"message\": \"ログイン成功\"}"
    }
  }'

# ログイン後のプロフィール取得
curl -X POST http://localhost:8080/__admin/mappings \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Profile After Login",
    "scenarioName": "user-session",
    "requiredScenarioState": "LoggedIn",
    "request": {
      "method": "GET",
      "url": "/api/profile"
    },
    "response": {
      "status": 200,
      "headers": {
        "Content-Type": "application/json"
      },
      "body": "{\"username\": \"testuser\", \"email\": \"test@example.com\", \"last_login\": \"{{now}}\"}"
    }
  }'
```

### 16. ステートフルシナリオのテスト

```bash
# 1. ログイン前のプロフィールアクセス（401エラー）
echo "=== ログイン前のプロフィールアクセス ==="
curl http://localhost:8080/api/profile | jq

# 2. ログイン実行
echo "=== ログイン実行 ==="
curl -X POST http://localhost:8080/api/login | jq

# 3. ログイン後のプロフィールアクセス（成功）
echo "=== ログイン後のプロフィールアクセス ==="
curl http://localhost:8080/api/profile | jq

# 4. シナリオの状態確認
echo "=== シナリオ状態確認 ==="
curl http://localhost:8080/__admin/scenarios | jq
```

---

## 📊 マッピング管理

### 17. 現在のマッピング一覧

```bash
# 簡潔なマッピング一覧
echo "=== 現在のマッピング一覧 ==="
curl http://localhost:8080/__admin/mappings | jq '.mappings[] | {
  id: .id,
  name: .name,
  method: .request.method,
  url: (.request.url // .request.urlPattern),
  status: .response.status
}'
```

### 18. 特定のマッピングの更新

```bash
# マッピングを更新（実際のUUIDに置き換えて実行）
# 例: curl -X PUT http://localhost:8080/__admin/mappings/a30f5e78-c2c6-4347-9b89-e29ee09a9b2d \
# 実際のIDを確認してから実行してください
curl -X PUT http://localhost:8080/__admin/mappings/{MAPPING_UUID} \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Hello World API",
    "request": {
      "method": "GET",
      "url": "/api/hello"
    },
    "response": {
      "status": 200,
      "headers": {
        "Content-Type": "application/json",
        "X-Updated": "true"
      },
      "body": "{\"message\": \"Hello, Updated WireMock!\", \"timestamp\": \"{{now}}\", \"version\": 2}"
    }
  }'

# 更新確認
curl http://localhost:8080/api/hello | jq
```

### 19. 特定のマッピングの削除

```bash
# マッピングを削除（実際のUUIDに置き換えて実行）
# 例: curl -X DELETE http://localhost:8080/__admin/mappings/2d6d456f-82ee-49f4-8801-597d98f9c409
# 実際のIDを確認してから実行してください
curl -X DELETE http://localhost:8080/__admin/mappings/{MAPPING_UUID}

# 削除確認（404が返される）
curl http://localhost:8080/api/slow
```

---

## 🧹 リセットとクリーンアップ

### 20. リクエスト履歴のクリア

```bash
# リクエスト履歴をクリア
curl -X DELETE http://localhost:8080/__admin/requests

# クリア確認
curl http://localhost:8080/__admin/requests | jq '.requests | length'
```

### 21. 全マッピングのリセット

```bash
# すべてのマッピングを削除
curl -X POST http://localhost:8080/__admin/reset

# リセット確認
curl http://localhost:8080/__admin/mappings | jq '.mappings | length'

# 削除されたAPIが動作しないことを確認
curl http://localhost:8080/api/hello
curl http://localhost:8080/api/users/123
```

---

## 🎯 最終確認

### 22. サーバー状態の確認

```bash
# サーバーの健康状態
curl http://localhost:8080/__admin/health | jq

# サーバー情報
curl http://localhost:8080/__admin/info | jq

# 現在の設定
curl http://localhost:8080/__admin/settings | jq
```

### 23. サーバーの停止

```bash
# WireMockサーバーを停止
docker compose down

# 停止確認
curl http://localhost:8080/__admin/health 2>/dev/null || echo "サーバーが正常に停止されました"
```
