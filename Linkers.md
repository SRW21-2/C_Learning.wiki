* [ld](https://sourceware.org/binutils/docs/ld/) - [GNU Binutils Page](https://www.gnu.org/software/binutils/) - [GCC Docs](https://gcc.gnu.org/onlinedocs/gcc-16.2.0/gcc/Link-Options.html) - GNU linker, widely used, tested, probably the most compatible of all linkers, but it is relatively slow [(benchmarks)](https://www.phibra.de/article/linker-benchmark.html), that's why gold was created, although gold is now unmaintained, so ld is still a viable option.
* [Gold]() - [GCC Docs](https://gcc.gnu.org/onlinedocs/gcc-16.2.0/gcc/Link-Options.html) - ELF-only, newer linker by the GNU Project, supposed to be a faster version of ld, was developed by a small team at google, but is now deprecated(was removed from binutils package in fedora linux and is distributed on a separate package) since google moved their interest to LLVM.
* [lld]()
* [MSVC Linker](https://learn.microsoft.com/en-us/cpp/build/reference/linking?view=msvc-170)
* [mold]()
*