## 概要
Develop環境で環境変数を設定する方法がいくつかあるので、それぞれの設定方法について説明します。

## `.env.local`ファイルの作成
- 参考: https://github.com/bkeepers/dotenv
- 参考: https://qiita.com/__Wata16__/items/d2d3aa21623f8c026d5d

1. `.env.local`ファイルをローカルに作成
- `.env`でもOKだが、bootcampアプリの.git_ignoreに`.env.local`があるのでこちらを使用する

2. `.env.local`ファイルに環境変数を設定
```
TEST_ENV='xxx'
```
3. サーバーを立ち上げる


## direnvのインストール
- 参考: https://qiita.com/kompiro/items/5fc46089247a56243a62
- 参考: https://github.com/direnv/direnv

1. インストール
```
brew install direnv
```

2. shellにhookを追加(以下はzshの場合)
```
export EDITOR=vim(自分が使っているEditorでOK)
eval "$(direnv hook zsh)"
```

6. bootcampディレクトリのアプリケーションルートで次のコマンドを実行すると、`.envrc`ファイルが作成される
- 作成されなかった場合は`touch .envrc`で作成すればOK
- bootcampアプリの`.git_ignore`に`.envrc`設定済み
```
direnv edit .
```

7. `.envrc`に環境変数を記述
```
export TEST_ENV=xxx
```

8. ロードする
```
direnv allow
```

9. サーバーを立ち上げる

## ターミナルで設定

1. ローカルサーバー立ち上げ前にターミナルに設定したい環境変数を設定
```
export ENV_TEST=xxxxxx
```
2. 設定ができているかを以下コマンドで確認
```
echo $ENV_TEST
```

3. サーバーを立ち上げる

### 注意事項
- 同じターミナルで起動したプロセスでは引き継がれるが、永続化されないのでターミナルを閉じると消える

## コマンドごとに都度設定
```
TEST_ENV=xxx TEST_ENV2=xxx bin/dev
```
### 注意事項
- コマンド実行中のプロセスだけに環境変数を渡すので別で立ち上げたプロセス(`bin/rails c`や`bin/rails test`)からはアクセス不可
    - 必要であればコマンドに都度渡す
