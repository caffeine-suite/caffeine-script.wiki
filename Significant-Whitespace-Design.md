## Guiding Principle

If comparing two possible interpretations, compare the two under the lens if common code edits and use the principle of least surprise (POLS).

### Example 1

For example, how should we interpret this?

```coffeescript
foo 
  1, 2

# is it this?
foo(1, 2);        # interpretation 1

# or is it this?
foo([1, 2]);      # interpretation 2
```

Now consider these two edits:

```coffeescript
foo 1, 2

# insert new line and indent thus moving "1, 2"
foo 
  1, 2
```

versus:

```coffeescript
foo 
  1, 2

# add second parameter, not touching "1, 2" at all
foo 
  1, 2
  "alice"
```

1. under interpretation 1
  * Inserting a newline+indent doesn't change the interpretation. In other words, inserting a block doesn't do anything.
  * However, adding a second parameter to an existing block changes `foo(1, 2)` into `foo([1, 2],"alice")`. It changes the interpretation of "1, 2" from two parameters into an implicit array.
2. under interpretation 2
  * converting to a block and moving "1, 2" physically in the code changes its interpretation from `foo(1, 2)` to `foo([1, 2])`
  * adding a second parameter, and not touching "1, 2" at all, doesn't change its interpretation at all: `foo([1, 2])` to `foo([1, 2], "alice")`


### Example 2

For example, how should we interpret this?

```coffeescript
# snippet #1
a = 1

# ----- versus:

# snippet #2
a =  
  1

# ----- versus:

# snippet #3
a =
  1
  2
```

The interpretation of #1 and #3 are already fixed at `a = 1;` and `a = [1, 2];` respectively, but how should #2 be interpreted?

Snippet #2 interpretation options:

1. `a = 1;`
2. `a = [1];`

If I used exactly the same logic as above, in Example #1, I should choose interpretation #2. However, there is something else going on which applies under POLS: what 'kind of thing' are we interpreting in all 3 cases? Because this is an assignment, what is on the right of the '=' is some sort of value. 
