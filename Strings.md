CaffeineScript has lots of nice, streamlined ways to express strings:

```coffeescript
# CaffeineScript
a = ""
  This is
  my multiline
  string without newlines.

b = """
  This is
  my multiline
  string with newlines.

c = "" To end of line string.
d = f :word-string, foo

# CoffeeScript
a = "
  This is
  my multiline
  string without newlines.
  "

b = """
  This is
  my multiline
  string with newlines.
  """
c = "To end of line string."
d = f "word-string", foo
```