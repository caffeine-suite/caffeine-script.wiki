![GLOBALS ARE BAD, M'KAY?](https://cdn.meme.am/cache/instances/folder984/500x/76823984/mr-mackey-globals-are-bad-mkay.jpg)

CaffeineScript handles globals a bit different from JavaScript:

* Values read, but not assigned, are imported from the global namespace once, at module load-time.
  * Accessing a global that is not defined returns an `undefined` value. It doesn't raise an exception. Reason: consistency
* Use `global.foo` to directly read or write current, global values.
  * CaffeineScript's runtime defines 'global' for all JavaScript environments - NODE.Js and Browsers.
  * Browsers: `global == window == self`
  * NODE.js: `global` is already defined
