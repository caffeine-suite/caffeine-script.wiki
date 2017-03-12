Object literals can be implicit, explicit-to-end-of-line, explicit-blocks, or traditional JavaScript-style:

```coffeescript
# these are all equivalent

# implicit comma after simple literals
a = foo: 1  bar: 2

# basic implicit form
a = foo: 1, bar: 2

# basic implicit block form
a = 
  foo: 1
  bar: 2

# basic explicit block form
a = {}
  foo: 1
  bar: 2

# basic explicit to-eol form
a = {} foo: 1, bar: 2

# JavaScript form
a = {foo: 1, bar: 2}
```

### Arrays of Objects

Object literals are still implicit, but inside other lists such as arrays, you may want to specify multiple objects on a row.
```coffeescript
a =
  {} foo: 1
  {} bar: 2
  {} baz: 3
```

Implicit object-literals with two or more object-literal-properties on one line are 'one-liners':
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
