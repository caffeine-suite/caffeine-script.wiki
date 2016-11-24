#### Basic forms
```coffeescript
# all these these return a new array of every value in mySource
array mySource 
array myValue in mySource
array myValue in mySource with myValue
array myIndex, myValue in mySource with myValue

# with-clause specified as a block
array myIndex, myValue in mySource
  myValue
```

#### When
```coffeescript
# create a new array
# from ever value in mySource
# that is true for: myTest value
array value in mySource when myTest value
```