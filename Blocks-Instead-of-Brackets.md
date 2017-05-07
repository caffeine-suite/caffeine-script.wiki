This is one of CaffeineScript's primary strategies for [[eliminating bracket-matching]].

## Features Using Blocks
* [[String Literals]]
* [[Object Literals]]
* [[Array Literals]]
* [[Comments]]
* [[Function Invocation]]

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


### Complete Indent-Block Parsing

CaffeineScript is founded on the idea that it is possible to do Indent-Block parsing consistently and universally throughout the language. Other indent-based languages (Python, CoffeeScript) resort to hacks to parse indent-blocks, which are inherently *context sensitive* with LALR parsers which can only parse *contex-free* syntax. The hack is they, essentially, insert "{" and "}" brackets around the detected blocks in the lexer pass. This approach is fundamentally incompatible with indent-based comments, indent-based-strings and other constructs which change how the contents of a given block is parsed. It wouldn't work to insert "{" and "}" around a string-block.

* [Parsing Python](http://blog.nullspace.io/obvious-python-parser.html)
* [CoffeeScript's Lexer](https://github.com/jashkenas/coffeescript/blob/master/src/lexer.coffee) (search for 'INDENT' and 'OUTDENT')

It took me several months to figure out how to achieve "complete indent-block parsing" efficiently. My answer was to combined [parsing-expression-grammars (PEG)](https://en.wikipedia.org/wiki/Parsing_expression_grammar) with 'sub-parsing.' Basically, while parsing, when a block, matching a particular rule is expected and the start of a block is detected, a new parser is instantiated and run over the contents of the *deindented* block source-text. 

Example:
```coffeescript
# input:
if foo
  bar()
  if baz
    boom()
  bam()

# deindented, subparsed block #1
bar()
if baz
  boom()
bam()

# deindented, subpared block #2
boom()
```

While subparsing is relatively streightforward, it only works with PEGs, which combine both the lexing and parsing step into one. The result is my [BabelBridgeJS](https://github.com/shanebdavis/babel-bridge-js) parser library. This library stands on its own, and you can use it to write your own parsers, optionally with complete-indent-block-parsing support.