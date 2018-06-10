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

This is a realworld example of an refactor I had to do which tripped me up because I was using `{}=`. I started with:

```coffeescript
{increment:{event, hour}} = details
```

Then I refactored so you I already had `increment` available, and I just wanted to extract `event, hour`. After some struggle, my code now looked like:

```coffeescript
{event, hour} = increment
```

I had to:
* remove the first bracket, find its matching bracket, and remove the second one
* move `increment` from the middle of the statement to the end
* delete 'details'

In other words:
* One bracket-matching-remove (ug)
* One token ('increment') precisely removed from the middle (without the ':') and replacing the token at the end ('details')

That's a surprisingly involved operation for what should be trivial.

##### Now, what if we used extract?

Start with:
```coffeescript
details extract increment extract event, hour
```

Becomes:
```coffeescript
increment extract event, hour
```

Just delete the first two tokens. Easy, and also in line with the mental complexity of the task. In my mind I describe the task as: "I don't need to extract from details anymore." So, in my mind, I think: "so I just need to remove the extract-from-details code." Which becomes, "delete 'details' and 'extract'." 

This nicely exemplifies my overall goal with CaffeineScript: Streamline the language to the point where the complexity of the code, and most importantly, refactoring that code, is on parity with the human-language ways we describe our code and refactoring it.
