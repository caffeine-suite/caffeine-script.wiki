I love CoffeeScript. I wanted CoffeeScript to be more.

* [[Inspired by CoffeeScript|Full ES6 Support for CoffeeScript]]
* Should-be-Legals - I kept trying to code things that seemed logically consistent with the language that the CoffeeScript compiler rejected. [[Inspired by CoffeeScript|Legalized CoffeeScript]]
* [[Inspired by CoffeeScript|Better CoffeeScript Blocks]]
* [[Inspired by CoffeeScript|Better CoffeeScript Consistency]]

### Full ES6 Support for CoffeeScript
### Legalized CoffeeScript

I've built up a very long list of things that should be legal in CoffeeScript. I find many of them surprizing.

Illegal CoffeeScript
```
# invoke a function on the returned array
myFunction for v in myArray
  v

# Splats/Rest for destructuring objects
{baz, bar...} = foo

# Take out the colon and everythings ok...
if myFunction a: b
  c

# Destructuring on catch
try
  foo
catch {e}
  e

# one-line-try
try foo catch @bar



```

Legal but Surprizing
```CoffeeScript
# isn't this a DO block?
foo = do
 a
 b

# the problem with 'typeof' and 'english' operators
typeof obj is not "function"

```


### Better CoffeeScript Blocks
### Better CoffeeScript Consistency
