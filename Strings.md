CaffeineScript has lots of nice, streamlined ways to express strings:

```coffeescript
# CaffeineScript
a = "" To end of line string.
b = :word-string

c = ""
  This is
  my multiline
  string without newlines.

d = """
  This is
  my multiline
  string with newlines.
```

```javascript
// JavaScript
a = "To end of line string."; 
b = "word-string"; 
c = "This is my multiline string without newlines."; 
d = "This is\nmy multiline\nstring with newlines.";
```

### Unquoted Strings

There are several forms of strings which do not require quotes:

#### Staring with Colon (:)

Start with a : and every non-space, comma, newline or EOF character after it will be part of the string:

```coffeescript
:werd == "werd"
:http://cafscript.com == "http://cafscript.com"
```