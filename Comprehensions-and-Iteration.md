### Keywords

Each iterates through the source container:

* array - returns a new array; values are the results of the with-block
* object - returns a new object; values are the results of the with-block
* find - stops when the desired result is found; returns the result from the last with-block
* each - returns the source container

### Example

```coffeescript
myArray = 1 2 3

# shallow-clone of myArray
array myArray
# > 1, 2, 3

# new array with every value from myArray doubled
array value from myArray with value * 2
# > 2, 4, 6

# new object where they keys and values are the values from myArray
object myArray
# > 1: 1, 2: 2, 3: 3
```