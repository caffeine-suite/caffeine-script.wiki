# Notes On Converting from CoffeeScript

### Semantic Changes

Compiles, but means something different.
* `foo bar: 1, 2` is interpreted as `foo({bar: [1, 2]});` in CaffeineScript
* Tail comprehensions are gone. `value + 1 array value in myArray` is interpreted as `value + [1, array value in myArray with value]`. Use instead: `array value in myArray with value + 1`.

### Syntactic Changes

Won't compile.

* `for ... in/of` is gone. Replace for with each or array depending on what you want the return-value to be.
