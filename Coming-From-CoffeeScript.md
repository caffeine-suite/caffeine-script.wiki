
### Object and Array Literals

* commas after string or number literals are optional
* implicit array
  * two or more items in a list when only one item is expected: `1, 2`
blocks instead of matching:
```coffeescript

[]      # []
[] 1    # [1]

# the following are all equivalent to: [1, 2]
[] 1 2  
[] 1, 2 
[]
  1
  2
```