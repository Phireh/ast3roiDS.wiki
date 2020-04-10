# Overview
Text exists inside the `C2D_Text` struct, which in turn needs a `C2D_TextBuf` temporal buffer. A third buffer that communicates with the `TextBuf` might be necessary depending on usage.

# Preparation
Before calling any function that does drawing of text make sure that you:

* Call `C2D_Flush()` if you're drawing in a different render target.
* Call `C2D_TargetClear(<target>, <color>)` with correct arguments.
* Call `C2D_SceneBegin(<target>)`

# Basic usage
## Initialization of text
```
char buf = "The string";
C2D_TextBuf textBuf = C2D_TextBufNew(MAX_STRING); // you may use strlen() or other ways of keeping count of the size
C2D_Text text;
C2D_TextParse(&text, &textBuf, buf);
C2D_TextOptimize(&text);
```
The above functions do not need to be called anymore if the string does not change and may be called before switching render targets and other drawing-related functions. `C2D_TextOptimize` is optional.

Every text object needs a `C2D_Text` struct, but the other buffers may be reused as need be for multiple strings.
## Drawing
```
C2D_DrawText(&text, C2D_WithColor, x, y, z, scalex, scaley, COLOR);
```
Please note that calling the drawing function without the `C2D_WithColor` flag and color will render black text, which may not be visible on screen. Also note that the `z` coordinate may render text *behind other objects*.

# Printing floats
## Context
When using `InitConsole()` to initialize a non-drawing screen, `printf()` can be used with its full functionality to print on screen as if it were *stdout* in a normal program.

However, when using `C2D_Text` and its drawing routines the usual `printf()` function is not available. One alternative is to create a local char buffer to store text and make use of the op...
## The problem
`printf`