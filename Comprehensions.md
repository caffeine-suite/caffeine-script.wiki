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

#### Types

Comprehensions start with a reserved word which indicates the *type* of the comprehension. The types are:

* True Comprehensions
  * `array` returns a new array
  * `object` returns a new object
  * `map` returns a new Map
* Comprehension-like loops
  * `each` returns the 


#### Syntax

```coffeescript
comprehension: type /from|in/? fromClause optionalClauses
comprehension: type variableDefinition /from|in/ fromClause optionalClauses

type:                 /object|array|map|each|find/
fromClause:                    expression

optionalClauses: intoClause? byClause? whenClause? withClause?
intoClause: /into/             expression
byClause:   /by/               expression
whenClause: /when|while|until/ expression
withClause: /with|do/          expression
withClause: block
```

#### When
```coffeescript
# create a new array
# from every value in mySource
# that is true for: myTest value
array value in mySource when myTest value
```