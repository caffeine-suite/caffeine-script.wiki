# Programming with Caffeine

CaffeineScript makes programming more wonderful, code more beautiful and programmers more productive. It is a lean, high-level language that empowers you to get the most out of any JavaScript runtime.

### Built on JavaScript

CaffeineScript, or CafScript for short, is inspired by CoffeeScript. CaffeineScript starts where CoffeeScript left off. If CoffeeScript's motto is "it's just JavaScript," Caffeine's is 'built on JavaScript.' JavaScript is a powerful, yet low-level assembly language. No-one should hand-code assembly-language. CaffeineScript strives to get the most out of the *ideals* of JavaScript while moving beyond its limitations.

With respect to JavaScript, CaffeineScript's priorities are:

1. maximize programmer productivity
2. generate fast JavaScript
4. generate lean JavaScript
5. generate human-readable JavaScript

### Install

```bash
npm install caffeine-script
```

Where to go next: [[Get Started]]

### Why CaffeineScript?

It maximizes your productivity, blah, blah. But does it really? (yes) 

Who cares! It's lean, agile and fun! And you can do cool things like this:

#### Examples of Literals
```coffeescript
1d:
  1 2 3,
  4 5 6,
  7 8 9

2d:
  1 2 3
  4 5 6
  7 8 9

# JavaScript: 
# {
#   "1d": [1, 2, 3, 4, 5, 6, 7, 8, 9],
#   "2d": [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
# };
```

```coffeescript
nameToColor: 
  red:   :#f00
  green: :#0f0

colorToName: 
  #f00:  :red
  #0f0:  :green

# JavaScript:
# {
#   nameToColor: { red: "#f00", green: "#0f0" },
#   colorToName: { "#f00": "red", "#0f0": "green" }
# };
```

```coffeescript
users = 
  id: 123, username: :shanebdavis, age: 41, fullName: "" Shane Brinkman-Davis Delamore
  id: 456, username: :george123,   age: 23, fullName: "" George Washington

# JavaScript:
# let users = [
#   {id: 123, username: "shanebdavis", age: 41, "Shane Brinkman-Davis Delamore"}, 
#   {id: 456, username: "george123",   age: 23, "George Washington"}
# ];
```

#### Module and Declarative-Style Api Example
```coffeescript
import &DomBuilder

Div
  "" Click this link to learn about an awesome language:

  A
    href:  :http://CafScript.com
    style: fontSize: 24px

    :CafScript

# JavaScript:
# let {Div, A} = require('dom-builder');
# module.exports = Div(
#   'Click this link to learn about an awesome language: ',
#   A({href: 'http://CafScript.com', style: {fontSize: '24px'}}, 'CafScript')
# );
```

## CaffeineScript and CoffeeScript

I owe a debt of gratitude to Jeremy Ashkenas, the author of CoffeeScript. It is my primary inspiration, and what the CaffeineScript compiler was originally written in. You can read more about how CoffeeScript inspired me to write CaffeineScript in the wiki: [Coming from CoffeeScript](https://github.com/shanebdavis/caffeine-script/wiki/Coming-from-CoffeeScript).