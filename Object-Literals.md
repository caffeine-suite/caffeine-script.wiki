Object literals are still implicit, but inside other lists such as arrays, you may want to specify multiple objects on a row.
```coffeescript
# CaffeineScript - 11 tokens
a =
  {} foo: 1
  {} bar: 2
  {} baz: 3
```

Object-literals with two or more object-literal-properties on one line are 'one-liners'
```coffeescript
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

Duplicate property names in Object-literals start a new object in the list: (COMING SOON)
```coffeescript
# CaffeineScript - 8 tokens
a = 
  foo: 1
  foo: 2
  foo: 3

# JavaScript
# a = [{foo: 1}, {foo: 2}, {foo: 3}];
```
