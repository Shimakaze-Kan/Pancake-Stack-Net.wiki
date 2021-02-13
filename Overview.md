# Menu
The menu has 5 elements.<br>
![Menu](https://i.imgur.com/4iOptDP.png)

## File
1. New<br>Clears the text editing area and information about the currently open file.
2. Open<br>Allows you to open source code files. Supported formats are .txt and .psc.
3. Save **(Ctrl+S)** <br>Saves edited code to file, if no file is currently open it works the same way as Save As.
4. Save As<br>Saves the code to a new file

## Format
1. Format<br>Opens a new window that allows you to change the font and its size
![Format](https://i.imgur.com/8XcqDig.png)<br>
2. Replace<br>Opens a sub-window that allows you to change parts of the text. This can also be achieved by using the keyboard **shortcut Ctrl+R**.<br>
![Replace](https://i.imgur.com/lPF3OoY.png)<br>
3. Word Wrap<br>Changes the behavior of text wrapping.
## Debugger
1. -nonewline flag<br>Click adds a flag<br>When the program takes input from the user, it takes it with the newline characters (\r\n). Setting this flag causes newline characters to not be fetched. (Unchecked by default)
2. -noinputinconsole flag<br>Click adds a flag<br>This flag causes the user input not to be visible in the console. (Unchecked by default)

## Compiler
1. -wait flag<br>Click adds a flag<br>This flag causes the compiled program to not close immediately after finishing execution. (Checked by default)
2. -nonewline flag<br>Click adds a flag<br>When the program takes input from the user, it takes it with the newline characters (\r\n). Setting this flag causes newline characters to not be fetched.

## Help
1. About<br>Shows a new about window<br>
![About](https://i.imgur.com/Z4AuLL4.png)<br>

# List of instructions
![ListOfInstructions](https://i.imgur.com/GQFSml7.png)<br>
When you hover the mouse over an item, a description of the instruction is displayed.

Clicking adds the given instruction to the end of the edited code.

# Function buttons
![FunctionButtons](https://i.imgur.com/Dnhd1Rx.png)<br>

1. Run **(F5)** <br>Retrieves code from the editing area and debugs it continuously
2. Stop **(Shift+F5)** <br>Terminates debugging, both in continuous and step by step mode
3. Next Instruction **(F10)** <br>Retrieves code from the editing area and debugs it step-by-step
4. Compile **(Ctrl+B)** <br>Compiles<br>**Note:** To compile you must first save the file

# Console and Input
![ConsoleAndInput](https://i.imgur.com/CqU7ciB.png)<br>
- The console is the place where output of the debugged program, runtime errors, parsing errors and messages from the compiler appear.
- Input is where input is taken from the user to the debugged program. If the debugged program is waiting for input, the control will automatically position the cursor. It will also display a message about waiting for input along with the expected type.

# Status Bar
![StatusBar](https://i.imgur.com/Ue8opgG.png)<br>
The status bar contains the name of the currently opened file.

In edit and continuous debug mode, the bar is blue, while in step-by-step debug mode it is orange.

# Zoom

If the mouse is over the window (not the place to edit text) and **Ctrl+mouse scroll up** is used, it will increase the font size in the editing area and the console.

Similarly, **Ctrl+mouse scroll down** reduces the font size.