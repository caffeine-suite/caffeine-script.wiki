### Keywords

Each iterates through the source container:

* array - returns a new array; values are the results of the with-block
* object - returns a new object; values are the results of the with-block
* find - stops when the desired result is found; returns the result from the last with-block
* each - returns the source container

### Conical Form

```coffeescript
# one-liner
(array|object|each|find) [myV[, myK] from] mySource [into myExpression] [when myExpression] [with myExpression]

# with-block
(array|object|each|find) [myV[, myK] from] mySource [into myExpression] [when myExpression] 
  # with-block goes here, last statement is the with-block return-value
  statements
```

```coffeescript
# shallow clone
array mySource
array from mySource
array v from mySource
array v from mySource with v
array v from mySource
  v
```

### Examples

#### array
```coffeescript
myArray = 1 2 3

# shallow-clone of myArray
array myArray
# > 1, 2, 3

# with double-values
array value from myArray with value * 2
# > 2, 4, 6
```

#### object

```coffeescript
# new object where they keys and values are the values from myArray
object myArray
# > 1: 1, 2: 2, 3: 3

# with double-values
object value from myArray with value * 2
# > 1: 2, 2: 4, 3: 6
```

#### find
```coffeescript
# find the first value > 2
find value from myArray when value > 2

# same by using 'with'
find value from myArray with if value > 2 then value
# > 3

# same, but return double the found-value
find value from myArray when value > 2 with value * 2
# > 6
```