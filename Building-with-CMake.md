The am-cakeml repo uses CMake to automate the build procedure. 

To incorporate a new CakeML application into the CMake build scripts, create a new directory under `apps`. For this example, let's call the directory "myCakeProg". In this new directory `apps/myCakeProg`, create a file called `CMakeLists.txt`. The following statement must be put at the beginning of your new `CMakeLists.txt` file:
```cmake
cmake_minimum_require(VERSION 3.10.2)
```
This simply specifies the required CMake version.

Next, you should create a variable for your source files:
```cmake
get_files(my_src foo1.sml foo2.sml main.sml)
```
This function looks for the relative filepaths `foo1.sml`, `foo2.sml`, and `main.sml`, converts them to absolute paths, and stores them in the variable `my_src`. It also preserves the order. Make sure to order your sources to respect their dependencies.

The `get_files` function is variadic. Beyond the initial argument giving it the name of a variable, you may include any number of arguments representing how ever many source files.

If you want to include the AM source files, you can use the CMake variable `server_am_src`:
```cmake
get_files(my_src ${server_am_src} foo1.sml foo2.sml main.sml)
```
Note that the variable goes at the front of the list, since the latter files presumably depend on the AM source.

Next, you should invoke the `build_posix_am` function. 
```cmake
build_posix_am("myCakeProg" ${my_src})
```
This creates a build target for a CakeML binary `myCakeProg`, using the source files in the variable `my_src`. (It also compiles these CakeML sources against a number of C files providing extra FFI functionality to the AM.)

Finally, if you have any extra C source files, you can add them to the build target like so:
```cmake
get_files(my_c_src bar1.c bar2.c barn.c)
target_sources(myCakeProg PRIVATE ${my_c_src})
```

You can now build the program as described in the repo README, with the command `make myCakeProg`. The binary will appear in `build/apps/myCakeProg`.

## Template app
The basic skeleton for a new app is provided in `apps/template`. You may wish to copy this directory to start out, and then make changes as necessary.

## Cross-compiling

If you need to cross-compile the AM to another architecture (say from x86-64 to ARMv8), you will need to configure a number of CMake variables to fit your use case.

First, make sure you have the appropriate cross-compiler for C. For instance GCC's cross-compiler to 64-bit ARM is called `aarch64-linux-gnu-gcc` (which you can download on Ubuntu via `sudo apt install gcc-aarch64-linux-gnu`).

From your build directory, invoke `ccmake .` to bring up the configuration menu. First, change the `CMAKE_C_COMPILER` variable to `aarch64-linux-gnu-gcc`, or whichever C compiler you wish to use. After changing a CMake variable, press `c` to re-configure. You'll want to reconfigure after each change you make, because some changes will nullify others.

Next, change the `TARGET_ARCH` variable to `armv8`, or whichever architecture is appropriate. This affects what flags are passed to the HACL* library during compilation.

Next, you may need to change the `CAKE` and `CAKE_FLAGS` variables. If you are compiling to a 32-bit architecture, you will need to change `CAKE` such that it uses the version of the CakeML compiler which target 32-bit architectures. You may also need to explicitly declare the target architecture by adding `--target=<foo>` to `CAKE_FLAGS`, where `<foo>` is replaced by the target architecture, i.e. `arm8`. The possible values for the 64-bit-targeting compiler are `x64`, `arm8`, `mips` and `riscv`. For the 32-bit-targeting compiler, the options are `arm7` and `ag32`.

Finally, you will likely wish to enable `STATIC_LINKING`. Finish by pressing `g` to use this configuration.