# 概要

- BootcampアプリをOAuth2 Providerとして利用し、クライアントアプリからのログインとAPIアクセスを確認する流れをまとめました
- 以下のPRを参考にしつつ追記&整理しています
    - https://github.com/fjordllc/bootcamp/pull/8250
# 必要なもの
- Bootcampアプリ(OAuth Provider)
- クライアントアプリ(doorkeeper-client)
  - [doorkeeper-client](https://github.com/MikotoMakizuru/doorkeeper-client) をcloneして立ち上げる
  - ポートはなんでも良いがここでは3001とする
- API確認ツール(いずれか)
  - `curl`
  - [Talend API Tester](https://chromewebstore.google.com/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=ja)
    - Chrome拡張機能でAPIの検証に便利なツール

# セットアップ
## 1. クライアント準備

```bash
git clone https://github.com/MikotoMakizuru/doorkeeper-client
cd doorkeeper-client
```

`.env` を作成し、以下を設定する。

```env
DOORKEEPER_APP_ID=""
DOORKEEPER_APP_SECRET=""
DOORKEEPER_APP_URL="http://localhost:3000"
```

## 2. OAuthアプリ作成(Bootcamp側)

FBCアプリを立ち上げ、管理者でログインし、「OAuth2 Provider」から新規アプリを作成する。

```bash
# Bootcamp
bin/rails s
```

### 管理者メニューのサイドバーからアクセス

<img width="900" alt="411245973-98c45106-0b01-4059-8d3e-dbc8d5bc405e" src="https://github.com/user-attachments/assets/29624303-4ee0-49ef-b45b-4f6edd62fb27" />

### 一覧画面 > アプリケーション追加ボタンを押す

<img width="900" alt="411246063-62c3e225-a7ec-4cd0-a835-ae50f280774e" src="https://github.com/user-attachments/assets/03767bcd-5cff-4474-a7c3-8a7a4381474f" />

### 新規作成画面で入力

<img width="1552" height="987" alt="411246095-777ebc10-910c-4196-b060-3b4f220c2a59" src="https://github.com/user-attachments/assets/9c2183c3-5818-47e5-a322-323a74050e13" />


| 項目           | 内容                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------------ |
| Name         | doorkeeper-client                                                                                            |
| Redirect URL | [http://localhost:3001/users/auth/doorkeeper/callback](http://localhost:3001/users/auth/doorkeeper/callback) |
| Confidential | 有効                                                                                                           |
| Scopes       | read write                                                                                                   |

- クライアント(doorkeeper-client)とサーバー(FBC)のScopesが不一致だと`invalid_scope`エラーになるため合わせておく
- クライアント(doorkeeper-client)側は`config/initializers/devise.rb`を修正する
```rb
 config.omniauth :doorkeeper,
                  ENV["DOORKEEPER_APP_ID"],
                  ENV["DOORKEEPER_APP_SECRET"],
                  scope: "read write", #ここをサーバー側と合わせる
                  strategy_class: OmniAuth::Strategies::Doorkeeper

```

作成後、Application IDとSecretを`.env`に設定する。

```env
DOORKEEPER_APP_ID="取得したApplication ID"
DOORKEEPER_APP_SECRET="取得したSecret"
```

## 3. クライアント(doorkeeper-client)側のアプリサーバーを起動

```bash
bin/rails s -p 3001
```

## 4. OAuthログイン確認

1. [http://localhost:3001](http://localhost:3001) にアクセスする
2. 「BootCampログイン」をクリックする

<img width="800" alt="スクリーンショット 2026-04-19 22 12 39" src="https://github.com/user-attachments/assets/8ae6d349-b074-412f-bf0c-ab16c2a75e1e" />

3. Bootcampのログイン画面に遷移することを確認する
4. Bootcampで任意のユーザーでログインを行う
5. [http://localhost:3001](http://localhost:3001) に再度アクセスし、2.と同様に「BootCampログイン」をクリックする
6. 認可画面で「承認」を選択する

<img width="800" alt="スクリーンショット 2026-04-19 22 12 46" src="https://github.com/user-attachments/assets/4bdae9ad-3bc4-4408-adec-50eba389a14d" />

7. クライアント側でログイン状態になれば成功。
8. `rails console`を起動し、`User.all`を実行してログインしたユーザが存在していることを確認

# API検証
## 1. アクセストークン確認

セットアップ後、クライアント側で以下を実行する。

```ruby
User.find_by(name: 'kimura').doorkeeper_access_token
```

## 2. API動作確認
- `Talend API Tester`または`curl`のどちらかで検証可能する
-　サンプルとしてコメントのCRUDをチェックする
### コメント一覧（GET）
#### curl

```bash
curl -X GET "http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546" \
  -H "Authorization: Bearer {TOKEN}"
```

#### Talend API Tester

- Method: GET
- URL: [http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546](http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546)
- Headers:

  - Authorization: Bearer {TOKEN}
- 「SEND」を押下


![スクリーンショット 2025-03-25 1 08 47](https://github.com/user-attachments/assets/262c41a7-a35e-4b43-bc31-8014b3f98897)

### コメント作成（POST）

#### curl

```bash
curl -X POST "http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "comment": {
      "description": "sample comment"
    }
  }'
```


#### Talend API Tester

- Method: POST
- URL: [http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546](http://localhost:3000/api/comments?commentable_type=Report&commentable_id=701335546)
- Headers:

  - Authorization: Bearer {TOKEN}
  - Content-Type: application/json
- Body:

```json
{
  "comment": {
    "description": "sample comment"
  }
}
```

- 「SEND」を押下


![スクリーンショット 2025-03-25 1 54 01](https://github.com/user-attachments/assets/3cb09c71-8906-4b01-aa7f-2da73892c03c)

### コメント更新（PATCH）

#### curl

```bash
curl -X PATCH "http://localhost:3000/api/comments/{COMMENT_ID}" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "update"
  }'
```

---

#### Talend API Tester

- Method: PATCH
- URL: [[http://localhost:3000/api/comments/{COMMENT_ID}](http://localhost:3000/api/comments/%7BCOMMENT_ID%7D)](http://localhost:3000/api/comments/{COMMENT_ID})
- Headers:

  - Authorization: Bearer {TOKEN}
  - Content-Type: application/json
- Body:

```json
{
  "description": "update"
}
```

- 「SEND」を押下


![スクリーンショット 2025-03-25 1 56 02](https://github.com/user-attachments/assets/73b4e401-f27c-432a-bcd4-7689db127c23)


### コメント削除（DELETE）

#### curl

```bash
curl -X DELETE "[http://localhost:3000/api/comments/{COMMENT_ID}](http://localhost:3000/api/comments/%7BCOMMENT_ID%7D)" \
  -H "Authorization: Bearer {TOKEN}"
```

---

#### Talend API Tester

- Method: DELETE
- URL: [http://localhost:3000/api/comments/{COMMENT_ID}](http://localhost:3000/api/comments/{COMMENT_ID})
- Headers:

  - Authorization: Bearer {TOKEN}
- 「SEND」を押下

![スクリーンショット 2025-03-25 1 57 17](https://github.com/user-attachments/assets/d440da74-2c38-4217-9d80-d841b51c9995)
