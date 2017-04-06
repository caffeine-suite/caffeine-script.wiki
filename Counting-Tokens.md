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

### TODO: Merge


#### Token-Cost Accounting

TODO: merge with [[Counting Tokens]]

I measure code size in tokens. It is an objective measure that is roughly proportional to the semantic complexity of the code - unlike line counts. It enables us to make objective choices and have objective conversations about code quality. The qualification 'without sacrificing clarity' *is* subjective, though. How much reduction is too much is question of language-brain-fit, and it'll be different for everyone. That's OK. Choose the language that fits your brain.

Here's how I assess the cost of code:

##### KISS

Most of the time, I just count all tokens the same, but what is a "token"? 

> A token is an atomic, semantic unit of code. 

Here are my guidelines:

  * any operator, identifier, keyword is a token
  * white space is not a token, even though it has semantic meaning
  * Exceptions. These are all counted as 1 token:
    * empty brackets-pairs are one token each: (), {}, []
    * property names, essentially an indentifier followed by a colon, are one token: "foo: 123" is 2 tokens

##### Less Simple, Design-Focused Token Accounting

There are some tokens which are harder to refactor than others. As such, when designing a language, I try harder to eliminate high-cost tokens:

* Non-empty matching brackets: [ 1, 2, 3 ] is technically 7 tokens, but I think the brackets cost *at least* double in terms of mental effort to read and edit. So that sequence is at least an 9 mental-token-cost. I think they cost more than double if they are on separate lines - something CaffeineScript fully eliminates.
* Repeated identifiers can trip you up when refactoring and can violate DRY. Ex: {a, b} = c; d = {a, b} - create a new object out of the a and b fields of c. This one is a bit tricky since most indentifiers are used at least twice otherwise you wouldn't need them. I count both uses twice IF the second use really is redundant like the example above. A good test if the code is redundant is can you describe the code in plain English without using the indentifier name twice?
* Temp variables are an especially costly from of repeated-identifiers. They have additional costs of coming up with their name, and, since temp names are often opaque ("temp"), they take extra effort to comprehend while reading.
