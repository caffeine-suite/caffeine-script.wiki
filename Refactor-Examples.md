### `each` <=> `find`

I discovered this cool pattern for testing code. If the actual code needs to process a big list, but you want to just test to make sure processing one item works, you can switch back and forth easily by using `find`. 

```coffeescript
# process whole list
each item from list
  process item

# process just first item
# NOTE: process needs to return a true-ish value
find item from list
  process item
```

This is particularly useful if list is an object, not an array. There is no way in javascript to select "the first" property from an object.

You might want to unit-test `process`, but in my case, I was doing integration tests with real data, but I didn't want to have to do a big run for every test. A simple swap to 'find' while developing worked great.

### Object denormalization: `{}=` vs `extract`

```coffeescript
# Refactor example. Imagine you refactored so you've already extracted
# 'increment'.
# You had:

{increment:{event, hour}} = details

# But you needed to change it to:
{event, hour} = increment

# That's 3 deletions and replacement; easy to screw up.

# Now, we extract:
details extract increment extract event, hour

# becomes:
increment extract event, hour

# two easy deltions!

```