# Introduction to Embedded Linux Home work 1
## Toolchain
aarch64-linux-gnu 11.04
## Commands to build
		export CROSS_COMPILE=aarch64-linux-gnu-
		make
## Dynamic Linkage Inspection
1. See the first NEED record in hello_dependencies.txt
2. `print_message` "undefined" in symbol 6 listed in hello_symbols.txt, and defined in symbol 8 of libmessage_symbols.txt.
3. glibc 2.17 (see symbol 7 in libmessage_symbols.txt).

