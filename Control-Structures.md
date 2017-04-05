### Tail `if`, `unless`, `while`, and `until`

```coffeescript
foo if bar     # if bar then foo
foo unless bar # if !bar then foo
foo while bar  # while bar do foo
foo until bar  # while !bar do foo
```

### If, Unless
```coffeescript
if foo then bar
if foo then bar else baz
if foo
  bar
else
  baz

unless foo then bar else baz
# if !foo then bar else baz
```

### Basic Loops: `while` and `until`

These give you direct access to JavaScript's basic looping construct: `while`. 

COMING SOON: These blocks will define scopes, just like the Caffeine-Specific [[Comprehensions and Iteration]]. See also: [[Scoping]].

```coffeescript
while foo do bar
while foo
  bar

unless foo do bar
# while !foo do bar
```

### Disambiguation with Block Invocation

```coffeescript
if foo
    1
  2
# if foo(1) then 2
```
