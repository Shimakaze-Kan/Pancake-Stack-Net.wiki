Programs compiled with this compiler will run on .Net Framework (>= v4.7.2)

## Compiler flags
The compiler has 2 flags that can be set.

These are:
- -wait<br>This flag causes the compiled program to not close immediately after finishing execution. In the IDE this flag is set by default.
- -nonewline<br>When the program takes input from the user, it takes it with the newline characters (\r\n). Setting this flag causes newline characters to not be fetched.<br>**Note:** When retrieving a numeric value, the compiled program retrieves the entire line, so this flag has no effect on this instruction.

## Compiling from command line
To compile the program, the invocation must follow this pattern:
```console
PancakeStack_Compiler.exe source_code output_name -wait -nonewline
```
Flags are of course optional.

