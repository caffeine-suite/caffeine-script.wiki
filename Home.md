Welcome to the caffeine-script wiki!

What's new?

* [[Coming From CoffeeScript]]
* [[Coming from JavaScript]]
* [[Should be Legal CoffeeScript]]
* [[Why-CaffeineScript-over-JavaScript-ES6]]
* [[Core Improvements]]
* [[CaffeineScript Design]]

And yeah, this is legal:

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