I love CoffeeScript. I wanted CoffeeScript to be more. There are three main classes of things that inspired me to write CaffeineScript while using CoffeeScript:

* [[Full ES6 Support|Inspired by CoffeeScript#full-es6-support]] - You know you want it!
* [[Better Blocks|Inspired by CoffeeScript#better-blocks|]] - Eliminate almost all token-pair-matching.
* [[Should Be Legal and Consistent|Inspired by CoffeeScript#should-be-legal-and-consistent]] - I kept trying to code things that seemed logically consistent with the language that the CoffeeScript compiler rejected or generated surprising code. 

### Full ES6 Support

The world is going to ES6, and for good reason. Unfortunately CoffeeScript has been left behind. There is no need for this! We can have awesome CoffeeScript syntax with all the new ES6 features.

CaffeineScript generates exclusively ES6 code. CaffeineScript output will not run without ES6 support. BUT, for backward compatibility with ES5, you can run the output through Babel. It turns out Babel does a better job generating ES5 compliant code than CoffeeScript does.

ES6 Features coming to CaffeineScript

* ES6 Classes fix CoffeeScript's static-member inheritance problems
* ES6 Destructuring defaults and skip-values: `[a,, b = foo] = bar`
* ES6 computed object literal keys: `[foo]: 123`
* ES6 `let` allows for a much cleaner for-in-do pattern
* language-level syntax for streamlined ES6 Promises
* Generate cleaner ES6 code: Much of CoffeeScript is now native in JavaScript. CaffeineScript can generate much cleaner code since it targets ES6. Examples: string-interpolation, classes, default-arg-values, destructuring and more

Update: I see they are building CoffeeScript 2. Also, they've started updating CoffeeScript 1.x again. ES6 compatibility is making its way into CS. That's great! People who aren't ready to do the more radical conversion to CafScript have another option.

### Better Blocks

I'm on a mission to eliminate the need to match tokens: [], {}, (), //, etc. I consider them a *major* problem that most people overlook:

* Visual Clutter: They distract from the critical process of reading and understanding code.
* Non-Trivial: They are non-trivial to fix when wrong, and they are wrong a lot. (So much of my life has been wasted fixing mis-matched brackets and parenthesis!)
* Unfriendly to Refactoring: This is huge. I believe how fast you code is 99% proportional to how fast you can refactor code. Re-ordering code, or moving code in and out of sub-blocks are some of the most common refactoring tasks. Having to update matching-token-pairs can cause these trivial refactors to take 10-100x longer than they otherwise should.
* In an indentation-based language these refactors *are* trivial. You can just change the order of lines or change their indentation level and rarely introduce bugs.

CoffeeScript goes a long way towards eliminating token-pair-matching, but it has glaring omissions like array literals, certain method invocations and comments.

#### New Indentation-Block Types
NOTE: Existing github syntax-highlighting kinda mangles these examples, but it's better than nothing.
```coffeescript
# block method invocation
MyComponent
  MySubComponent foo: 1
  MyOtherSubComponent bar: 2

# array blocks
[] 
  1
  2
  3

# string blocks
""
  Hi there!
  Nice eh?
  And no need to escape any quotes!
    " "" """
    ` `` ```
    ' '' '''

# comment blocks
##
  and this is just commented
  right out!
  And no need to worry about your #'s or ##'s or ###'s... 
  It is all good :).

# regex blocks - WIP! Still designing these
# /(foo|bar)[-a-z0-9\[\]\/\\]/
//
  ()      # paren blocks in regex blocks
    foo
    | bar
  []      # character-set blocks in regex
    a-z  
    0-9
    -     # dash doesn't have to be the first thing!
    []    # no need to escape these!
    /
    \\    # still needs an escape
```

### Should-Be-Legal and Consistent

I've built up a very long list of things that should be legal in CoffeeScript. I find many of them surprising. I believe CaffeineScript can fix all of these. (NOTE: As of this writing, CafScript is still a work-in-progress.)

#### Should-Be-Legal in CoffeeScript
Inconsistencies
```coffeescript
# block method invocation should be legal
# swap the order of the args and it works
myFunction
  arg1
  foo: bar

# literal object property values should accept any legal expression
a: b ||
  c: d

# regex beginning with a space should be legal in more places
legal: / *\n[ \t]*\n/
illegal: split / *\n[ \t]*\n/

# super should be useable in any object-literal
class Foo extends CustomBaseClass
  @customDefine
    foo: -> super

# starting a line with a binary operator should be legal
# just move the new-line after the && and it works:
#   a &&
#   b
a
&& b

# catch should support destructuring
try
  foo
catch {e}
  e
```

Control Structures and Expressions
```coffeescript
# empty class declarations should be legal expressions
myFunction class Suite

# if should take any legal expression as its test
if myFunction a: b
  c

# should be able to use a comprehension anywhere an expression is allowed
myFunction for v in myArray
  v

# for/in should accept any expression after in
for demo in demos.sort (a, b) -> a - b
  demo

# for/of should accept any expression after of
for v, k of a: 1
  v

# Should be able to access properties on the result 
# of an 'if' or other control structure
# just like any other statement.
if a then b else c
.then ->

for demo in demos
  demo
.sort()
```

Control Structures and WhiteSpace
```coffeescript
# oneliner try... works, so should try... catch...
try foo catch @bar

# switch requires indents while if-else doesn't
switch foo
when bar
else baz
```

Object literals with comprehensions or tail control structures are a problem in CoffeeScript. 
```coffeescript
# change the order of @a and @b and this works:
class ColorProps
  @a: d for e in f
  @b: g

# remove "b &&" and this works:
a: b && for v in b
  v

# remove "if path" to make this legal
a = 
  path: path if path
  label: label if label

```

#### Surprising CoffeeScript

These all compile, but not to what you'd expect. For fun, I've only shown the input without comment. Test your CoffeeScript expertise! Can you guess what these compile to without actually compiling them?

Example A
```CoffeeScript
foo = do
 a
 b
```

Example B
```CoffeeScript
typeof obj is not "function"
```

Example C
```CoffeeScript
foo_bar: a
foo-bar: b
```

Example D
```CoffeeScript
a
  href: uri
  span
    “content”
```

Example E
```CoffeeScript
switch a
  when b then if c then d else e
```

Example F
```CoffeeScript
a: b if c
d: 1
e: f if g
```

Example G - lines starting with '.'
```CoffeeScript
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
* implicit array: when a list of two or more items are found and only one item is expected
* blocks instead of matching {} and [] tokens

```coffeescript
# ARRAYS
[] 

# these are equivalent
[1]    
[] 1    

# these are equivalent
[1, 2]
[] 1 2  
[] 1, 2 
[]
  1
  2

# OBJECTS
{}

# these are equivalent
a: 1
{a: 1}
{} a: 1

# ARRAYS AND OBJECTS
# these are equivalent
a = [
  {foo: 1, bar: 2}
  {foo: 10, bar: 20}
]

a = []
  {}
    foo: 1
    bar: 2
  {}
    foo: 10
    bar: 20

# object literals are either two-or-more-props-on-one-line
# OR multiple lines with one prop each
a = []
  foo: 1,  bar: 2
  foo: 10, bar: 20

# duplicate key 'foo' indicates new object-start
a = []
  foo: 1
  bar: 2
  foo: 10
  bar: 20

# implicit arrays
a = 
  foo: 1   bar: 2
  foo: 10  bar: 20

a = 
  foo: 1
  bar: 2
  foo: 10
  bar: 20

```

### String Literals

Word string literals
```coffeescript
# these are equivalent
"foo"
:foo

# combined with implicit arrays makes word lists easy!
# these are equivalent
["foo", "bar", "baz"]
:foo :bar :baz    
```

Matchless, block string literals
```coffeescript
# these are equivalent
foo = "" 
  This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block.

foo = "This string continues to the end of its block.
  It works just like CoffeeScript's multi-line string, but 
  you don't need to worry about matching the end-block."
```

# Notes On Converting from CoffeeScript

### Classes

CaffeineScript uses ES6 classes. CoffeeScript 1.x class CANNOT EXTEND ES6 CLASSES. But, ES6 classes CAN extend CoffeeScript classes. So, as you convert your CoffeeScript, start with the leaf-node classes - classes which are not extended, and then work your way up the inheritance tree.

### Semantic Changes

Compiles, but means something different.
* `foo bar: 1, 2` is interpreted as `foo({bar: [1, 2]});` in CaffeineScript

Tail comprehensions are gone. 
```coffeescript
value + 1 array value in myArray

# is interpreted as
value + [1, array value in myArray with value]

# Use instead:
array value in myArray with value + 1
```

### Syntactic Changes

Won't compile.

* `for ... in/of` is gone. Replace for with each or array depending on what you want the return-value to be. The iteration type, in vs of, is detected at runtime.

> I have tentative plans for optionally specifying the iteration type for increased performance, but I want to see a concrete example where performance is a problem.

Blocks are more strict. Once you start a block, any de-indentation ends the block:
```coffeescript
#CoffeeScript
# this pattern no longer works:
foo ->
  a
,
  b

# Block-method-invocation solves a 
# lot of these problems nicely:
foo
  -> a
  b
```