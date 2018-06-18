See also: [[Structuring]] and [[Restructuring]]

CaffeineScript supports two forms of Destructuring:

1. [[Extract-Destructuring]]: `a extract b`. Extract is more capable and uses less syntax. Extract returns the last value extracted.
2. [[Assignment-Destructuring]]: `{b} = a`. Assignment-Destructuring's return-value supports [[Restructuring]].

Assignment-style will feel familiar to JavaScript and CoffeeScript veterans. With the exception of the return-value, assignment-style is identical to [JavaScript ES6 Destructuring Assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment), and is a subset of [CoffeeScript Destructuring Assignment](https://coffeescript.org/#destructuring).

## Beyond JavaScript-Style Destructuring

CoffeeScript and Javascript, as of EcmaScript6 (ES6), have "destructuring assignment." At first it seems cool and elegant, but after using it for a few years, I've found it awkward and largely ineffective in all but the simplest cases:

#### Assignment-Destructuring uses Bracket-Matching

[[Bracket-matching]] is a bigger tole on productivity than most people think. CaffeineScript attempts to eliminate the need for bracket-matching.

#### Nested Assignment-Destructuring Extraction Isn't Worth Using
```coffeescript
# Nesting ends up taking more tokens than the simpler, old-school, non-pattern assignment.
{a:{b}} = c # 8 tokens
b = a.c     # 5 tokens

# Nested assignment is confusing since data-flow changes directions:
{a} = c      # data flows from the right-to-left
{a:{b}} = c  # but in the nested extraction, data flows left-to-right
```

#### JavaScript/CoffeeScript's Destructuring-Assignment's Return-Value is Usually Ignored
CoffeeScript/JavaScript destructuring returns the object being destructured. I have never found that useful. Instead, I usually want the extracted value returned, usually for testing in an if-statement if it is present.
