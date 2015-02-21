# Rule Syntax
## Special Forms
### if 式

     {"":"if",
      "cond":<expr>,
      "then":<expr>,
      "else":<expr>}
または

     {"":"if",
      "cond":<expr>,
      "then":<expr>}
* `"cond"` の `<expr>` を評価し、その返り値が `false` もしくは `null` でなければ、`"then"` の `<expr>` を実行。
  そうでなければ、`"else"` の `<expr>` を実行。
* 戻り値は、最後に実行した `<expr>` の値。

### and 式

     {"":"and",
      "body":[<expr>,<expr>,...]}
* `"body"` の配列に含まれる `<expr>` を順に評価していき、其の戻り値が `false` もしくは `null` の場合はそこで実行を終わる。
* 戻り値は、最後に実行した `<expr>` の値。