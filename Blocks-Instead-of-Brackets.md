I've wasted too many months (years?!?) of my life searching for mismatched begin/end-blocks, brackets, quotes, etc. CoffeeScript's indention-based blocks help, but there are still lots of places matching delimiters are required. Let's eliminated the need for all matching delimiters and just use block indention.

### New Block-Types in CaffeineScript
#### Block Method Invocation
```coffeescript
Div
  'Click this link to learn about an awesome language: '
  A href: 'http://CafScript.com', 'CafScript'
```

  
#### Block Strings
```coffeescript
log ""
  The rest of this indented area is in the string.
  Even this: '"" """'
  Because it is indented, almost nothing needs to be escaped.
```

#### Block Comments
```coffeescript
##
  All indented lines after a double ## are escaped!
  All characters are legal, including any sequence of: / * #
```

#### Syntax Highlighting Note

This is github's CoffeeScript syntax highlighting. It's close enough to help, I think, but please excuse when it is wrong for CaffeineScript. I look forward to github syntax highlighting support for CaffeineScript!

## Features Using Blocks
* [[Strings]]
* [[Array and Object Literals]]


