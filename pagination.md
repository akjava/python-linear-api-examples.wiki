公式:https://developers.linear.app/docs/graphql/working-with-the-graphql-api/pagination
## 表示件数
- **表示される数はデフォルトで50件**
- **最大数は250件**

### first/after
- [paginations_after.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/pagination_after.py)
  - 公式のクエリ
### last/before
- [paginations_before.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/pagination_before.py)
  - first -> last
  - after -> before
  - hasNextPage -> hasPreviousPage