Three CaffeineScript features come together to dramatically improve working with CommonJs modules:

* [[Auto Require]]
* [[Auto Import]]
* [[Auto Export]]

### Example

```coffeescript
import &DomBuilder

Div
  "" Click this link to learn about an awesome language:

  A
    href:  :http://CafScript.com
    style: fontSize: 24px

    :CafScript
```

#### 88% Reduction In Module-Specific Code

Take the example above. It is a trivial bit of code, and yet there is almost 90% less module-specific code. In larger, more real-world examples, CaffeineScript eliminates even more module-specific code relative to JavaScript or CoffeeScript. 

Take the example above. After removing all the non-module-specific code, CaffeineScript has just 2 tokens. JavaScript has 16!

See: [[Measuring Tokens]]

```coffeescript
# CaffeineScript: 2 Tokens
import &DomBuilder
# ...
```

```javascript
// JavaScript: 16 Tokens
let {Div, A} = require( 'dom-builder' );
module.exports = // ...
```

## Auto Export

The return value of the file is the exports for the module. As with any other statements-block, the last statement of the file is its return value.

### Example
```coffeescript
# CaffeineScript
class Foo extends &MyBaseClass
  bar: -> "foo bar"
```

```javascript
// JavaScript
module.exports = class Foo extends require('./MyBaseClass') {
  bar() {return "foo bar";}
};
```



## Motivation

> The easier something is, the more it'll get used.

Modularization is good. In fact, it is perhaps our strongest tool for managing complexity. I believe encouraging more modularization is a good idea. I make aggressive use of modules, but even I don't do it as much as I should. I often put too much in one module because of the extra friction it takes to create and maintain a each new module.

Imagine the scenario where you have a 1000-line module with two classes in it(*), and you want to split it into two files, one for each class. Typically you'll keep one class in the old file and create a new file for the other. Typically, the two files will have in common a similar, but not identical set of imports, and the same exports pattern. Typically you might copy the imports and exports to the new file. Cut and paste the class definition into the new file, and then update its indention and possibly some () and {}s. It's a non-trivial amount of work, and it's already wrong. You are importing too much in both cases. Determining which imports are actually need in each file can be an excruciating process of searching, trail and error. It's so bad that I often don't bother. However, leaving it unfixed has insidious consequences. Unnecessary includes can confuse other people reading the file. Their first assumption is its here for a reason. If they think it's important they may go on a wild goose-chase, in some cases wasting hours, only to figure out it isn't important at all.

The other major problem is duplicate imports violate [[DRY]]. If you need to refactor the libraries you may need to update all the imports using those libraries. Worse, if you didn't clean up your imports, you may break files that aren't actually dependent on the changed library. 

CaffeineScript's [[auto import]], auto-require and auto-export eliminate 99% of these problems. There is still limited code duplication since each file still needs to list what libraries to import, but imports are much more resilient against breakage due to changes in those libraries. Further, splitting factoring a class into its own module involves no more than one line of copied code, the imports, and a simple cut-copy-paste-deindent of the class.

* *Usually there should only be one class per file. Classes are effectively modules and putting them in separate files promotes code reuse. 
