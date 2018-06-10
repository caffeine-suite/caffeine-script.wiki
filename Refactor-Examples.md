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

Imagine you started with:

```coffeescript
{increment:{event, hour}} = details
```

Then you refactored so you already had `increment` available, and you just wanted to extract `event, hour`. Your code would now look like:

```coffeescript
{event, hour} = increment
```

* You have to remove one set or brackets - jumping your cursor around the document.
* You have to move increment to from the middle of the statement to the end.
* You have to delete 'details'.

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

```