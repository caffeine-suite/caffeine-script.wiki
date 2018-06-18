## Beyond Destructuring-Assignment

Caffeine-Script style destructuring: [[Extract]]

CoffeeScript and Javascript, as of EcmaScript6 (ES6), have "destructuring assignment." At first it seems cool and elegant, but after using it for a few years, I've found it awkward and largely ineffective in all but the simplest cases:

* Anything more than trivial [] and {} CoffeeScript/JavaScript-pattern-assignment generally isn't worth it.
  * It isn't any more token-efficient than non-pattern assignment.
  * It is hard to read, since data flow is going right-to-left initially, and then left-to-right.
* CoffeeScript/JavaScript destructuring returns the object being destructured. I have never found that useful. Instead, I usually want the extracted value returned, usually for testing in an if-statement if it is present.
* It requires a lot of {} and [] bracket-matching.

## Destructuring-Assignment (with Brackets) - JavaScript-Style and CoffeeScript-Style

CaffeineScript fully supports [JavaScript destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) syntax and semantics with one important difference. Ellipsis (...) comes *after*, not before. This is CoffeeScript-style as well as common English usage.

Examples

```coffeescript
[a, b] = [10, 20]
# a == 10, b == 20

[a, b, rest...] = 10, 20, 30, 40, 50
# a == 10, b == 20, c == 30, 40, 50

{a, b} = a: 10, b: 20
# a == 10, b == 20
```

NOTE: CoffeeScript destructuring features which are not supported by JavaScript, e.g. an ellipsis on a non-last array element: `[a..., b] = c`, is *not supported* in CaffeineScript either... yet.
