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
#### Syntax

```coffeescript
comprehension: type /from|in/? expression clauses
comprehension: type variableDefinition /from|in/ expression clauses

type:       /object|array|map|each|find/
clauses:    intoClause? byClause? whenClause? withClause?

intoClause: /into/    expression
byClause:   /by/      expression
whenClause: /when/    expression

withClause: /with|do/ expression
withClause: block
```

#### When
```coffeescript
# create a new array
# from every value in mySource
# that is true for: myTest value
array value in mySource when myTest value
```