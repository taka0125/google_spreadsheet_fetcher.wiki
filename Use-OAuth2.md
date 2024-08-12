https://github.com/taka0125/google_spreadsheet_fetcher/tree/main/samples/oauth2

# GCPプロジェクトを作成し、設定をする

## 1. Google Sheets API を有効にする

## 2. 認証情報 > 認証情報を作成 > OAuth クライアントID

- アプリケーションの種類
  - `ウェブアプリケーション`
- 名前
  - `任意`
- 承認済みのリダイレクト URI
  - `http://localhost:8080/oauth2callback`

![screenshot1](https://user-images.githubusercontent.com/154242/205441321-01ce5d55-fd13-49db-8606-256d8399c639.png)

## 3. クライアントID・クライアントシークレットをJSONでダウンロード

後程、`client_secrets_file` に設定する

# `oauth_server.ru` を設置する

OAuthのリダイレクトを受け付けるサーバ用の設定

## Gemfile

```
source "https://rubygems.org"

gem 'google_spreadsheet_fetcher'
gem 'rack'
gem 'rackup'
gem 'rack-session'
```

## Rack

```ruby
require 'bundler'
Bundler.require

GoogleSpreadsheetFetcher.configure do |config|
  config.client_secrets_file = 'path_to_client_secret.json' # クライアント情報の保管場所
  config.credential_store_file = 'path_to_client_secret.json' # アクセストークンの保管場所
  config.user_id = 'sample'
end

app = GoogleSpreadsheetFetcher::Authorizer::Oauth2::RackApplication.new

use Rack::Session::Cookie, app.cookie_settings(secret: SecureRandom.hex(64))
run app
```

## Rails

```ruby
require_relative "config/environment"

GoogleSpreadsheetFetcher.configure do |config|
  config.client_secrets_file = 'path_to_client_secret.json' # クライアント情報の保管場所
  config.credential_store_file = 'path_to_client_secret.json' # アクセストークンの保管場所
  config.user_id = 'sample'
end

app = GoogleSpreadsheetFetcher::Authorizer::Oauth2::RackApplication.new

use Rack::Session::Cookie, app.cookie_settings(secret: SecureRandom.hex(64))
run app
```

# OAuthのリダイレクトを受け付けるサーバを立ち上げる

```
bundle exec rackup oauth_server.ru -p 8080
```

# http://localhost:8080/authorize を開く

OAuthのフローが開始される

# `credential_store_file` の場所にアクセストークンなどが保存される

# APIを実行する

```ruby
GoogleSpreadsheetFetcher.configure do |config|
  config.client_secrets_file = 'path_to_client_secret.json' # クライアント情報の保管場所
  config.credential_store_file = 'path_to_client_secret.json' # アクセストークンの保管場所
  config.user_id = 'sample'

  # デフォルトで設定されるので未指定でも良い
  config.authorizer = ::GoogleSpreadsheetFetcher::Authorizer::Oauth2::Authorizer.new
end

sheet_key = 'example_sheet_id'

fetcher = GoogleSpreadsheetFetcher::Fetcher.new(sheet_key, GoogleSpreadsheetFetcher.config.user_id)

pp fetcher.fetch_all_rows_by!(index: 0)
```