# CaffeineScript Variable Scopes

# Auto Variable Declaration (Auto-Lets)

Variables are automatically declared in the top-most scope where they are assigned.

Example:
```coffeescript
# CaffeineScript
global.b = 2
a = -> b = 3
a()
Math.max 1, b # 2

# JavaScript:
global.b = 2;
let a = function() {
  let b;
  return (b = 3);
};
a();
Math.max(1, global.b);
```
versus:
```coffeescript
# CaffeineScript
b = 2
a = -> b = 3
a()
Math.max 1, b # 3

# JavaScript:
let b = 2;
let a = function() {
  return (b = 3);
};
a();
Math.max(1, global.b);
```

# The Scopes

* [[Function Definition]]
* [[Class Definition]]
* [[Comprehensions and Iteration]]
* [[Control Structures]] (while and until loops)

# Compared with CoffeeScript

CaffeineScript's auto-lets are much the same as CoffeeScript's, with one big difference: the body of the `with/do` clause of a comprehension also defines a scope.