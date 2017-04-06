TODO: merge with [[Counting Tokens]]

### Token-Counting Benefits

* simple, easy rule to apply
* the token-count is roughly proportional to the effort it takes to read and refactor the code

# Special Cases

### Why :Foo is 1 Token and !Foo is 2

Some source-strings can be reasonably be parsed as one *or more* tokens. It is a somewhat-arbitrary compiler-design decision. However, when counting tokens, we'd like an objective answer for what constitutes a token.

My answer, when a sequence could be considered one or two tokens, is this:

> If the sequence could be interpreted as two tokens, does removing one token substantially change the interpretation of the other? If, so, they are one token.

* With `:Foo`, `Foo` is substantially different with and without the colon:
  * `Foo` is a variable reference
  * `:Foo` is a string
* With `!Foo`, `Foo` is the same with or without the exclamation-mark:
  * `Foo` is a variable reference in both cases

#### One-Tokens in CaffeineScript

* word-strings: `:foo`
* hash-strings: `#foo`
* object-literal property-names: `foo:`

#### Two-Tokens in CaffeineScript

* Property accessors: '.foo'

### Why `()` is 1 Token Instead of 2

I consider `[]`, `{}` and `()` keywords, and count them as such. They each could work just as well replaced with actual keywords:

* `b()` could be `invoke b`
* `[] 1` could be `array 1`
* `{} a: 1` could be `object a: 1`

NOTE: `array` and `object` are already used in CaffeineScript to mean something different.

NOTE: `(a)` is 3 tokens because, even replaced with keywords, it would still be 3 tokens: `open a close`

### Strings

I count `"hi"` as two tokens, one for each quote, because it is definitely harder to maintain than `:hi`, which I count as one. Caffeine-script to-eol-strings and block-strings also count as one each:

```coffeescript
// 2 tokens:
"" to eol
""
  block
  of
  text
```

Interpolated strings follow logically: `'hi #{name}'` is 5 tokens. To-eol-interpolatation inside a to-eol-string: `"" hi #{} name` is 3.