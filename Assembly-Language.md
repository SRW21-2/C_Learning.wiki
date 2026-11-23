### What is Assembly Language?
Assembly language is any low-level programming language that maps to the way the target CPU works instead of being more like C, which is a language that uses compilers, linkers, etc., to then convert to the specific machine code of the target CPU. 
Machine code is generally generated from an assembly language, since writing 0s and 1s by hand to do anything useful on any remotely modern computer is simply a waste of time, so assembly is a very low-level abstraction that is a really big aid when it comes to doing stuff like writing an OS kernel [(example)](https://wiki.osdev.org/Bare_Bones#Writing_a_kernel_in_C++), but, for the most part, it is also generally a waste of time to write in assembly since languages like C and C++ (defined as [System programming languages](https://en.wikipedia.org/wiki/System_programming_language)) are, when used correctly, really good at writing low-level code and portability for other architectures.

x86-64 Assemblers:
* [NASM](https://www.nasm.us/) - x86-64 Assembler, uses intel syntax by default and is most likely the most directly used assembler for x86-64.
* [GAS](https://sourceware.org/binutils/docs/as/) - Part of the GNU Binutils, it is a family of assemblers for multiple architectures(including x86-64), and is the default machine code generator of [GCC](https://github.com/SRW21-2/C_Learning/wiki/GCC).
* [MASM](https://learn.microsoft.com/en-us/cpp/assembler/masm/masm-for-x64-ml64-exe?view=msvc-170) - Microsoft's x86-64 Assembler for Windows.


## Resources:
* https://wiki.osdev.org/Assembly - Explanation of what an assembly language is.
* https://wiki.osdev.org/Which_assembler_should_I_use%3F(x86) - Some recommendations on choosing an assembler for x86.
* https://github.com/mschwartz/assembly-tutorial - Small introduction to x86-64 Assembly.
* https://github.com/0xAX/asm - A small tutorial on x86-64 assembly showing different features, like calling C functions.
* https://tldp.org/HOWTO/Assembly-HOWTO/index.html - Old Linux x86 Assembly tutorial.
* https://0xinfection.xyz/reversing/ - Tutorial on Reverse Engineering that focuses on teaching x86, ARM-32, x86-64, ARM-64 and Pico Assembly in that order, specifically for OSes using the Linux kernel, but useful for other OS targets.