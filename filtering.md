公式:https://developers.linear.app/docs/graphql/working-with-the-graphql-api/filtering

このページは、Pagingとならぶ重要な要素のFilteringについて説明です。

まだアルファ段階で仕様が固まってないようです。(例:0かnullかが、項目によって違ったりします。)変更はあるので、動かなくなることがあるかも

最後のExampleクエリ以外は、2025年2月9日時点では、すべてそのままで動きました。（該当するデータがなければ結果は空ですが)

## 比較演算子(comparison operators)
### 文字列・数字・日付
| GraphSQL | Python |説明|
| -- | -- | -- |
| `eq` | `==` | 等しい|
| `neq` | `!=`  | 等しくない                                                                        |
| `in`  | in | リストに含まれる |
| `nin` | not in | リストに含まれない |
### 数字・日付
| GraphSQL | Python |説明|
| -- | -- | -- |
| `lt` | `<` | 小さい|
| `lte` | `<=`  | 同じか小さい                                                                        |
| `gt`  | > | 大きい |
| `gte` | >= | 同じか大きい |
### 文字列

| GraphQL | Python | 説明                                                                                                                                        |
|---|---|---|
| `eqIgnoreCase` | `==` (`.lower()` を使用) | Case insensitive eq (大文字・小文字を区別しない等価比較。Python では `.lower()` などで文字列を小文字に変換してから `==` で比較)                |
| `neqIgnoreCase` | `!=` (`.lower()` を使用) | Case insensitive neq (大文字・小文字を区別しない非等価比較。Python では `.lower()` などで文字列を小文字に変換してから `!=` で比較)             |
| `startsWith` | `.startswith()` | Starts with the given value (指定された文字列で始まるかどうかを比較。Python では文字列の `.startswith()` メソッドを使用)                                  |
| `notStartsWith` | `not .startswith()` | Doesn't start with the given value (指定された文字列で始まらないかどうかを比較。Python では `not string.startswith()` のように否定形を使用)                  |
| `endsWith` | `.endswith()` | Ends with the given value (指定された文字列で終わるかどうかを比較。Python では文字列の `.endswith()` メソッドを使用)                                    |
| `notEndsWith` | `not .endswith()` | Doesn't end with the given value (指定された文字列で終わらないかどうかを比較。Python では `not string.endswith()` のように否定形を使用)                     |
| `contains` | `in` | Contains the given value (指定された文字列を含むかどうかを比較。Python では `in` 演算子を使用)                                                                  |
| `notContains` | `not in` | Doesn't contain the given value (指定された文字列を含まないかどうかを比較。Python では `not in` 演算子を使用)                                                           |
| `containsIgnoreCase` | `in` (`.lower()` を使用) | Case insensitive contains (大文字・小文字を区別しない包含比較。Python では `.lower()` などで文字列を小文字に変換してから `in` で比較)                      |
| `notContainsIgnoreCase` | `not in` (`.lower()` を使用) | Case insensitive notContains (大文字・小文字を区別しない非包含比較。Python では `.lower()` などで文字列を小文字に変換してから `not in` で比較)                   |
