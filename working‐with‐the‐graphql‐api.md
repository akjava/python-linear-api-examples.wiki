公式:https://developers.linear.app/docs/graphql/working-with-the-graphql-api

お知らせのページ

## Endpoint/エンドポイント
GraphQLのAPIのURL
```
https://api.linear.app/graphql
```
## Authentication/認証について
### Oauth2
ScriptからOauth2は使いにくい/使えない ので、このExamplesでは使いません。

### Personal API keys
APIキーは、**設定/Security & Access**から作れます。

## Linear SDK
PythonのExampleなので使いません。

## Queries & Mutations
- [intro_queries.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/intro_queries.py) 
## Creating & Editing Issues
- [intro_creating.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/intro_creating.py)
## Accessing images
Personal API Keysでも、画像が表示できると書いてますがやりか方はわかりませんでした。(Queryを発見できず)

ファイルはアップロードはできるが、取得方法は不明。

そしてはっきりしているのは、認証してないユーザーがファイルを閲覧することは不可能

## Fetching updates/更新の取得に関して
リアルタイムでデータを取得する先の注意事項

推奨を守らないと、Rate-Limitで取得に失敗する。又は取得まで時間がすごくかかる。

### 推奨
- webhook使う
- Paginationを上手く使って、最新のものだけ取り出す。
- Filterを使って必要なものだけ取り出す。
### 非推奨
- すべてのデータを取る

Scriptではありませんが、issueだけなら、csv-exportでまとめて取れます。
## Other Example/その他
- [intro_other.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/intro_other.py)
## Archived resources/アーカイブされたリソース
Issueは、削除や完了後設定した期日がたつことで、アーカイブ状態になります。
削除は30日後に消えます。完了したアーカイブは消えない？(未検証)

[intro_archived.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/intro_archived.py) 
  - デフォルトではArchivedされたIssueはリストに含まれません。includeArchived: trueが必要です。

## Support/サポート
不具合の報告などできます。

無料ユーザーでも返事は来ます。
### 事例
- ドキュメントが壊れてたのを報告したら２日ほどで修正が完了したと連絡がありました。


