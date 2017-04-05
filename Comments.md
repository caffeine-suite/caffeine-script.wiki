### To-EOL Comments

The standard 'script' hash-tag-to-EOL comments are supported with one caveot. They must be followed by at least one whitespace.
```coffeescript
# a comment
#
# The line above, also a comment

color = #FF0  # <- #FF0 is a string
```

### Block Comments

```
##
  Everything indented after a double ## is a comment.
  
  Even #, ##, ###, /* and */.

  ##    
    Which means, for the first time in any language I know, 
    you can block-comment-out another block-comment.

    Can't do it in:
      C/C++, Java, JavaScript, Ruby, CoffeeScript, 
      Objective-C, Swift, Python, Perl...

##Also, this is a comment
##      This is a comment
##This
  and this
  are comments.
```

###