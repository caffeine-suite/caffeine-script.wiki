I'm a very visual person. My first attempt at writing a programming language was 100% visual - with flow-chart-like diagrams. The reality, though, is nothing is more concise than language for expressing code. However, I still believe strongly in the visual design of a language. We read 100x more code than we write. Therefor, designing a language to be read is extremely important. One aspect of achieving that are using the principles of graphic design:

* alignment
* contrast
* proximity
* repetition
* white Space

> source: [
5 Basic Principles Of Graphic Design You Take For Granted Everyday](http://www.makeuseof.com/tag/5-basic-principles-graphic-design-take-granted-everyday/)

### Alignment

```coffeescript
# JavaScript
fields = {
  mediaAspectRatio:   {type: "short"},
  mediaUrl:           {type: "keyword"},
  mediaByteLength:    {type: "integer"},
  mediaFocus:         {type: "object"},
  mediaColorInfo:     {type: "object"},
  mediaDimensions:    {type: "object"}
};

# CoffeeScript
fields = 
  mediaAspectRatio:   type: "short"          
  mediaUrl:           type: "keyword",  index: false      
  mediaByteLength:    type: "integer",  index: false      
  mediaFocus:         type: "object",   index: false     
  mediaColorInfo:     type: "object",   index: false     
  mediaDimensions:    type: "object",   index: false     

# CaffeineScript
fields = 
  mediaAspectRatio:   type: :short          
  mediaUrl:           type: :keyword    index: false      
  mediaByteLength:    type: :integer    index: false      
  mediaFocus:         type: :object     index: false     
  mediaColorInfo:     type: :object     index: false     
  mediaDimensions:    type: :object     index: false     
```