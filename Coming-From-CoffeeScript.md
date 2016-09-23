
### Object and Array Literals

* commas after string or number literals are optional
* implicit array
  * two or more items in a list when only one item is expected: `1, 2`
blocks instead of matching:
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

Matchless, one-liner string literals
```coffeescript
foo = "" This is my string that terminates at the end of the line.

# CoffeeScript
foo = "This is my string that terminates at the end of the line."
```

Matchless, block string literals
```coffeescript
foo = "" 
  This is my string is continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block.

# CoffeeScript
foo = "This is my string is continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block."
```
