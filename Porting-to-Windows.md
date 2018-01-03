This page will give some help and rules for working on porting Crystal to windows. Ongoing efforts will be tracked and coordinated in [#5430](https://github.com/crystal-lang/crystal/issues/5430)

To compile Crystal for windows, you need to cross-compile from a supported platform (Ubuntu on Windows Subsystem for Linux or native/virtual machine running Linux or Mac OSX).

# Preparations

* Install [Visual Studio Build Tools 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48159) on Windows
* Install windows libs in project folder (at least `gc.lib` and `pcre.lib`)
  * [How to Build Libs](#how-to-build-libs)
  * Binaries build by @bcardiff
    * https://crystal-lang.s3.amazonaws.com/windows/gc/gc-7.6.0.zip \
      md5 562f6794d6afed692cbee7ba0250684b
    * https://crystal-lang.s3.amazonaws.com/windows/libevent/libevent-2.1.8.zip \
      md5 f2e8f531785095f2db64abf6d79cc4df
    * https://crystal-lang.s3.amazonaws.com/windows/libiconv/libiconv-1.15.zip \
      md5 b1dc71cd4577450489c014abc4bd896d
    * https://crystal-lang.s3.amazonaws.com/windows/pcre/pcre-8.40.zip \
      md5 a0107df3594c5f5910c558cf3515c493


# Hello World

To see if it works run the following on Linux/Mac:

```bash
$ echo 'puts "Hello world!"' > hello_world.cr
$ bin/crystal build --cross-compile --target x86_64-pc-windows-msvc hello_world.cr
```

The compiler should print a linker command and emit an object file (here called `hello_world.o`). The object file needs to be copied onto a windows machine, then the linker command needs to be run in the same directory as the object file on Windows in the *Visual C++ 2015 x64 Native Build Tools Command Prompt* (should be in the start menu if you have installed VS Build Tools).

```bash
WIN$ cl "hello_world.o" "/Fehello_world"  pcre.lib gc.lib libcmt.lib
WIN$ hello_world.exe
Hello world!
```

# Bindings

Just match namings 1:1 for types, functions and struct fields as much as possible. If Windows uses UPPERCASE, then use UPPERCASE, if it uses CamelCase then use CamelCase, and so on. The only exception is lowercased type names, which must be transformed. Habit in bindings is to CamelCase them (e.g. `size_t` -> `SizeT`).

Binding functions can start with an uppercase letter since some versions back, so `LibC.GetTimeZoneInformation` or `LibC.LLVMDisposeModule` work nicely.

# How to Build Libs

These are instructions on how to manually build the libraries on Windows ([original instructions](https://github.com/crystal-lang/crystal/pull/3582#issuecomment-303991016) by @txe). Currently, only `pcre.lib` and `gc.lib` are required.

Each lib should be build in a custom build folder (called `build_path`) and the built lib files need to be in `PATH` for running the linker on Windows.

## LibPCRE

* Install [`cmake`](https://cmake.org/download/)
* Download and unpack [libpcre 8.41](https://ftp.pcre.org/pub/pcre/pcre-8.41.tar.gz)
* Run `mkdir build && cd build`
* Run `cmake -G "Visual Studio 14 2015 Win64" -DBUILD_SHARED_LIBS=OFF -DPCRE_STATIC_RUNTIME=ON -DPCRE_SUPPORT_UTF=ON ..`
* Run `msbuild all_build.vcxproj /p:Configuration=Release /p:Platform=x64`
* The lib file is in `build_path\build\Release\pcre.lib`

## LibGC

* Download and unpack [bdwgc version 7.6.0](http://www.hboehm.info/gc/gc_source/gc-7.6.0.tar.gz) into `build_path`.
* Donload and unpack [libatomic_ops 7.4.6](https://github.com/ivmai/libatomic_ops/releases/download/v7.4.6/libatomic_ops-7.4.6.tar.gz) into `build_path\libatomic_ops`.
* Download [win32.mak](https://gist.github.com/ynkdir/688e62f419e5374347bf/raw/d250598ddf5129addd212b8390279a01bca12706/win32.mak) ([Gist win32.mak](https://gist.github.com/ynkdir/688e62f419e5374347bf)) and save it as `build_path\win32.mak`.
* Create file `build_path\ntwin32.mak` in `build_path\ntwin32.mak` with content: `!include <Win32.Mak>`
* Run `nmake /F NT_X64_STATIC_THREADS_MAKEFILE nodebug=1 all` (at least this command needs to be run in *Visual C++ 2015 x64 Native Build Tools Command Prompt* inside `build_path`)

<!--
## LibEvent

* Download and unpack [libevent 2.1.8](https://github.com/libevent/libevent/releases/download/release-2.1.8-stable/libevent-2.1.8-stable.tar.gz) into `build_path`
* Run `nmake -f Makefile.nmake static_libs` (at least this command needs to be run in *Visual C++ 2015 x64 Native Build Tools Command Prompt* inside `build_path`)

## LibIconv

* Download and unpack [lbiconv 1.15](https://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.15.tar.gz)
* Follow instructions in `README.windows` (this requires cygwin). 

Alternatively, you can use [winlibs/libiconv](https://github.com/winlibs/libiconv):
* Download and unpack `master` branch
* `cd build_path\MSVC14/libiconv_static`
* Run `msbuild /p:Configuration=Release /p:Platform=x64` (at least this command needs to be run in *Visual C++ 2015 x64 Native Build Tools Command Prompt* inside `build_path`)
-->

# Known issues

* The linker might fail with this error message:
  ```
  gc.lib(misc.obj) : error LNK2019: unresolved external symbol __imp_MessageBoxA referenced
  in function GC_win32_MessageBoxA spec_test.exe : fatal error LNK1120: 1 unresolved externals
   ```
  Ths is because `gc.lib` depends on `user32.lib` which needs to be added to the linker command.