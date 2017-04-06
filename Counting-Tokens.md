TODO: merge with [[Measuring Tokens]]

I'm still refining what I consider a token. Strictly, it's what the tokenizer of a parser recognizes, but depending on how you write your tokenizer, you can alter the count.

The edge cases below could be parsed by a tokenizer either way.

* 1 token: empty brackets ```{}, [], ""```
  * Conceptually these are single entities and, when reading code, are understood as a single, simple thing
* 1 tokens: labels ```foo: 123``` (this example is 2 tokens - the label and the number)
  * Removing ':' usually breaks parsing, if not, it results in radically different semantics.
  * `"foo"` and `foo` are both obviously 1-token, therefor `foo:` should also be counted as 1-token.
* 2 tokens: trailing questionmark: ```foo?```
  * Why? Removing the '?' results in another legal parse with different semantics

Below are some examples where there should be no controversy. There is only one way a tokenizer could parse them:

* This is 3 tokens: ```[1]```

#### Not All Tokens are Equal Mental Burden

To keep things simple, I generally count tokens using the guidelines above. However, I consider some tokens bigger mental burdens than others. They are harder to read and harder to refactor. Examples:

* Matching tokens, Example: `[1, 2]`. The brackets in this example carry more mental burdan than the 3 tokens between them. You have to scan code to find the start and end of these brackets, which can become very difficult when they span more than a few tokens.
* Name repetition: `{a, b} = Foo if Foo`. The repetition of `Foo` in this example is more costly than just an extra token. If Foo changes, both need to be changed exactly the same way. It also requires the reader to understand they are identical. CafScript's alternative pattern assignment significantly reduces the mental burden: `Foo extract? a, b`