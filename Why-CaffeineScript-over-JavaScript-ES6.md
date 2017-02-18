ES6 adds a lot of nice things to JavaScript, but didn't address JavaScript's two biggest shortcomings: 

* syntax
* everything should return a value

#### Syntax

```coffeescript
# CaffeineScript - 20 tokens and 1 token-matching: #{}
# (Please excuse the poor syntax highlighting - github doesn't support CaffeineScript yet...)
import &MyFramework

class HelloMessage extends Component
  render: ->
    Div '' Hello #{@props.name}.

render HelloMessage name: :Bob
```

```javascript
// ES6 - 44 tokens and 10 token-matchings: 4x(), 3x{}, 1x${}, 1x`` and 1x''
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
  * JavaScript's == and != are dangroups. CafScript compiles == and != into ===, and !==.

#### JavaScript ES6 is a Machine-Language

IMO, JavaScript should be considered a machine-langauge. It is more machine-friendly than human-friendly. And that's great! Like the JVM, it's a runtime that is available on all platforms. Even better than JVM byte-codes, Javascript is vaguely human-readable. As such, it's easy to inspect the generated code and see what's going on under the CaffeineScript hood.

