This is one of CaffeineScript's primary strategies for [[eliminating bracket-matching]].

### Examples

```coffeescript
turn left || right
&& dont worry
# turn(left || right) && dont(worry)
```

```coffeescript
url || defaultUrl
.split :/
# (url || defaultUrl).split("/")
```

```coffeescript
ageInDays = (epochSeconds) ->
  Date.now() / 1000 - epochSeconds
  / 60 * 60 * 24

# JavaScript:
# let ageInDays = function(epochSeconds) {
#   return (Date.now() / 1000 - epochSeconds) / (60 * 60 * 24);
# };
```

### Benefits

The ability to start a line with a dot (.) or other binary operator reduces syntax and increases readability.

CaffeineScript's binary-operator-line-starts are:
  * Predictable
  * Editable - changing the order of lines has a straightforward result
  * Reduces the needs for ()s
  * Works after *all* statements and expressions

### Two Simple Rules

1. starting a line with '.' applies the '.' operator to the return result of the previous line
  * think of it as-if the previous line had ()s around the whole line
  * or, think of it as a binary operator with the lowest precedence
2. indenting and starting a line with '.' acts as-if there was no newline
  * it directly apples to the last token on the previous line
  * or, think of it as a binary operator with the highest precedence

### Dot-Line-Starts
```Coffeescript
# CaffeineScript
new MyClass
.foo()
```

```javascript
// JavaScript
new MyClass().foo();
```

### Indented Dot-Line-Starts
```coffeescript
# CaffeineScript
new MyClass
  .getSomeOtherClass()
```

```javascript
// Javascript
new MyClass.getSomeOtherClass();
```

### Mixed Indented and Non-Indented Dot-Line-Starts
```coffeescript
# CaffeineScript
new MyClass
  .a 1
  .b 2
.foo "hi"
.bar "bye"
```
```javascript
// Javascript
(new MyClass.a(1).b(2)).foo("hi").bar("bye");
```

### With Control Statements
It works after 'if' and all other kinds of control statements.

```coffeescript
# CaffeineScript
if foo
  foo 1
else
  1
.myMethod 123
```

```javascript
// Javascript
(foo ? foo(a) : 1).myMethod(123);
```

### With Assignment
```coffeescript
# CaffeineScript
foo = bar
  .fud()
```

```javascript
// JavaScript
foo = bar.fud();
```

And the other way around:
```coffeescript
# CaffeineScript
foo = bar
.fud()
```
```javascript
// Javascript
(foo = bar).fud();
```

### Other Binary Operators
The exact same logic applies to all binary operators.
```coffeescript
# CaffeineScript - 15 tokens
encodedBitmap
|| file && readAsBinaryString file
|| sourceUrl && RestClient.get sourceUrl
  || defaultUrl
```
```javascript
// Javascript - 24 tokens
encodedBitmap ||
  (file && readAsBinaryString(file)) ||
  (sourceUrl && RestClient.get(sourceUrl || defaultUrl));
```

### Binary Operator Line Ends

When a line ends with a binary operator, one of two things can follow:

* **an unindented expression** is interpreted as-if there was no new-line
* **a value-block** returns a single value or, if more than one value is provided, an implicit array

NOTE: You cannot end a line with a dot (.).

```coffeescript
a || b ||
c
# a || (b || c) 

a || b ||
  c
# a || (b || c) 

a || b ||
  c
  d
# a || (b || [c, d]) 
```

### Beneficial for Refactoring

It's easier to refactor the *order* of a chain of lines *starting* with binary operators (CafScript) rather than lines *ending* with binary operators (CoffeeScript). Usually the first line is 'fixed.' It's the other lines which you may want to change their order of execution. Line-start-binary-operators let you re-order all but the first line easily. Line-end-binary-operators let you re-order all lines but the last-line - which I have found is usually the wrong answer.
