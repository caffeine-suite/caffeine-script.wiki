# Notes On Converting from CoffeeScript

### Semantic Changes

Compiles, but means something different.
* `foo bar: 1, 2` is interpreted as `foo({bar: [1, 2]});` in CaffeineScript

Tail comprehensions are gone. 
```coffeescript
value + 1 array value in myArray

# is interpreted as
value + [1, array value in myArray with value]

# Use instead:
array value in myArray with value + 1
```

### Syntactic Changes

Won't compile.

* `for ... in/of` is gone. Replace for with each or array depending on what you want the return-value to be. The iteration type, in vs of, is detected at runtime.

> I have tentative plans for optionally specifying the iteration type for increased performance, but I want to see a concrete example where performance is a problem.

Blocks are more strict. Once you start a block, any de-indentation ends the block:
```coffeescript
#CoffeeScript
# this pattern no longer works:
foo ->
  a
,
  b

# Block-method-invocation solves a 
# lot of these problems nicely:
foo
  -> a
  b
```