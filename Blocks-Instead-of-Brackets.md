I've wasted too many months (years?!?) of my life searching for mismatched begin/end-blocks, brackets, quotes, etc. CoffeeScript's indention-based blocks help, but there are still lots of places matching delimiters are required. Let's eliminated the need for all matching delimiters and just use block indention.

strings
```coffeescript
# CoffeeScript
a = "
  This is
  my multiline
  string without newlines.
  "
b = """
  This is
  my multiline
  string with newlines.
  """
c = "To end of line string."
d = f "word-string", foo

# CaffeineScript
a = ""
  This is
  my multiline
  string without newlines.
b = """
  This is
  my multiline
  string with newlines.
c = "" To end of line string.
d = f :word-string, foo
```

CaffeineScript Arrays Literals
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

All CaffeineScript Array Literal Forms for 1D Arrays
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