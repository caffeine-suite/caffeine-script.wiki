# CaffeineScript Variable Scopes

# Auto Variable Declaration (Auto-Lets)

Variables are automatically declared in the top-most scope where they are assigned.

Example:
```coffeescript
# CaffeineScript
a = 2
a + b

->
  b = 3

# JavaScript:
a = 2;
a + b;
return function() {
  let b;
  return (b = 3);
};
```

# The Scopes

* [[Function Definition]]
* [[Class Definition]]
* [[Comprehensions and Iteration]]
* [[Control Structures]] (while and until loops)

# Compared with CoffeeScript

CaffeineScript's auto-lets are much the same as CoffeeScript's, with one big difference: the body of the `with/do` clause of a comprehension also defines a scope.