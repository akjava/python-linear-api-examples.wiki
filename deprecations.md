## 公式
https://developers.linear.app/docs/graphql/working-with-the-graphql-api/deprecations

このページに関するスクリプトはありません。説明だけです。

## バージョンはない
LinearのGraphSQLにはバージョンはない。
## 削除予定(deprecated)
Schemeの@Deprecatedで、英語で理由もかいてある

また、レスポンスのdeprecationsにメッセージが入る。

2025年2月10日時点では
- Query
  - attachmentIssue -> attachmentsForURL
  - comment.issueId -> comment.id or comment.hash
  - projectUpdateInteraction -> x
  - projectUpdateInteractions -> x
- Mutation  
  - TODO たくさんありました。

## 追加
https://linear.app/changelog

更新情報で、最後の方のまとめのAPI欄に詳細が書かれています。