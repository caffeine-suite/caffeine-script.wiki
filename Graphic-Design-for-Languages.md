I'm a very visual person. My first attempt at writing a programming language was 100% visual - with flow-chart-like diagrams. The reality, though, is nothing is more concise than language for expressing code. However, I still believe strongly in the visual design of a language. We read 100x more code than we write. Therefor, designing a language to be read is extremely important. One aspect of achieving that are using the principles of graphic design:

* alignment
* contrast
* proximity
* repetition
* white Space

> source: [
5 Basic Principles Of Graphic Design You Take For Granted Everyday](http://www.makeuseof.com/tag/5-basic-principles-graphic-design-take-granted-everyday/)

### Alignment

Alignment-oriented features enhance both reading and editing. Together with editors that let you do column-based editing (like SublimeText), CaffeineScript's [[optional-commas]] make it trivial to add the extra "index" field to the end of every item in the `fields` object.

```coffeescript
# JavaScript
#  not aligned: some brackets ({}), colons (:), close-quotes("), some commas (,)
#  inconsistent repetition: trailing comma (,)
fields = {
  mediaAspectRatio:   {type: "short",   index: true  },
  mediaUrl:           {type: "keyword", index: false },
  mediaByteLength:    {type: "integer", index: false },
  mediaFocus:         {type: "object",  index: false },
  mediaColorInfo:     {type: "object",  index: false },
  mediaDimensions:    {type: "object",  index: false }
};

# CoffeeScript - better opportunities for alignment
#  not aligned: colons (:), close-quotes("), commas (,)
fields =
  mediaAspectRatio:   type: "short",    index: true
  mediaUrl:           type: "keyword",  index: false
  mediaByteLength:    type: "integer",  index: false
  mediaFocus:         type: "object",   index: false
  mediaColorInfo:     type: "object",   index: false
  mediaDimensions:    type: "object",   index: false

# CaffeineScript - great opportunities for alignment
#  not aligned: colons (:)
fields =
  mediaAspectRatio:   type: :short      index: true
  mediaUrl:           type: :keyword    index: false
  mediaByteLength:    type: :integer    index: false
  mediaFocus:         type: :object     index: false
  mediaColorInfo:     type: :object     index: false
  mediaDimensions:    type: :object     index: false
```

### Repetition

Inconsistent Repetition Example: From the *Alignment* example above: In JavaScript, arrays, object literals and function arguments require *inner-commas*. When place one per line, this means the last line must not have an end-comma. This makes reading slightly harder because it's more information for the brain to process, but more significantly, it makes edits like changing the order of a list significantly more difficult and error-prone.