### Types of Atomic Literals

* [[String Literals]]
* [[Number Literals]]
* [[Keyword Literals]]

### Atomic Literals and Value-Lists

Value-Lists primarily show up in [[Array Literals]], [[Object Literals]], and [[Function Invocation]]. In all these cases, *commas are optional* following an atomic-literal-value:

```
a = 1 2 3
b = red: #f00  green: #0f0  blue: #00f
c = functionTaking4Strings :the :quick :brown :fox
```