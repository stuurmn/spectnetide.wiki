ZX Spectrum would not be interesting without creating Z80 Assembly programs. 
The IDE provides this functionality with the help of straightforward tools.

In this article, you will learn how easy is to create and run a simple 
program written in Z80 assembly.

## Create a ZX Spectrum Project with Z80 Assembly Code

1. Run the __File|New|Project__ command (Ctrl+Shift+N), select the __ZX Spectrum__
tab and choose the __ZX Spectrum Code Discovery__ project type. Specify a project name
(use __SimpleZ80Code__).

2. Add a new Z80 Assembly file (use the __Add New Item__ command) to the __SimpleZ80Code__ project
and name it __Symbols.z80Asm__. Change its content to this line:

```
MainEx: .equ #12ac
```

3. Add another Z80 Assembly file (__Code.z80Asm__) to the project.
4. Type this short code into __Code.z80asm__:

```
; Code file
#include "Symbols.z80Asm"

    .org #8000
    ld a,#04
    out (#fe),a
    jp MainEx
```

This short code sets the border color to green, and immediately jumps to
the main execution cycle (`MainEx`) of the ZX Spectrum ROM, which accepts 
BASIC commands.

## Run the code

The context menu of __`.z80Asm`__ files contains a command, __Run Z80 program__, 
which does exacly what its name suggest.

![z80Asm Context Menu](./Figures/Z80AsmIntroduction/Z80AsmContextMenu.png)

When you invoke it, it compiles the Z80 assembly code into Z80 binary code. 
When the compilation is completed, it starts (restarts) the ZX Spectrum virtual machine.
After the startup, it loads the binary code and executes it.

When you run the __Code.z80Asm__ file, it works as expected, and sets the
border color to green:

![z80Asm Context Menu](./Figures/Z80AsmIntroduction/GreenBorder.png)

## Check Compilation Errors

Of course, your Z80 assembly code may contain errors. For example, if you 
change the content of the __Code.z80Asm__ file to this, you add an error:

```
; Code file
#include "Symbols.z80Asm"

    .org #8000
    ld c,#04
    out (#fe),c
    jp MainEx
```

When you try to run this code, the IDE shows the Error List tool window with
the message that shows the issue:

![z80Asm Context Menu](./Figures/Z80AsmIntroduction/CompileError.png)
