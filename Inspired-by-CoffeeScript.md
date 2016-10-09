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
# block method invocation should be legal
myFunction
  arg1

# should be able to invoke a function on the result of a comprehension
myFunction for v in myArray
  v

# should be able to use an implicit object after 'ov'
for v, k of a: 1
  v

# '...' should work for object as well as arrays for destructuring
{baz, bar...} = foo

# if should take any legal expression as its test
if myFunction a: b
  c

# catch should support destructuring
try
  foo
catch {e}
  e

# oneliner try... works, so should try... catch...
try foo catch @bar

# regex beginning with a space should be legal in more places
legal: / *\n[ \t]*\n/
illegal: split / *\n[ \t]*\n/

```


This is actually illegal in JavaScript, but CoffeeScript gives different and confusing errors. The actual error is "return not allowed in an expression."
```
# ERROR: unexpected newline or unexpected end of input
foo: return null

# ERROR: cannot use a pure statement in an expression
foo: if test then return null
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
