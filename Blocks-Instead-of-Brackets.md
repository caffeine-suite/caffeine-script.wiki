Parenthesis indicate a failure of communication between the programmer and the compiler. They indicated the programmer had to override the default interpretation because it was wrong.

I've wasted too many months (years?!?) of my life searching for mismatched begin/end-blocks, brackets, quotes, etc. CoffeeScript's indention-based blocks help, but there are still lots of places matching delimiters are required. CaffeineScript all but eliminates the need for matching delimiters with consistent, universal application of block indention.

Incidentally, I had to invent my own parser to do this. Learn more: [BabelBridge](https://github.com/shanebdavis/babel-bridge-js).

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

#### Block Arrays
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

## Features Using Blocks
* [[Strings]]
* [[Array and Object Literals]]


