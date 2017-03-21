Related: [[Smart Import]], [[Auto Export]], [[Modules and CommonJs]]

Requiring a lot of things? Having to edit your require statements a lot when you refactor? 

Smart-require reduces syntax and does a compile-time-search for the file you are requesting to generate the actual require-string. This makes moving files around in your project much easier. Also, if you reference a require more than once, it only requires it the first time and then access the local variable every other time.


#### Requiring Local Modules
Example: At compile-time, limited search is performed to find the 'path' module. Let's assume it's in the same directory.
```coffeescript
&Path
# Equals: Path = require './path'
```

#### Requiring Node Modules and NPMs
If a local-module is not found, CaffeineScript looks for a Node Module or NPM.

Example: At compile-time, CaffeineScript finds the node-module 'path'.
```coffeescript
&Path
# Equals: Path = require 'path'
```

#### Pathing

When requiring node-modules or local modules you can also append a path to require specific files or subdirectories.

```coffeescript
&ArtStandardLib/Types
# Equals: Types = require 'art-standard-lib/Types'

&MyLocalParentDirectory/ASubDir/ASubFile
# The result is determined by a compile-time search of your directory structure.
# Example result: Types = require '../../myLocalParentDirectory/a-sub-dir/a_sub_file'
```

#### Case Sensitivity

Though CaffeineScript uses a case-normalizing algorithm when looking for modules, the case of your require-string still matters. It is used, exactly as provided, as the local-variable name which is set with the module's exports.

```coffeescript
&path
&pAtH
# Equals, respectively: 
#   path = require 'path'
#   pAtH = require 'path'
```

#### Algorithm
* normalized-case comparison
  * The required-string and all tested file-names are normalized before testing for equality.
  * Normalize: `(name) -> require('art-standard-lib').upperCamelCase name`
* auto-requiring local modules
  * Search in the source-file's directory first for matching files or directories.
  * Then search each parent directory in turn stopping at sourceRoot. 
    * The sourceRoot is detected as the directory with either `package.json` or `caffeine-mc.config.caf`
    * COMING SOON: ".git/" will also be used to detect sourceRoot
  * Search only searches up the directory structure from the source-file. It does NOT search everywhere in the current package. To reference a peer directory, reference a common root and then append the appropriate pathing: `&CommonRootDirectory/PeerSubDir`.
    * I have an idea to enable full local-module searching, but I want a concrete use-case where it's a good idea. Please write me!
* auto-requiring node_modules
  * If a module is not found locally, look for a node-module/npm:
  * Given: `$MyNpm`
    * try `require 'my-npm'` 
    * try `require 'MyNpm'`
    * Otherwise, the compiler reports an error.
  * Cautions:
    * This assumes npm modules are dash-case or exactly your specified-case. It does not do a full normalized-case comparison like in the local-module case. Note, you can always use a manual-require: `require "my_module"`
    * When requiring an npm module with a path such as: `$MyNpm/Foo`, `$MyNpm` must resolve without the "/Foo" path. CaffeineScript resolves the root module first and then uses its more powerful file-pathing algorithm with full normalized-case-comparison. It compares normalized names just like auto-local-module requiring above. If your npm doesn't resolve without a path, try adding an empty `index.js` file in the root.
    * Ideally, both these could be fixed with a custom node_module resolver. Anyone want to help with that?
