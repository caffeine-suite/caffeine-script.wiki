In many places CoffeeScript's parser fails to parse things which I think are logically consistent with the language definition. I don't consider these 'new' things in the CoffeeScript language, just things that would have been possible with better parsing technology. Usually these that work if you add some whitespace or parenthesis, but are compile errors as is.

With CaffeineScript I aim to make all these legal.

### Examples

This one-liner catch should return 123. Add one new-line to make it compile in CoffeeScript.
```coffeescript
try throw new Error
catch 123
```
