Assembly language is any low-level programming language that maps to the way the target CPU works instead of being more like C, which is a language that uses compilers, linkers, etc., to then convert to the specific machine code of the target CPU, and that machine code is generally generated from an assembly language, since writing 0s and 1s by hand to do anything useful on any remotely modern computer is simply a waste of time, so assembly is a very low-level abstraction that is a really big aid when it comes to doing stuff like writing an OS kernel [(example)](https://wiki.osdev.org/Bare_Bones#Writing_a_kernel_in_C++).


## Resources:
* https://wiki.osdev.org/Assembly - Explanation of what an assembly language is.
* https://github.com/mschwartz/assembly-tutorial - Small introduction to x86-64 Assembly.
* https://0xinfection.xyz/reversing/ - Tutorial on Reverse Engineering that teaches x86, ARM-32, x86-64, ARM-64 and Pico Assembly in that order.