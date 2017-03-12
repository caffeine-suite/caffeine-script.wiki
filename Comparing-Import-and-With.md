#### JavaScript's `with`

My concept of `import` is similar to JavaScript's built-in `with`. I know `with` is maligned, but I think it can be rehabilitated with slightly different semantics:

* [Some arguments against `with`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/with)
* CaffeineScript's `import` will be implemented as a load-time cost, not a runtime cost. Essentially, there should be little or no practical performance hit.
  * If needed, it could potentially be computed at compile-time.
* Since you can always view the generated javascript, CaffeineScript's `import` should be easier to understand.
* `import` best practices
  * `import` should only be used at load time
  * `import` should only be used with plain objects
  * Most the bad examples in the link above are, IMO, just bad uses of `with`. As with all powerful tools, including most programming constructs, you can shoot yourself in your foot if you use it incorrectly.
* Not-future-proof is the most interesting example in the link above.
  * If you use the best-practices from the previous bullet and only use `import` at the top-most level of each file to pull in values from libraries, you could still be susceptible to breakage due to language or library changes.
  * However, good code should never access globals - the values set on window/self/global - except for those defined by the EcmaScript standard.
  * Such code, using `import`, is only susceptible to breakage if the EcmaScript standard or a library *removes* a property or completely redefines it.
  * In either case, code without `import` would be just as susceptible.
