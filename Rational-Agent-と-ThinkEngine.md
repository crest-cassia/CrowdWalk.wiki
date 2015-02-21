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