## Beyond Destructuring Assignment

CoffeeScript and Javascript ES6 have destructuring assignment. At first it seems cool and elegant, but after using it for a few years, I've found it awkward and largely ineffective in all but the simplest cases:

* anything more than trivial [] and {} CS/ES6-pattern-assignment generally isn't worth it
  * isn't any more token-efficient than non-pattern assignment
  * it is hard to read since data flow is going right-to-left initially and then left-to-right
* CoffeeScript/ES6 destructuring returns the object being destructured. I have never found that useful. Instead, I usually want the extracted value returned, usually for testing in an if-statement if it is present.
* requires a lot of {} and [] matching
* NOTE: The old style of destructuring will continue to be supported. It's the same as ES6, so it will be familiar with JavaScript programmers, and it has slightly different semantics.

## Destructuring Assignment (with Brackets) - JavaScript-Style and CoffeeScript-Style

CaffeineScript fully supports [ES6 destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) syntax and semantics with one important difference. Ellipsis (...) come *after* not before. This is CoffeeScript-style as well as common English usage.

Examples

```coffeescript
[a, b] = [10, 20]
# a == 10, b == 20

[a, b, rest...] = 10, 20, 30, 40, 50
# a == 10, b == 20, c == 30, 40, 50

{a, b} = a: 10, b: 20
# a == 10, b == 20
```

NOTE: CoffeeScript destructuring features which are not supported by JavaScript are not currently supported: `[a..., b] = c` is *not supported*. (yet)

## Destructuring with `extract` - Caffeine-Script Style

Enter 'extract' - an alternative destructuring assignment syntax. Features:

* Data-flow direction is always the same direction: left-to-right
* Conditional extraction
* Returns the last value extracted - as long as all values could be extracted.
* Reduced tokens
* Pathed extraction

Example:
```coffeescript
# CafScript - 6 tokens
compile() extract compiled extract js
# OR
compile() extract compiled.js

# CoffeeScript - 10 tokens
{compiled:{js}} = compile()
# OR, without pattern assignment, its actually shorter - 8 tokens
js = compile().compiled.js
```

### Object Extraction
```coffeescript
# CafScript - 7 tokens
Engine extract Elements extract Base, Bitmap
# OR - 6 tokens
Engine extract Elements extract
  Base
  Bitmap

# CoffeeScript - 10 tokens
{Elements:{Base, Bitmap}} = Engine
# OR - 12 tokens
{Elements} = Engine
{Base, Bitmap} = Elements
```

### Array Extraction
```coffeescript
# CaffeineScript - 8 tokens
myArray extract [] a, b, c

# CaffeineScript alt - 6 tokens
myArray extract []
  a
  b
  c

# CoffeeScript - 9 tokens
[a, b, c] = myArray
```

### Conditional Extraction
```coffeescript
# CaffeineScript - 3 tokens
Engine extract? Elements

# CoffeeScript - 7 tokens
{Elements} = Engine if Engine
```

### Nested Conditional Extraction
```coffeescript
# CaffeineScript - 7 tokens
Engine extract? Elements extract? Base, Bitmap

# CoffeeScript - 15 tokens
{Elements:{Base, Bitmap}} = Engine if Engine?.Elements
```

### Pathed Extraction

The old way isn't too bad if you are just pathing the input object:
```coffeescript
# CaffeineScript - 5 tokens
Engine.Elements extract Base

# CoffeeScript - 7 tokens
{Base} = Engine.Elements
```

But when you get just a little more complex, the extract Syntax remains elegant while CS/ES6 starts to get ugly.

```coffeescript
# CaffeineScript - 7 tokens
Engine extract Core, Elements.Base

# CoffeeScript - 10 tokens
{Core, Elements:{Base}} = Engine
```

#### Pathing and Refactoring

Consider two lines of Caf vs CS. Each pair is logically the same before/after of a simple refactor. The Caf refactor is trivial while the CS one is complex and error prone.

```coffeescript
# CaffeineScript
Engine .             Elements extract Base, Bitmap # before
Engine extract Core, Elements extract Base, Bitmap # after

# CoffeeScript
                {Base, Bitmap}  = Engine.Elements # before
{Core, Elements:{Base, Bitmap}} = Engine          # after
```

### Default Extraction
```coffeescript
# CaffeineScript - 10 tokens
Engine extract? Elements extract?
  Base = default1
  Bitmap = default2

# CoffeeScript - 19 tokens
{Elements:{Base = default1, Bitmap = default2}} = Engine if Engine?.Elements
```

### Function Argument Extraction with Defaults
```coffeescript
# CaffeineScript - 7 tokens
(extract? a, b) ->

# CoffeeScript - 13 tokens
(options = {}) ->
  {a, b} = options
```
### Function Argument Extraction with Defaults AND Unextracted Argument Capture

A constant frustration of mine with CoffeeScript is I want to extract some values from an argument, but I also need access to that argument later. There is no good way to do this in CoffeeScript or ES6. By separating 'extract' from normal assignment, there is no longer a syntax ambiguity to have defaults, extraction and named arguments:

```coffeescript
# CaffeineScript - 14 tokens
(options = {} extract a = 1, b = 2) ->
# OR 12 tokens
(options extract? a = 1, b = 2) ->

# CoffeeScript - 17 tokens
(options = {}) ->
  {a = 1, b = 2} = options
```

## Extract's Return-Value

Used in an expression, extract returns all the extracted values &&ed together in order. Effectively:

* if all values could be extracted, it returns the last one
* else it returns the first falsish value

```coffeescript
# CafScript
if MyLib extract foo bar baz
  foo bar baz()
else throw new Error "Expected MyLib to have foo, bar and baz!"
```
```coffeescript
# CafScript
if MyLib?.foo extract? boo
  boo()
else throw new Error "Failed to find MyLib.foo.boo!"
```

Works like other binary operators
```coffeescript
# CaffeineScript - 4 tokens
... # long complex expression
extract a, b

# CoffeeScript - 6 tokens
{a, b} = ... # long complex expression
```