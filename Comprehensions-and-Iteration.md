### Keywords

Each iterates through the source container:

* array - returns a new array; values are the results of the with-block
* object - returns a new object; values are the results of the with-block
* find - stops when the desired result is found; returns the result from the last with-block
* each - returns the source container

### Example

```coffeescript
array value, index from myArray with value + 1
```