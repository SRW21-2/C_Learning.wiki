### There are various compilers for the C language, including both smaller projects that only cover some features of the oldest [standards'](https://github.com/SRW21-2/C_Learning/wiki/Language-Standards) or nearly everything the standards demand and even more compiler specific features.

### Therefore I will make the distinction between the fully featured compilers that include most stuff like optimization and more features like compiler extensions [(GCC](https://github.com/SRW21-2/C_Learning/wiki/GCC) and [Clang)](https://github.com/SRW21-2/C_Learning/wiki/Clang), and the smaller, hobbyist projects.

[Click here to see a (relatively) updated list of compiler features implemented](https://en.cppreference.com/c/compiler_support)

I am gonna list the different compilers that I think are relevant and link to resources about them, whether written by me or just their official source.

* [GNU C Compiler](https://gcc.gnu.org/) - The most commonly used C compiler on *nix-like environments - [View Page]()

* [Clang](https://clang.llvm.org/) - Another compiler that is very common on *nix-like environments - [View Page]()

* [Fil-C](https://fil-c.org/) - A compiler, based on Clang 20, that is not very commonly used by most programmers but that has a very interesting proposition: "Fil-C is a fanatically compatible memory-safe implementation of C and C++." - [View Page]()

* [TCC](https://bellard.org/tcc/) - A smaller implementation of the C language - [View Page]() 

***


## Compiler Extensions

C Compilers usually implement extensions which are not officially part of the [C Standard](https://github.com/SRW21-2/C_Learning/wiki/Language-Standards), and are usually exclusive to that compiler unless implemented by others, whether it be because those extensions are very useful (examples: [1](https://www.kernel.org/doc./htmldocs/kernel-hacking/conventions-gnu-extns.html), [2](https://maskray.me/blog/exploring-gnu-extensions-in-linux-kernel), [3](https://docs.kernel.org/process/programming-language.html#gnu-extensions), [4](https://sergioprado.blog/gcc-extensions-to-the-c-language/)) or because the newer C Standards define those extensions as part of them.

### Cross Compiler
Cross Compilers are important to compile programs for different platforms, since the compiler that is in use is usually only going to target the platform currently in use. Example of the -v command on GCC on a Linux system running on an x86-64 processor: x86_64-pc-linux-gnu | Same example of a GCC Cross-Compiler on Linux on an x86-64 CPU: x86_64-w64-mingw32-gcc.

[>>More on Cross-Compilers<<](https://github.com/SRW21-2/C_Learning/wiki/Cross-Compilers)

Misc Links:
https://wiki.osdev.org/Compiler
https://wiki.osdev.org/GCC_Cross-Compiler
