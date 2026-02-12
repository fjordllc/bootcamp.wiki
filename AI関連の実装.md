Open AIやGeminiなどのllmモデルの違いを吸収するために[ruby_llm](https://rubyllm.com/) gemを使っているので、これ経由でつかってください。（現状Open AIのAPIを使っています）

Open AIのAccess Tokenは`OPEN_AI_ACCESS_TOKEN`という環境変数に設定されていることを前提として作られているのでローカルで使うときはこの環境変数にAccess Tokenを設定してください。（環境変数の設定については`dotenv-rails` gemをつかってください）

Open AIのAPIは有料なのでローカルで使う必要がある場合は @komagata まで連絡ください。こっそり一時的なキーをお伝えします。