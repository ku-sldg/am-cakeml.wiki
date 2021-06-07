# CakeML compiler versions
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

# Adding FFI functions
CakeML allows you to interface with C code through their FFI functionality. This is often necessary if the functionality you require is not offered by the standard library.

The syntax for calling an FFI function from CakeML is `#(foo) arg out`, where "foo" is the name of the FFI function, "arg" is a string which serves as input to the FFI function, and "out" is a byte array, which the FFI function mutates to write the output. Note that a string and a byte array have the same underlying representation in CakeML; the primary difference between the two is that a byte array is mutable while a string is immutable.

FFI functions in CakeML differ from regular functions in that they must always be fully applied. A fully applied FFI functions evaluates to unit.

To interact with byte arrays, you may use the standard library Word8Array structure. This provides very primitive operators. You may find the BString structure (in utils/ByteString.sml) to be more convenient. This aims to abstract the notion of byte strings, and hopefully provide a cleaner interface. You can convert between `bstrings`s and `byte_array`s with `BString.toByteArray` and `BString.fromByteArray`. 

On the C side of this FFI function, you will need to provide a C function with the following signature: `void ffifoo(char * arg, long arg_len, char * out, long out_len)`. An FFI function name in C must always begin with "ffi", and then is followed by the name used by CakeML. The first argument, `arg`, is a direct pointer to the CakeML string passed to the FFI function (so don't write to it! CakeML strings are supposed to be immutable). The `arg_len` parameter is the size of `arg`. The `out` parameter points to the CakeML byte array passed to the FFI function, to which you will want to write your output. Finally, the `out_len` parameter is the length of the byte array. You may change the name of these arguments, but not their types (or at least the size of their types, i.e. you can substitute `uint8_t` for `char`, or insert a type descriptor like `const`).

# An FFI Example

Let's create a CakeML source file called `MyPrint.cml`, with the following code:
```sml
val _ =
  let val out_buffer = Word8Array.array 1 (Word8.fromInt 0)
   in #(my_print) "Hello World!\n" out_buffer;
      print (
        "FFI result: " ^
        Int.toString (Word8.toInt (Word8Array.sub out_buffer 0)) ^
        "\n")
  end
```
Here, we are calling the `my_print` FFI function with the input `"Hello World!\n"`, and providing it a one-byte-long output buffer. We then print the output buffer byte after the FFI function call.

Now, we provide a definition for the `my_print` FFI function in `my_print_ffi.c`:
```c
#include <stdint.h>
#include <stdio.h>

void ffimy_print(const uint8_t * arg, const long arg_len, uint8_t * out, const long out_len) {
  printf("Printing from C: %s", (char *)arg);
  if (out_len >= 1)
    out[0] = 1;    
}
```
This will print the input of the FFI function, and then write "1" to the output buffer. Note that we aren't checking the value of `arg_len`. This is because CakeML actually ensures that `arg` is null-terminated, in case we want to interpret it's contents as a C string, as we do here.

To manually compile this example, we do the following:
```sh
cake < MyPrint.cml > MyPrint.S
cc -o MyPrint MyPrint.S basis_ffi.c my_print_ffi.c
```
Finally, we run the program and observe the results:
```
./MyPrint
Printing from C: Hello World!
FFI result: 1
```