## アタッチメントとは？
Issueに対して、LinkとしてURLを貼ることができます。ただし、まだアルファ段階で名称の変更含めて、今後の大きな改変が有りえます。

attachmentsForURLを使って、URLからリンクを貼っているIssueを探すこともできます。

https://developers.linear.app/docs/graphql/attachments

また、UI操作でカスタマーリクエストに変換可能です。
## Metadata
Linear APIにおけるMetadataを、より詳しく調べた結果
### 任意のキーで、任意の値,boolean,int,float,strを設定可能
### Metadataを取り出すクエリはない。
https://studio.apollographql.com/public/Linear-API/variant/current/schema/reference/objects/Query

ここをMetadataで探したがなかった。

### attachmentはfilterでmetadataを選択できない
https://studio.apollographql.com/public/Linear-API/variant/current/schema/reference/inputs/AttachmentFilter

には、Metadataの項目ないのでエラーになる

## Rich metadata
リッチメタデータとは？
Attachment/Linkをクリックするとモーダルダイアログが出ます。
そこに、表示される内容です。

### title
ダイアログのタイトルとして表示されます。
### messages
- body のみ確認できました。コメントのように縦に表示されます。
- subject,timestampの表示は確認できず
- {subject}等で置き換えるのかと思ったが無理でした。

ただbodyにmarkdownが使えるので、かなりリッチなメッセージを作ることはできます。
### attributes
指定した名前と値は、名前と値の縦のペアで、横方向にリストされます。