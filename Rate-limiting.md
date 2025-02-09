このページにはクエリは含まれていません。ただの解説になります。
## 公式
https://developers.linear.app/docs/graphql/working-with-the-graphql-api/rate-limiting

ユーザーの公平性のため時間単位のAPIのアクセス数には、制限があります。これは変更されることがある。

[Leaky bucket アルゴリズム](https://ja.wikipedia.org/wiki/%E3%83%AA%E3%83%BC%E3%82%AD%E3%83%BC%E3%83%90%E3%82%B1%E3%83%83%E3%83%88)を使っている。

ただし、一時的に超える場合は、相談可能らしい。

## API利用制限を避けるには
### Polling(定期的な問い合わせは避ける)
更新情報が欲しい場合は、webhookを使うべき
### 不要なデータをとらない
Filteringを使って、必要最低限のデータだけ取るべき
### 表示順を変える
デフォルトの作成日順ではなく、更新日順を使えば必要なデータを取れることがある
### 自分でクエリを書くといい
SDKなどのツールを使う場合、デフォルトで必要以上の項目を取得する場合がある。
## API request limits
レスポンスの 以下のヘッダーでわかる
- X-RateLimit-Requests-Limit - 1時間で使える回数
- X-RateLimit-Requests-Remaining - 残り回数
- X-RateLimit-Requests-Reset - リセットされる時間
### API keyとOauthでは異なる
- API key 1,500
- Oauth 500
- Unauthenticated 60 (どうやってrequestするか不明)
### Queries and Mutations
先程の全体呼び出し回数とは別に、個別に特定のQueryやMutationで呼び出す回数に制限がある。
### API request complexity limits
- 複雑なAPIより出しほど、制限がかかるようにもなっている。
- 独自の計算方法がある。[公式ドキュメント](https://developers.linear.app/docs/graphql/working-with-the-graphql-api/rate-limiting#understanding-query-complexity)を参照
### Handling rate limited errors
レートエラーになると、400番台のエラーが返ってるそうだ。

現在このスクリプトはエラーが変えると、そのままレスポンスを出力しています。
