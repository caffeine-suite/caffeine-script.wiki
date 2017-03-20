Related: [[Auto Import]]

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

Take the example above. It is a trivial bit of code, and yet there is almost 90% less module-specific code. In larger, more real-world examples, CaffeineScript eliminates even more module-specific code relative to JavaScript or CoffeeScript. Below I have both the CaffeineScript and equivalent JavaScript code. I have commented out all but the module-specific parts. 

See: [[Measuring Tokens]]

##### CaffeineScript: 2 Tokens
```coffeescript
import &DomBuilder
###
Div
  "" Click this link to learn about an awesome language:

  A
    href:  :http://CafScript.com
    style: fontSize: 24px

    :CafScript
###
```

##### CaffeineScript: 16 Tokens
```javascript
let {Div, A} = require( 'dom-builder' );
module.exports = // Div(
//   'Click this link to learn about an awesome language: ',
//  A({href: 'http://CafScript.com', style: {fontSize: '24px'}}, 'CafScript')
// );
```



## Motivation

> The easier something is, the more it'll get used.

Modularization is good. In fact, it is perhaps our strongest tool for managing complexity. I believe encouraging more modularization is a good idea. I make aggressive use of modules, but even I don't do it as much as I should. I often put too much in one module because of the extra friction it takes to create and maintain a each new module.

Imagine the scenario where you have a 1000-line module with two classes in it(*), and you want to split it into two files, one for each class. Typically you'll keep one class in the old file and create a new file for the other. Typically, the two files will have in common a similar, but not identical set of imports, and the same exports pattern. Typically you might copy the imports and exports to the new file. Cut and paste the class definition into the new file, and then update its indention and possibly some () and {}s. It's a non-trivial amount of work, and it's already wrong. You are importing too much in both cases. Determining which imports are actually need in each file can be an excruciating process of searching, trail and error. It's so bad that I often don't bother. However, leaving it unfixed has insidious consequences. Unnecessary includes can confuse other people reading the file. Their first assumption is its here for a reason. If they think it's important they may go on a wild goose-chase, in some cases wasting hours, only to figure out it isn't important at all.

The other major problem is duplicate imports violate [[DRY]]. If you need to refactor the libraries you may need to update all the imports using those libraries. Worse, if you didn't clean up your imports, you may break files that aren't actually dependent on the changed library. 

CaffeineScript's auto-import and auto-export elliminate 99% of these problems. There is still limited code duplication since each file still needs to list what libraries to import, but auto-import is much more resilient against breakage due to changes in those libraries.

* *Usually there should only be one class per file. Classes are effectively modules and putting them in separate files promotes code reuse. 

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

### Auto Require

Requiring a lot of things? Having to edit your require statements a lot when you refactor? Smart-require reduces syntax and does a compile-time-search for the file you are requesting to generate the actual require-string. This makes moving files around in your project much easier. Also, if you reference a require more than once, it only requires it the first time and then access the local variable every other time.

#### Example

Requiring node-modules:
```coffeescript
&Path
# Path = require 'path'

&path
&pAtH
# The casing you choose to require with is:
#  - normalized for searching but,
#  - it is used exactly for your local variable name
# path = require 'path'
# pAtH = require 'path'

&ArtFoundation/Types
# Types = require 'art-foundation/Types'
```

Requiring local-modules:
```coffeescript
&Path
# if there is a file or directory with the same normalized name in the same directory:
# Path = require './path'

# if there is a file/dir with the same normalized name up one directory:
# Path = require '../path'

# etc...
# Path = require '../../path'

# Even if there is a file with the same normalized in a parent directory
# of this package, auto-require defaults to the node-module.
# Path = require 'path'

&Path/SubDir
# NOTE: sub-DiR is equal to SubDir under normalization
# SubDir = require './path/sub-DiR'
```
#### Algorithm
* auto-requiring local modules
  * Compares with normalized names: `(name) -> require('art-standard-lib').upperCamelCase name`
  * Searches in the source-file's directory first for matching files or dirs
  * Then searches each parent directory in turn until the sourceRoot is found. 
    * The sourceRoot is detected as the directory with either `package.json` or `caffeine-mc.config.caf`
  * Search only searches up the directory structure from the source-file. It does NOT search everywhere in the current package. To reference a peer directory: `&CommonRootDirectory/PeerSubDir`.
    * I have an idea to enable full local-module searching, but I want a concrete use-case where it's a good idea. Please write me!
* auto-requiring node_modules
  * If a module is not found locally, it is looked for in node_modules.
  * Given: `$MyNpm`, Caf converts the name to dash-case and attempts: `require.resolve "my-npm"`. If that succeeds, it generates the correct require statement, otherwise it reports an error.
  * Cautions:
    * This assumes npm modules are dash-case. If not, you'll need to do a normal. Ex: `require("myModule")`
    * When requiring an npm module with a path such as: `$MyNpm/Foo`, `$MyNpm` must resolve since the pathing uses a different algorithm from Nodes/Npms. It compares normalized names just like auto-local-module requiring above. If your npm doesn't resolve without a path, try adding an empty `index.js` file in the root.
    * Both these could be fixed with a custom node_module resolver. Anyone what to help with that?

### Auto Exports

The return value of the file is the exports for the module. As with any other statements-block, the last statement of the top-level-block is its return value.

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