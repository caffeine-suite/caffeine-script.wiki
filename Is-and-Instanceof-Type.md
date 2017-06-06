### is/isnt - for testing if an object is an exact type

In CaffeineScript, the `is` operator is a little different from CoffeeScript. You can think of it as: "A equals-or-is-typeof B". `isnt` is the same as `!(a is b)`.

* `a is b` is `true` iff one of these are true:
  - `a == b` (JavaScript ===)
  - `a.constructor == b`

This effectively obsoletes JavaScripts broken `typeof` operator.

```coffeescript
"hi" is String    # true
(->) is Function  # true
[] is Object      # false - yay!
[] is Array       # true - yay!
null is Object    # false - yay!
null is undefined # false
undefined is null # false

class Foo
foo = new Foo
foo is Foo        # true - yay!

a = null
a is null         # true

1 is 1      # true
1 is Number # true
{} is {}    # false - no deep equality

b = {}
b is b      # true - for any value of b
```

Note: The equality-aspect of 'is' was maintained from CoffeeScript because `null is null` requires equality testing, instead of constructor-based testing. Once we've allowed that, it seems illogical to not also allow `1 is 1` to be true.

### instanceof - for testing if an object is descended from another object

This is the standard JavaScript `instanceof` operator. It turns out it works much like CaffeineScript's `is` operator, it just also looks up the inheritance tree.