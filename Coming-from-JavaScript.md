ES6 adds a lot of nice things to JavaScript, but didn't address JavaScript's three biggest shortcomings: 

* syntax
* everything should return a value
* JavaScript's warts

#### Syntax
I believe strongly in 'less is more.' JavaScript's syntax is horrible. We can do so much better:
```coffeescript
# CaffeineScript - 18 tokens and 1 token-matching: #{}
import &MyFramework

class HelloMessage extends Component
  render: ->
    Div "" Hello #{@props.name}.

render HelloMessage name: :Bob
```

```javascript
// ES6 - 54 tokens and 11 token-matchings: 5x(), 3x{}, 1x${}, 1x`` and 1x''
var {createFactory, render, Div} = require('MyFramework'); 

var HelloMessage = (class HelloMessage extends Component { 
  render: () => Div(`Hello ${this.props.name}.`); 
}).createWithPostCreate(); 

render(HelloMessage({
  name: 'Bob'
})); 
```

#### Everything Should Return a Value

It's hard to underestimate the impact of a language built on functions when much of the language is non-functional i.e. doesn't return a value:

* functions don't return a value unless you manually add 'return'
* Some of the many constructs that don't return values:
  * if then
  * try catch
  * switch
  
#### CaffeineScript is a Human-Language

* It dramatically reduces the number of tokens required to code.
* It ensures everything returns a value so you can program in a functional way.
* It avoids JavaScript's pitfalls:
  * JavaScript's == and != are dangerous. CafScript compiles == and != into ===, and !==.

#### JavaScript ES6 is a Machine-Language

JavaScript should be considered a machine-langauge. It is more machine-friendly than human-friendly. And that's great! Like the JVM, it's a runtime that is available on all platforms. Even better than JVM byte-codes, Javascript is vaguely human-readable. As such, it's easy to inspect the generated code and see what's going on under the CaffeineScript hood.

#### WARTS

- equality (== vs ===) (Caf == and != are compiled to === and !==)
- truth (only false, null and undefined should be falseish) (TODO - not in Caf yet)
- undefined vs null (undefined is an unfortunate concept; I'd like to reduce the usage of undefined, but since I don't know how to solve problems such as "null >= is true in javascript", CaffeineScript will return undefined in all the places CoffeeScript does)
- "#{[1,2,3]}" should be "123" (TODO - Caf can fix this for interpolation without breaking other code)
- "#{null}" should be "" (TODO - fix for interpolation; for "#{undefined}", it should either be "" or it could be undefined if we manage to eliminate undefined from everywhere except for where a variable or prop is literally undefined).
- Certain keywords are statements only - they can't be used in an expression. Ex: foo ? throw new Error : 123. There is absolutely no need for these limitations.

#### ES6 Specific Problems

Many of these cannot be solved by CaffeineScript.

- () => {} functions don't have 'arguments' but functions(){} do - inconsistent
- class limitations don't allow statements or defining value properties
- You can't declare a class with the same name twice.
- Class functions cannot be invoked. They are different, and yet the only way to detect that programmatically is to use toString() and look for /^class/.
- Iterators return a new object for each iteration. My experience is Javascript's most difficult performance challenges is creating too many objects and overloading the GC. Maybe optimizes magically avoid the object creation, but in my experience they don't tend to do a very good job of that. If not, iterators in JavaScript are useless whenever performance matters.
- [a, b...] = c is OK, but [a..., b] = c is not