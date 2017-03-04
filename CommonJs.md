
### Implicit Require

Requiring a lot of things? Having to edit your require statements a lot when you refactor? Smart-require reduces syntax and does a compile-time-search for the file you are requesting to generate the actual require-string. This makes moving files around in your project much easier. Also, if you reference a require more than once, it only requires it the first time and then access the local variable every other time.

### Implicit Exports

The return value of the file is the exports for the module. As with any other statements-block, the last statement of the top-level file block is the return value.

### Example
```coffeescript
# CaffeineScript
&ArtSuite
&MyLocalFile
&MyLocalDir/AnotherFile
{log} = &ArtSuite

class Foo 
  # ...
```

```coffeescript
# CoffeeScript
ArtSuite = require 'art-suite'
MyLocalFile = require './my_local_file'
AnotherFile = require '../myLocalDir/another-file'
{log} = ArtFile

module.exports = class Foo
  # ...
```