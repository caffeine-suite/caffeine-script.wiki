## Programming with Caffeine

CaffeineScript makes programming more wonderful, code more beautiful and programmers more productive.

CaffeineScript is a lean, high-level programming language that compiles to JavaScript that is inspired by CoffeeScript, Ruby and ES6.

#### Motivation

I'm making this language for me, much as Matz did with Ruby. If you agree with the philosophy behind the language, maybe it's for you too.

#### Wiki TOC

* About the Language
  * [[CaffeineScript Design]]

* Highlights
  * [[Blocks Instead of Brackets]]
  * [[Everything Returns a Value]]
  * [[CommonJs]] 
  * [[Array and Object Literals]]
  * [[Extract]]
  * [[Include]]
  * [[Strings]]
  * [[Binary Operator Line Starts]]

* Comparing with CoffeeScript and JavaScript
  * [[Inspired by CoffeeScript]]
  * [[Coming From CoffeeScript]]
  * [[CoffeeScript Conversion]]
  * [[Coming from JavaScript]]
  * [[Why CaffeineScript over JavaScript ES6]]

#### Why CaffeineScript?

It's lean, agile and fun! 

Plus, you can do cool things like this:

```coffeescript
a:
  1 2 3
  4 5 6
  7 8 9
  
# JavaScript:
# {a: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]};

match:
  pattern: :blah action: -> :boring
  pattern: :zoom action: -> :fast

# JavaScript:
# {match: [
#   {pattern: 'blah', action: (function() {return 'boring';})}, 
#   {pattern: 'zoom', action: (function() {return 'fast';})}
# ]};
```
