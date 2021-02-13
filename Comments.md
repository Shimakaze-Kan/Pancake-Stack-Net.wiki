This implementation supports single-line comments, known from languages such as c++, c# and Java.

Example:
```console
Put this spanking pancake on top!//test
Put this spanking pancake on top! //comment

//comment in empty line

Put this spanking pancake on top! // 111
```

You can read on the esolang wiki that you can use labels as comments.

Example:
```console
Put this X pancake on top!
How about a hotcake?
[ReadInputFromUser]
Show me a pancake!
```

But it is **dangerous**

Consider a situation like this
```console
[StartOfProgram]
How about a hotcake?
Show me a pancake!
Eat all of the pancakes!
```

Since label is the first instruction and there is no value on the stack yet, a runtime error will occur.

```console
Runtime error: stack is empty, line 1
```

A similar situation can occur if all values are pulled from the stack and the next instruction is label.

```console
Put this X pancake on top!
Eat the pancake on top!
[Comment]
Eat all of the pancakes!
```

Then

```console
Runtime error: stack is empty, line 3
```