CaffeineScript supports two forms of Destructuring:
* [[Extract-Destructuring]]
* [[Assignment-Destructuring]]

See also: [[Structuring]] and [[Restructuring]]

## Beyond JavaScript-Style Destructuring

CoffeeScript and Javascript, as of EcmaScript6 (ES6), have "destructuring assignment." At first it seems cool and elegant, but after using it for a few years, I've found it awkward and largely ineffective in all but the simplest cases:

* Anything more than trivial [] and {} CoffeeScript/JavaScript-pattern-assignment generally isn't worth it.
  * It isn't any more token-efficient than non-pattern assignment.
  * It is hard to read, since data flow is going right-to-left initially, and then left-to-right.
* CoffeeScript/JavaScript destructuring returns the object being destructured. I have never found that useful. Instead, I usually want the extracted value returned, usually for testing in an if-statement if it is present.
* It requires a lot of {} and [] bracket-matching.