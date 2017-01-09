## Automatic Library Extraction with Include

The new keyword `include` automatically imports any unassigned variable references from the specified library-objects, and, failing that, from the global namespace:

### Example

Include allows you to do this:

```coffeescript
# CaffeineScript
include
  &ArtFoundation
  &ArtAtomic
  &ArtReact
```

Instead of this:
```coffeescript

# CoffeeScript
Foundation = require "art-foundation"
Atomic = require "art-atomic"
React = require "art-react"

{log, capitalize} = Foundation
{point, hslColor} = Atomic
{
  createComponentFactory
  Component
  CanvasElement
  Element
  RectangleElement
  TextElement
  arrayWithout
} = React
```

### Motivation

Manual library extraction has several problems:

* Busy work: It's verbose, and it's something the compiler can do for us.
* Error prone: I constantly have to fix errors due to not including the right things.
* Garbage: An included value that is not used causes no errors, but it has a runtime cost as well as cluttering up source files.

### Another, Simpler Example
```coffeescript
# CaffeineScript
include Foundation
merge b, c

# CoffeeScript
{merge = global.merge} = Foundation
merge b, c

# JavaScript
let {merge = global.merge} = Foundation;
merge(a, b);
```

### Vs Javascript 'with'

Include looks a bit like the maligned Javascript 'with,' but there are significant differences:
[[Comparing Include and With]]
