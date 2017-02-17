CaffeineScript makes structured literals lightweight and fun! Examples:

```coffeescript

# Array of 3-element Arrays
a = 
  "Bob"    1976  :male
  "Alice"  1978  :female

# Array of 3 objects
b = 
  foo: 1
  foo: 2
  foo: 3
```

### Arrays Literals
```coffeescript
# JavaScript-style - 19 tokens
a = [
  ["Bob",   1976, "male"],
  ["Alice", 1978, "female"]
]

# matchless: blocks and one-liners
a = []
  [] "Bob",   1976, :male
  [] "Alice", 1978, :female

# implicit arrays
a = 
  "Bob",   1976, :male
  "Alice", 1978, :female

# implicit commas - 8 tokens
a = 
  "Bob"    1976  :male
  "Alice"  1978  :female
```

### All Array Literal Forms for 1D Arrays
```coffeescript
# array one-liners
a =   [1, 2, 3]
a = [] 1, 2, 3  # one-liner array without bracket-matching
a =    1, 2, 3  # array is implicit when there are 2 or more elements
a =    1  2  3  # implicit commas after number and string literals

# array block
a = []
  1
  2
  3

# implicit array block
a = 
  1
  2
  3
```

### Object Literals

Object literals are still implicit, but inside other lists such as arrays, you may want to specify multiple objects on a row.
```coffeescript
# CoffeeScript - 16 tokens
a = [
  {foo: 1}
  {bar: 2}
  {baz: 3}
]

# CaffeineScript - 11 tokens
a =
  {} foo: 1
  {} bar: 2
  {} baz: 3
```

Object-literals with two or more object-literal-properties on one line are 'one-liners'
```coffeescript
# CoffeeScript - 25 tokens
a = [
  {foo: 1, fod: 4}
  {bar: 2, bad: 4}
  {baz: 3, bud: 4}
]

# CaffeineScript - 17 tokens
a = []
  foo: 1, fod: 4
  bar: 2, bad: 4
  baz: 3, bud: 4

# CaffeineScript ALT - 17 tokens
# When a single value is expected,
# a block with 2+ statements becomes an array literal.
a =
  foo: 1, fod: 4
  bar: 2, bad: 4
  baz: 3, bud: 4

# CaffeineScript ALT - 14 tokens
# commas are optional after number and string literals
a =
  foo: 1 fod: 4
  bar: 2 bad: 4
  baz: 3 bud: 4

# Final Token comparison - almost half!
#   CaffeineScript:12 / CoffeeScript:23 = 48% less
# (ignoring the `a =`)
```

Duplicate property names in Object-literals start a new object in the list:
```coffeescript
# CoffeeScript - 16 tokens
a = [
  {foo: 1}
  {foo: 2}
  {foo: 3}
]

# CaffeineScript - 8 tokens
a = 
  foo: 1
  foo: 2
  foo: 3
```

### Object Structuring

The opposite of object-destructuring, object-structuring allows you to create objects with further reduced syntax. Inside an *explicit* object-literal, you can omit keys for your values and have them automatically generated for you:

```coffeescript
a = {} # < explicit object literal block
  user
  post.caption
  @count
  {x, y} = myPoint
  info: "normal, explicit keys work here, too"
```

```javascript
// Javascript ES6
a = {
  user,
  caption: post.caption,
  count:   this.count,
  x:       myPoint.x,
  y:       myPoint.y,
  info:    "normal, explicit keys work here, too"
};
```

This provides a built-in way to 'select' props from one object, creating a new one, without listing the prop names more than once:

```coffeescript
a = {} userRecord extract name, address 

# OR
a = {} {name, address} = userRecord 
```

#### Implicit Key Rules:

* If it is a pathed reference, the final identifier is used as the key. 
  - Effectively, "@" and everything before the last '.' in a dot-chain are removed when generating the key.
  - This is the exact inverse of pathing in with [[Extract]].
* Otherwise, the key is the source-code, slightly cleaned up.
  - Use this for introspection.
  - Very handy for Tests and Logging 