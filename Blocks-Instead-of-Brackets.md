This is one of CaffeineScript's primary strategies for [[eliminating bracket-matching]].

## Features Using Blocks
* [[String Literals]]
* [[Object Literals]]
* [[Array Literals]]
* [[Comments]]
* [[Function Invocation]]

### Parsing Blocks

Incidentally, I had to invent my own parser to do this. Learn more: [BabelBridge](https://github.com/shanebdavis/babel-bridge-js).

### New Block-Types in CaffeineScript
#### Block [[Function Invocation]]
```coffeescript
Div
  'Click this link to learn about an awesome language: '
  A href: 'http://CafScript.com', 'CafScript'
```

  
#### Block [[String Literals]]
```coffeescript
log ""
  The rest of this indented area is in the string.
  Even this: '"" """'
  Because it is indented, almost nothing needs to be escaped.
```

#### Block [[Array Literals]]
```coffeescript
log []
  1
  2
  3
```


#### Block Comments
```coffeescript
##
  All indented lines after a double ## are escaped!
  All characters are legal, including any sequence of: / * #
```

#### Syntax Highlighting Note

This is github's CoffeeScript syntax highlighting. It's close enough to help, I think, but please excuse when it is wrong for CaffeineScript. I look forward to github syntax highlighting support for CaffeineScript! If you, like me, want to see custom syntax highlighting supported on GitHub, contribute to this [GitHub conversation](https://github.com/github/linguist/issues/2598).

### Code-Collapsing Editors

A surprising advantage (to me) of going 100% with indented blocks is the code-collapsing feature of editors like SublimeText work perfectly for *everything*. Not only can you collapse code-blocks, but you can collapse string-blocks and comment blocks with equal ease.
