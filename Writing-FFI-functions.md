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

# FFI functions and undefined symbols

Let's look at the object file CakeML generates for MyPrint.cml:
```sh
cc -c MyPrint.S -o MyPrint.o
nm -u MyPrint.o
                U cml_exit
                U ffimy_print
                U ffiwrite
```
If we compare this to the object file we looked at [here](https://github.com/ku-sldg/am-cakeml/wiki/The-CakeML-compiler), we notice an extra undefined symbol: `ffimy_print`. For every FFI function `#(foo)`, the CakeML compiler will include an undefined symbol `ffifoo` in the binary. CakeML essentially acts as C would when it sees the external function declaration: `extern void ffifoo(uint8_t *c, long clen, uint8_t *a, long alen);`.