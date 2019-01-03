Instruction tags go inside `@{`...`}` and affect the control flow of the template.  By themselves, they do not print anything.

If an instruction tag is on a line by itself, any whitespace on that line (including the newline at the end) will not be rendered when evaluating the template.

# if, else if, else

The block of an if statement is rendered if the condition evaluates to a truthy value.  Falsey values are `false`, `0`, `0.0`, `""`, `[]`, `{}`, and `null`, and everything else is truthy.
```
@{if condition}
stuff here will be rendered/executed if condition is true
@{end}
```
```
@{if condition}
stuff here will be rendered/executed if condition is true
@{else}
stuff here will be rendered/executed if condition is false
@{end}
```
```
@{if condition1}
stuff here will be rendered/executed if condition1 is true
@{else if condition2}
stuff here will be rendered/executed if condition1 is false and condition2 is true
@{end}
```
Because whitespace is ignored when instructions are on a line by themselves, we can use tabbing to make our code more readable without putting unnecessary whitespace in the rendered output.
```
@{if condition1}
    @{if condition 2}
stuff here will be rendered/executed if condition1 and condition 2 are true
    @{else}
stuff here will be rendered/executed if condition1 is true and condition 2 is false.
    @{end}
@{end}
```
Notice that we don't tab in the actual content of the blocks.  Doing so would affect the output.

# for
Like in Python, for loops only iterate over sequences.  If you want a traditional for loop, such as `for i = 0; i < 10; i++`, use `for i in range(10)`. See Functions for details.

The sequence can be either an iterable value, or a string, in which case the loop iterates over the characters in the string.
```
@{for item in sequence}
Look at this ${item}!
@{end}
```
For loops can also iterate over a sequence tuples.  Just declare two or more loop variables.  The `zip` function here turns two or more sequences into a single sequence of tuples.
```
@{for item1, item2 in zip(sequence1, sequence2)}
Look at this ${item1}, which pairs nicely with this ${item2}!
@{end}
```

# set
Sets the value of a variable.  Like in Python, there are no scopes defined by if blocks or for loops.  Scopes are only  separated by templates.  (That is, when calling another template with the `template` function, setting variables in the called template won't affect the template calling it.)
```
@{set a = 1, b = 2}
@{set c = "hello"}
@{set d = true}
@{set e, f, g = [4, 5, 6]}
```

# print
For debugging purposes.  Prints the result of the expression to the console or other logging device.
```
@{if !item.type}
@{print 'help, we have an undefined ' + item}
{@end}
```