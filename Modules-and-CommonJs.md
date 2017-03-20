Related: [[Auto Import]]

## Example

```coffeescript
import &DomBuilder

Div
  "" Click this link to learn about an awesome language:

  A
    href:  :http://CafScript.com
    style: fontSize: 24px

    :CafScript
```

#### Comparison
```coffeescript
# import 
  &DomBuilder
###
Div
  "" Click this link to learn about an awesome language:

  A
    href:  :http://CafScript.com
    style: fontSize: 24px

    :CafScript
###
```

```javascript
let {Div, A} = require( /* 'dom-builder' */ );
module.exports = # Div(
#   'Click this link to learn about an awesome language: ',
#  A({href: 'http://CafScript.com', style: {fontSize: '24px'}}, 'CafScript')
# );
```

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