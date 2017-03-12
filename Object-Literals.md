Object literals are still implicit, but inside other lists such as arrays, you may want to specify multiple objects on a row.
```coffeescript
# CaffeineScript - 11 tokens
a =
  {} foo: 1
  {} bar: 2
  {} baz: 3
```

Object-literals with two or more object-literal-properties on one line are 'one-liners'.
```coffeescript
# these are all equivalent
a =
  foo: 1  fod: 4
  bar: 2  bad: 4
  baz: 3  bud: 4

a =
  foo: 1, fod: 4
  bar: 2, bad: 4
  baz: 3, bud: 4

a = []
  foo: 1, fod: 4
  bar: 2, bad: 4
  baz: 3, bud: 4

a = []
  {} foo: 1, fod: 4
  {} bar: 2, bad: 4
  {} baz: 3, bud: 4

a = [
  {foo: 1, fod: 4}
  {bar: 2, bad: 4}
  {baz: 3, bud: 4}
]
```

Duplicate property names in Object-literals start a new object in the list: (COMING SOON)
```coffeescript
# CaffeineScript - 8 tokens
# these are equivalent
a = 
  foo: 1
  foo: 2
  foo: 3

a = 
  {} foo: 1
  {} foo: 2
  {} foo: 3
```
