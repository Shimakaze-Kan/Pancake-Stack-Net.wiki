## Prerequisites
Make sure you have .Net Framework installed at least version 4.7.2. This should not be a problem since it comes preinstalled on Windows.

## How to run a compiled version
1. Download the latest release
2. Extract Executable.zip
3. Double-click on IDE.exe

## How to compile from source
1. Clone the repository
2. Open PancakeStack_NET.sln in Visual Studio
3. Build the solution (Ctrl+Shift+B)

Everything should be set up, if you are having trouble building the soluion make sure:
- IDE is Startup Project
- "Post-build event command line" in Building Events for IDE project contains:
```bash
if $(ConfigurationName) == Debug xcopy /y "$(SolutionDir)PancakeStack_Compiler\bin\Debug\*.*" "$(TargetDir)"
if $(ConfigurationName) == Release xcopy /y "$(SolutionDir)PancakeStack_Compiler\bin\Release\*.*" "$(TargetDir)"
```
- In Solution properties > Configuration Properties > Configuration, IDE and PancakeStack_Compiler Configuration is set to Release
