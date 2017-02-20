### Improving CoffeeScript

CoffeeScript is my baseline. Given some of what I plan to do, I've decided it's better to start from scratch rather than fork CoffeeScript. I plan to make the base version of CaffeineScript close to CoffeeScript so it's easy to migrate. Broadly, here's what I hope to improve over CoffeeScript:

  * new, updated, refined features for cleaner, more expressive code
  * improved language consistency
  * compile to ES6 and support ES6 features

### CoffeeScript Compatibility Goals

* Most existing CoffeeScript should compile with minor tweaks
* Some semantics will change, so be sure to run your tests.

### Object and Array Literals

* commas after string or number literals are optional
* implicit array: when a list of two or more items are found and only one item is expected
* blocks instead of matching {} and [] tokens

```coffeescript
# ARRAYS
[] 

# these are equivalent
[1]    
[] 1    

# these are equivalent
[1, 2]
[] 1 2  
[] 1, 2 
[]
  1
  2

# OBJECTS
{}

# these are equivalent
a: 1
{a: 1}
{} a: 1

# ARRAYS AND OBJECTS
# these are equivalent
a = [
  {foo: 1, bar: 2}
  {foo: 10, bar: 20}
]

a = []
  {}
    foo: 1
    bar: 2
  {}
    foo: 10
    bar: 20

# object literals are either two-or-more-props-on-one-line
# OR multiple lines with one prop each
a = []
  foo: 1,  bar: 2
  foo: 10, bar: 20

# duplicate key 'foo' indicates new object-start
a = []
  foo: 1
  bar: 2
  foo: 10
  bar: 20

# implicit arrays
a = 
  foo: 1   bar: 2
  foo: 10  bar: 20

a = 
  foo: 1
  bar: 2
  foo: 10
  bar: 20

```

### String Literals

Word string literals
```coffeescript
# these are equivalent
"foo"
:foo

# combined with implicit arrays makes word lists easy!
# these are equivalent
["foo", "bar", "baz"]
:foo :bar :baz    
```

Matchless, block string literals
```coffeescript
# these are equivalent
foo = "" 
  This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block.

foo = "This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block."
```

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