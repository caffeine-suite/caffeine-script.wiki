I love CoffeeScript. I wanted CoffeeScript to be more.

* [[Inspired by CoffeeScript|Full ES6 Support for CoffeeScript]]
* [[Should be Legal and Inconsistent CoffeeScript|Inspired by CoffeeScript#should-be-legal-and-inconsistent-coffeescript]] - I kept trying to code things that seemed logically consistent with the language that the CoffeeScript compiler rejected or generated surprising code. 
* [[Better CoffeeScript Blocks|Inspired by CoffeeScript#better-blocks|]]
* [[Inspired by CoffeeScript|Better CoffeeScript Consistency]]

### Full ES6 Support for CoffeeScript

### Should-Be-Legal and Inconsistent CoffeeScript

I've built up a very long list of things that should be legal in CoffeeScript. I find many of them surprising. I believe CaffeineScript can fix all of these. (NOTE: As of this writing, CafScript is still a work-in-progress.)

#### Should-Be-Legal CoffeeScript
```coffeescript
# block method invocation should be legal
myFunction
  arg1

# should be able to invoke a function on the result of a comprehension
myFunction for v in myArray
  v

# for/in should accept any expression after in
for demo in demos.sort (a, b) -> a - b
  demo

# for/of should accept any expression after of
for v, k of a: 1
  v

# any order of class properties definitions should be legal
class ColorProps
  @a: d for e in f
  @b: g

# literal object property values should accept any legal expression
a: b ||
  c: d

# the "b &&" shouldn't make this illegal
a: b && for v in b
  v

# empty class declarations should be legal expressions
myFunction class Suite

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

# super should be usuable in any object-literal
class Foo extends CustomBaseClass
  @customDefine
    foo: -> super

# starting a line with a binary operator should be legal
a
&& b

# should be able access properties on the result of an 'if'
if a then b else c
.then ->
```

#### Surprising CoffeeScript

For fun, I've only shown the input without comment. These all compile, but not to what you'd expect. Test your CoffeeScript expertise! Can you guess what these compile to without actually compiling them?
```CoffeeScript
# Example A
foo = do
 a
 b

# Example B
typeof obj is not "function"

# Example C
foo_bar: a
foo-bar: b

# EXAMPLE D
a
  href: uri
  span
    “content”

# EXAMPLE E
switch a
  when b then if c then d else e

# EXAMPLE F - lines starting with '.'
new Class
.foo

new Class bar: 1
.foo

a for a in b
.sort()

user ? getUser()
.username

myFunction bar: foo
.then ->

myFunction foo
.then ->
```

#### Confusing CoffeeScript Compiler Errors
This is actually illegal in JavaScript, but CoffeeScript gives different and confusing errors. The actual error is "return not allowed in an expression."
```
# ERROR: unexpected newline or unexpected end of input
foo: return null

# ERROR: cannot use a pure statement in an expression
foo: if test then return null
```

### Better CoffeeScript Blocks
