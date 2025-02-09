## 公式
https://developers.linear.app/docs/graphql/working-with-the-graphql-api/filtering

このページは、Pagingとならぶ重要な要素のFilteringについて説明です。

まだアルファ段階で仕様が固まってないようです。(例:0かnullかが、項目によって違ったりします。)変更はあるので、動かなくなることがあるかも

最後のExampleクエリ以外は、2025年2月9日時点では、すべてそのままで動きました。（該当するデータがなければ結果は空ですが)

### Example
[filtering.py](https://github.com/akjava/python-linear-api-examples/blob/main/examples/api/filtering.py)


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
| `eqIgnoreCase` | `==` (`.lower()` を使用) | 大文字・小文字を区別しない等価比較。Python では `.lower()` などで文字列を小文字に変換してから `==` で比較                |
| `neqIgnoreCase` | `!=` (`.lower()` を使用) | 大文字・小文字を区別しない非等価比較。Python では `.lower()` などで文字列を小文字に変換してから `!=` で比較             |
| `startsWith` | `.startswith()` | 指定された文字列で始まるかどうかを比較。Python では文字列の `.startswith()` メソッドを使用                                  |
| `notStartsWith` | `not .startswith()` | 指定された文字列で始まらないかどうかを比較。Python では `not string.startswith()` のように否定形を使用                  |
| `endsWith` | `.endswith()` | 指定された文字列で終わるかどうかを比較。Python では文字列の `.endswith()` メソッドを使用                                    |
| `notEndsWith` | `not .endswith()` | 指定された文字列で終わらないかどうかを比較。Python では `not string.endswith()` のように否定形を使用                     |
| `contains` | `in` | 指定された文字列を含むかどうかを比較。Python では `in` 演算子を使用                                                                  |
| `notContains` | `not in` | 指定された文字列を含まないかどうかを比較。Python では `not in` 演算子を使用                                                           |
| `containsIgnoreCase` | `in` (`.lower()` を使用) | 大文字・小文字を区別しない包含比較。Python では `.lower()` などで文字列を小文字に変換してから `in` で比較                      |
| `notContainsIgnoreCase` | `not in` (`.lower()` を使用) | 大文字・小文字を区別しない非包含比較。Python では `.lower()` などで文字列を小文字に変換してから `not in` で比較                   |
## 論理演算子(Logical operators)
デフォルトはAndになります。
Orにする場合、or: [{...},{...}]とかなりややこしくなる。
## 関係でフィルター(Filtering by relationship)
- 特定のプロパティーの値に絞ることもできる。
- 複数あるなかのいずれかが、該当するかフィルターすることもできる
- ``every``を使うことで、いずれかではなく、すべて・つまり、１つだけのものをフィルター可能
## 相対時間でフィルター可能
- [ISO 8601 durations](https://en.wikipedia.org/wiki/ISO_8601#Durations)に基づく

**基本的な例:**

*   **P1Y**: 1年
*   **P1M**: 1ヶ月
*   **P1D**: 1日
*   **PT1H**: 1時間
*   **PT1M**: 1分
*   **PT1S**: 1秒

**複合的な例:**

*   **P1Y2M3D**: 1年2ヶ月3日
*   **PT1H2M3S**: 1時間2分3秒
*   **P1Y2M3DT1H2M3S**: 1年2ヶ月3日と1時間2分3秒
*   **P1DT12H**: 1日と12時間
*   **P1MT2H**: 1ヶ月と2時間

**小数点を含む例:**

*   **PT0.5S**: 0.5秒 (0.5 seconds)
*   **PT1.5H**: 1.5時間 (1.5 hours)

## Examples

- "John"から始まる名前の人が率いるプロジェクトの中の、ラベルが"Bug"か"Defect"の課題を取得
- 自分に割り当てられた(assign)課題の中で、コメントに👍がついている物を取得
- 自分が作成した課題の中で、ここ２週間で終わったものを取得
- 現在進行中のプロジェクト(通常 **In Progress**)の中で、Estimate(見積もり)の値が0である作業中(通常 **In Progress**)の課題を取得
