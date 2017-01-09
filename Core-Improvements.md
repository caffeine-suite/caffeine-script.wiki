The most significant improvements over CoffeeScript.

I count tokens in many examples below to show how CaffeineScript improves over CoffeeScript and JavaScript ES6. Learn more about [[Counting Tokens]].

## Core Improvements

(I'm factoring this page out into multiple, focused pages.)

* [[Blocks Instead of Brackets]]
* [[Extract]]
* [[Strings]]
* [[Array and Object Literals]]

### Block method invocation

Invoke a method by following it with an indented list of arguments on separate lines:

```coffeescript
# CaffeineScript
method
  arg1
  arg2
  arg3
  arg4

# CoffeeScript
method arg1,
  arg2
  arg3
  arg4

# Javascript
method(arg1, arg2, arg3, arg4);
```

### Smart CommonJs Require

Requiring a lot of things? Having to edit your require statements a lot when you refactor? Smart-require reduces syntax and does a compile-time-search for the file you are requesting to generate the actual require-string. This makes moving files around in your project much easier. Also, if you reference a require more than once, it only requires it the first time and then access the local variable every other time.

```coffeescript
# CaffeineScript
&ArtSuite
&MyLocalFile
&MyLocalDir/AnotherFile
{log} = &ArtSuite

# CoffeeScript
ArtSuite = require 'art-suite'
MyLocalFile = require './my_local_file'
AnotherFile = require '../myLocalDir/another-file'
{log} = ArtFile
```

### Keyword: include

Automatically import any unassigned variable references from the specified library-objects, and, failing that, from the global namespace.

[[Comparing Include and With]]

#### Motivation

Currently, the first 5-20 lines of all my files are wasted extracting values from libraries. These need to be constantly updated as I use new parts from my libraries in each file. Also, they tend to accumulate junk over time; I rarely remove extracted values no longer need.

`include` solves this

#### Example
```coffeescript
# CaffeineScript
include Foundation
merge b, c

# CoffeeScript
{merge} = Foundation
merge b, c

# JavaScript
let {merge} = Foundation;
merge(a, b);
```

```coffeescript

# CaffeineScript
include
  &ArtFoundation
  &ArtAtomic
  &ArtReact
...

# CoffeeScript
Foundation = require "art-foundation"
Atomic = require "art-atomic"
React = require "art-react"

{log, capitalize} = Foundation
{point, hslColor} = Atomic
{
  createComponentFactory
  Component
  CanvasElement
  Element
  RectangleElement
  TextElement
  arrayWithout
} = React
...
```



### Consistent Meaning for lines starting with '.' (and other binary operators)

New rules:

* starting a line with '.' applies the '.' operator to the return result of the previous line
  * think of it as-if the previous line had ()s around the whole line
  * or, think of it as a binary operator with the lowest precedence
* indenting and starting a line with '.' acts as-if there was no newline
  * it directly apples to the last token on the previous line
  * or, think of it as a binary operator with the highest precedence
* PROS
  * Predictability
  * Editability - changing the order of lines has a straightforward result
  * Further reduces the needs for ()s
  * Works after all statements and expressions (after an if-statement for example)

Just '.'
```coffeescript
# CoffeeScript
(new MyClass)
.foo()

# CaffeineScript
new MyClass
.foo()
```

Indent and '.'
```coffeescript
# CoffeeScript
new MyClass.getSomeOtherClass()

# CaffeineScript
new MyClass
  .getSomeOtherClass()
```

both
```coffeescript
# CoffeeScript
(new MyClass.a(1).b(2))
.foo "hi"
.bar "bye"

# CaffeineScript
new MyClass
  .a 1
  .b 2
.foo "hi"
.bar "bye"
```

works after 'if' and all other kinds of statements
```coffeescript
# CoffeeScript
(if foo
  foo 1
else
  1)
.myMethod 123

# CaffeineScript
if foo
  foo 1
else
  1
.myMethod 123
```

assignment
```coffeescript
# CoffeeScript
foo = bar
.fud()

# JavaScript
foo = bar.fud();

# CaffeineScript
foo = bar
  .fud()
```

assignment the other way around
```coffeescript
# CaffeineScript
foo = bar
.fud()

# CoffeeScript
(foo = bar)
.fud()

# JavaScript
(foo = bar).fud();
```

same logic applies to all binary operators
```coffeescript
# CoffeeScript - 19 tokens
encodedBitmap ||
(file && readAsBinaryString file) ||
(sourceUrl && RestClient.get sourceUrl || defaultUrl)

# CaffeineScript - 15 tokens
encodedBitmap
|| file && readAsBinaryString file
|| sourceUrl && RestClient.get sourceUrl
  || defaultUrl
```

#### Additional Benefit of Binary-Operatory-Line-Starts

It's easier to refactor the *order* of a chain of lines *starting* with binary operators (CafScript) rather than lines *ending* with binary operators (CoffeeScript). Usually the first line is 'fixed.' It's the other lines which you may want to change their order of execution. Line-start-binary-operators let you re-order all but the first line easily. Line-end-binary-operators let you re-order all lines by the last-line - which I have found is usually the wrong answer.



# Other Improvements / Refinements

### Auto 'do'
Do you ever have bugs because you forgot a "do"? I do all the time. I think defaulting to 'do' will cause less bugs.

(This needs performance testing and semantic refinement.)

```coffeescript
# CoffeeScript
for a in b
  do (a) ->
    -> a

# CaffeineScript
# for-block is an implicit closure
# If a function is created in the for-block, wrap all variables
# in a closure so each iteration gets its own copy.
# Only capture variables first-assigned in the for-block and not used outside.
for a in b
  -> a
```

### Smart '@' binding

Basically, make '->' work more consistently with other languages. Most the time we shouldn't have to think about '@' binding. Only in rare occasions should we have to override the default.

* In class definitions and not inside other explicit functions, -> works like CoffeeScript
* Inside an explicit function definitions, -> binds '@' to its enclosing scope. (like => in CoffeeScript)
* Overrides
  * ~> is always unbounded (-> in CoffeeScript)
  * => is always bounded (just like in CoffeeScript)

```coffeescript
# CoffeeScript
class Foo extends Art.Foundation.BaseObject
  @setter
    baz: (a) -> ...

  bar: (list) ->
    list.each (a) =>
      @baz = a

# CaffeineScript
class Foo extends Art.Foundation.BaseObject
  @setter
    baz: (a) -> ...

  bar: (list) ->
    list.each (a) ->
      @baz a
```

### map, each and for loops

CoffeeScript's 'for' loop is actually a 'map.' Sometimes you don't want that. This is both a performance and a semantic problem.

```coffeescript
# CoffeeScript
# create and return new array
(list) ->
  for element in list
    element.foo

# return list; doesn't create a new array
(list) ->
  for element in list
    @add element
  list

# CaffeineScript
# create and return new array
(list) ->
  array element from list
    element.foo

# return list; doesn't create a new array
(list) ->
  each element in list
    @add element
```

### Extended unquoted labels:

```coffeescript
# CoffeeScript
foo: 1
'foo.bar': 2
'foo-bar': 3

# CaffeineScript
foo: 1
foo.bar: 2
foo-bar: 3
```
