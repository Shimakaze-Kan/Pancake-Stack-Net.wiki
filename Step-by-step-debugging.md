It can be started by clicking the Next Instruction button or pressing the F10 key.

Step-by-step debugging is that debugging mode where instructions are executed step-by-step.<br>

![StepByStepDebugging](https://raw.githubusercontent.com/Shimakaze-Kan/Pancake-Stack-Net/master/Screenshots/2.gif)<br>

To execute the next instruction, press Next Instruction button or press F10.

The line of code currently being executed will be highlighted in yellow.

On the right side of the window are the stack and label monitors.

## Stack Monitor
Displays the current state of the stack, as well as the number of items that are on it.

## Label Monitor
Displays current labels. Each record consists of 3 elements, the first contains the name of the label, the second shows the instruction number to which the label points, and the third element shows the actual line of code to jump to.

The two elements indicating the jump location are because the code may contain empty lines, or lines containing only comments, which of course will not be executed.

**Note:** The behavior of labels in this language is very unusual, so I recommend reading the language specification first.

**Note v2:** The behavior when encountering an instruction that takes input from the user, program termination, and end of execution are the same as in continuous debugging.