Related: [[Functional Programming]]

### What is Declarative Programming?

> A program that describes what computation should be performed, not how to compute it.

Facebook's [React](https://facebook.github.io/react/) and Imikimi's [ArtReact](https://github.com/imikimi/art-react) are examples of declarative style programming.

### Domain Specific Languages 

Declarative programming in an imperative language like JavaScript typically take the form of embedded DSLs. [BabelBridge](https://github.com/shanebdavis/babel-bridge-js) is a DSL for writing parsers. Below is an example a a complete Json parser using BabelBridge, written in CaffeineScript.

```coffeescript
import &BabelBridge

class JsonParser extends Parser

  @rule root: :object :array

  @rule array:
    "" '[' _? ']'
    "" '[' _? value commaValue* _? ']'

  @rule object:
    "" '{' _? '}'
    "" '{' _? pair commaPair* _? '}'

  @rule commaValue: "" _? ',' _? value
  @rule commaPair:  "" _? ',' _? pair
  @rule pair:       "" string _? ':' _? value

  @rule value: :object :array :number :string :true :false :null

  @rule string: /"(?:[^"\\]|\\(?:["\\\/bfnrt]|u[0-9a-fA-F]{4}))*"/
  @rule number: /-?(?:0|[1-9]\d*)(?:\.\d+)?(?:[eE][+-]?\d+)?/
  @rule true:   /true/
  @rule false:  /false/
  @rule null:   /null/
  @rule _:      /\ +/
```

### Enhancements to JavaScript that Support a Declarative Style 
* [[Class Definition]] which allow method invocation as well as declaration
* [[Blocks Instead of Brackets]]
* [[Object Literals]]
* [[Array Literals]]