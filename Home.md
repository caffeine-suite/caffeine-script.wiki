## Programming with Caffeine

CaffeineScript makes programming more wonderful, code more beautiful and programmers more productive.

I'm making this language for me, much as Matz did with Ruby. If you agree with the philosophy behind the language, maybe it's for you too.

### What is CaffeineScript?

CaffeineScript is a lean, high-level programming language that compiles to JavaScript. It is inspired by CoffeeScript, Ruby and ES6. It is close to JavaScript in semantics and close to CoffeeScript in syntax.

#### Wiki TOC

* [[Coming From CoffeeScript]]
* [[Coming from JavaScript]]
* [[Should be Legal CoffeeScript]]
* [[Why CaffeineScript over JavaScript ES6]]
* [[Core Improvements]]
* [[CaffeineScript Design]]

#### Why CaffeineScript?

It's lean, agile and fits like a glove. And because you can do things like this:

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