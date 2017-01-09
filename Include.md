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

Currently, the first 5-20 lines of all my files are wasted extracting values from libraries. These need to be constantly updated as I use new parts from my libraries in each file. Also, they tend to accumulate junk over time; I rarely remove extracted values no longer need.

### Simple Example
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
