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
* implicit array: when a list of two or more items are found and only one item
* blocks instead of matching {} and [] tokens

```coffeescript
# ARRAYS
# same as CoffeeScript
[]     
[1]    

# Explicit length-1 array
[] 1    # [1]

# below, all equivalent to: [1, 2]
[] 1 2  
[] 1, 2 
[]
  1
  2

# OBJECTS
# same as CoffeeScript
{}      
a: 1
{a: 1}

{} a: 1   # same as {a: 1} 

# ARRAYS AND OBJECTS
a = []
  {}
    foo: 1
    bar: 2
  {}
    foo: 10
    bar: 20

# OR
a = []
  foo: 1,  bar: 2
  foo: 10, bar: 20

# OR (commas optional after number and string literals)
a = 
  foo: 1   bar: 2
  foo: 10  bar: 20

```

### String Literals

Word string literals
```coffeescript
:foo         # "foo"

# combined with implicit arrays makes word lists easy:
:foo :bar :baz    

# CoffeeScript
["foo", "bar", "baz"]
```

Matchless, block string literals
```coffeescript
foo = "" 
  This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block.

# CoffeeScript
foo = "This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block."
```
