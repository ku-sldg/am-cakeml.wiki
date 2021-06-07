# Compiler versions
Released CakeML compilers can be found here: https://github.com/CakeML/cakeml/releases. There are two versions of the compiler. "cake-x64-64" is the CakeML compiler that runs on x86-64 machines, and produces 64-bit code (x86-64 by default, but other targets available with compiler flags). "cake-x64-32" is the CakeML compiler that runs on x86-64 that produces arm32 code.

If you want a version of the CakeML compiler that runs on a system other than x86-64, you will have to compile it from scratch (instructions on https://github.com/CakeML/cakeml). This takes a lot of memory and time.

The tarball includes a `how_to.md` file with some basic instructions on the language and compiling. It also includes a makefile for simple CakeML programs. This makefile is inadequate if you wish to support multiple CakeML or C source files.

The `cake.S` file is the pre-built portion of the CakeML compiler. It needs to be compiled against `basis_ffi.c` (also in the tarball). Invoking `make cake` in this folder will perform this step, and produces the CakeML compiler (called "cake").

You may wish to move/copy this executable such that it is on your system path (or extend your system path to this folder). The am-cakeml build files expect to find it on the system path, but you may also specify the location of the CakeML compiler manually.

# Building CakeML applications manually

There are two steps to building a CakeML program. First, you must compile the CakeML component by piping in your CakeML source, and getting the output from stdout:
```sh
cake < foo.cml > foo.S
```
This will compile `foo.cml`, and produce the assembly file `foo.S`.

Note that the CakeML compiler only supports one CakeML source file, so if we have multiple, we will have to first concatenate them together like so:
```sh
cat foo_1.cml foo_2.cml ... foo_n.cml > foo.cml
cake < foo.cml > foo.S
```
where `foo_1.cml`, `foo_2.cml`, ..., `foo_n.cml` are all of your CakeML source files. Take note to concatenate your CakeML source files in an appropriate order which respects their dependencies.

The second step is to compile the generated assembly file against any necessary C files, i.e. those which define the necessary FFI functions. Every CakeML program must at least be compiled against `basis_ffi.c`, as this defines all of the FFI functions used by the standard library, and in recent version of the compiler, also provides the program's entry function. If you are not defining any of your own FFI functions, you may finish the compilation with the following command:
```sh
cc -o foo foo.S basis_ffi.c
```
If you need to add your own C source files, i.e. to define your own FFI functions, you should invoke the command like so:
```sh
cc -o foo foo.S basis_ffi.c myffi_1.c myffi_2.c ... myffi_n.c
```
where `myffi_1.c`, `myffi_2.c`, ..., `myffi_n.c` are all your C source files. Note that you can also use C flags here if needed to make the binary static, to affect the optimization level, etc.