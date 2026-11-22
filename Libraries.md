## C standard library:
**The C standard library, also referred to as libc, is a library defined by the various C ISO Standards, which means that there are different implementations of the "same" library [(see header files)](https://en.cppreference.com/c/header) like:**
- [GNU C Library](https://sourceware.org/glibc/) - GNU's implementation of libc, relatively complete.
- [LLVM glibc](https://libc.llvm.org/) - Another implementation of libc.
- [musl](https://musl.libc.org/) - [see wiki](https://wiki.musl-libc.org/) - Lighter implementation of libc in [comparison to glibc](https://wiki.musl-libc.org/functional-differences-from-glibc.html)

## General Purpose Libraries:

* [raylib](https://www.raylib.com/) - C99 [(See other language bindings)](https://github.com/raysan5/raylib/blob/master/BINDINGS.md) Library used mostly by game developers but with a lot of features [(see external libraries used by raylib)](https://github.com/raysan5/raylib/tree/master/src/external) for nearly anything desktop program-related like UI, audio, input handling, 3D Rendering, etc. [(see practical examples 1)](https://www.raylib.com/examples.html) [(2)](https://github.com/raysan5/raylib/tree/master/examples), even if your objective is to create a window with relative ease, this might be a good library for you.

* [SDL](https://www.libsdl.org/) - C89 [(See other language bindings)]() Kind of like raylib, but harder to use for a newcomer, take a look at their wiki to see examples of how to use the newest version: [SDL3](https://wiki.libsdl.org/SDL3/FrontPage), wiki for the older but with more widespread use across projects: [SDL2](https://wiki.libsdl.org/SDL2/FrontPage).

## User Interface Libraries:

**What is immediate-mode? How does it differ from retained-mode?**
* The two main paradigms of UI development of desktop applications, on which immediate-mode, on a very basic level, is when the entire UI is redrawn every frame of the program, and retain-mode is a way to separate the different UI elements as objects and modifies them whenever needed, all this by updating the [program state]() differently. (Very simplistic and inaccurate explanation, see: [1](https://oandre.gal/concepts/immediate-mode-vs-retained-mode/) [2](https://en.wikipedia.org/wiki/Immediate_mode_(computer_graphics)) [3](https://en.wikipedia.org/wiki/Retained_mode) [4(Windows-specific)](https://learn.microsoft.com/en-us/windows/win32/learnwin32/retained-mode-versus-immediate-mode)).

### Immediate-mode
* [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) - C89 Immediate-mode graphical user interface library, [documentation](https://immediate-mode-ui.github.io/Nuklear/)
* [Clay](https://github.com/nicbarker/clay) - C89 Immediate-mode [(with retained-mode capabilities)](https://github.com/nicbarker/clay#retained-mode-rendering) Layout library which is like CSS in C for desktop programs GUI development, can be used with [raylib](https://github.com/nicbarker/clay/tree/main/examples/raylib-multi-context) and [SDL](https://github.com/nicbarker/clay/tree/main/examples/SDL3-simple-demo) as rendering libraries. [Video by the author explaining how it work](https://www.youtube.com/watch?v=DYWTw19_8r4)
### Retained-mode
