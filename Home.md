# Programming with Caffeine

CaffeineScript makes programming more wonderful, code more beautiful and programmers more productive. It is a lean, high-level language that empowers you to get the most out of any JavaScript runtime.

### Built on JavaScript

CaffeineScript, or CafScript for short, is inspired by CoffeeScript. CaffeineScript starts where CoffeeScript left off. If CoffeeScript's motto is "it's just JavaScript," Caffeine's is 'built on JavaScript.' JavaScript is a powerful, yet low-level assembly language. No-one should hand-code assembly-language. CaffeineScript strives to get the most out of the *ideals* of JavaScript while moving beyond its limitations.

With respect to JavaScript, CaffeineScript's priorities are:

1. maximize programmer productivity
2. generate fast JavaScript
4. generate lean JavaScript
5. generate human-readable JavaScript

### Wiki TOC

* About the Language
  * [[CaffeineScript Design]]
  * [[Documentation]]

* Highlights
  * [[Blocks Instead of Brackets]]
  * [[Everything Returns a Value]]
  * [[CommonJs]] 
  * [[Array and Object Literals]]
  * [[Extract]]
  * [[Include]]
  * [[Strings]]
  * [[Binary Operator Line Starts]]

* [[Programmer Productivity]]
  * [[Preventing Bugs]] before they happen

* Comparing with CoffeeScript and JavaScript
  * [[Coming from CoffeeScript]]
  * [[Coming from JavaScript]]

### Why CaffeineScript?

It maximizes your productivity, blah, blah. But does it really? (yes) 

Who cares! It's lean, agile and fun! And you can do cool things like this:

```coffeescript
# CaffeineScript
a:
  1 2 3
  4 5 6
  7 8 9
```
```javascript
// JavaScript:
{a: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]};
```

and this...
```coffeescript
# CaffeineScript
match:
  pattern: :blah   action: -> :boring
  pattern: :zoom   action: -> :fast
```
```javascript
// JavaScript:
{match: [
  {pattern: 'blah', action: (function() {return 'boring';})}, 
  {pattern: 'zoom', action: (function() {return 'fast';})}
]};
```

or this...
```coffeescript
# CaffeineScript
import &DomBuilder

Div
  'Click this link to learn about an awesome language: '
  A href: 'http://CafScript.com', 'CafScript'
```
```javascript
// JavaScript
let {Div, A} = require('dom-builder');

module.exports = Div(
  'Click this link to learn about an awesome language: ',
  A({href: 'http://CafScript.com'}, 'CafScript')
);
```
