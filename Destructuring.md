See also: [[Structuring]] and [[Restructuring]]

CaffeineScript supports two forms of Destructuring:

1. [[Extract-Destructuring]]: `a extract b`. Extract is more capable and uses less syntax. Extract returns the last value extracted.
2. [[Assignment-Destructuring]]: `{b} = a`. Assignment-Destructuring's return-value supports [[Restructuring]].

Assignment-style will feel familiar to JavaScript and CoffeeScript veterans. With the exception of the return-value, assignment-style is identical to [JavaScript ES6 Destructuring Assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment), and is a subset of [CoffeeScript Destructuring Assignment](https://coffeescript.org/#destructuring). Extract, when complete, will be support everything CoffeeScript supported and more.

## Beyond JavaScript-Style Destructuring

CoffeeScript and Javascript, as of EcmaScript6 (ES6), have "destructuring assignment." At first it seems cool and elegant, but after using it for a few years, I've found it awkward and largely ineffective in all but the simplest cases:

* Anything more than trivial [] and {} CoffeeScript/JavaScript-pattern-assignment generally isn't worth it.
  * It isn't any more token-efficient than non-pattern assignment.
  * It is hard to read, since data flow is going right-to-left initially, and then left-to-right.
* CoffeeScript/JavaScript destructuring returns the object being destructured. I have never found that useful. Instead, I usually want the extracted value returned, usually for testing in an if-statement if it is present.
* It requires a lot of {} and [] bracket-matching.