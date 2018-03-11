This page will give some help and rules for working on porting Crystal to windows. Ongoing efforts will be tracked and coordinated in [#5430](https://github.com/crystal-lang/crystal/issues/5430)

To compile Crystal for windows, you need to cross-compile from a supported platform (Ubuntu on Windows Subsystem for Linux or native/virtual machine running Linux or Mac OSX).

# Preparations

* Install [Visual C++ Build Tools 2015](http://landinghub.visualstudio.com/visual-cpp-build-tools) on Windows
* Install windows libs in project folder (at least `gc.lib` and `pcre.lib`)

You can either build the libs yourself (see section [How to Build Libs](#how-to-build-libs)) or use these binaries
built by @bcardiff (please note that these builds are somewhat dated):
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

# crystal-windows Script

`crystal-windows` script for use with a windows-native ssh server:

```bash
#!/bin/sh
set -euo pipefail

windows=192.168.122.76

bin/crystal build --progress --cross-compile --target x86_64-unknown-windows-msvc -o .build/cross "${@}"
scp .build/cross.o $windows:'C:\Crystal\cross.obj'

cat <<'EOF' | ssh $windows cmd /S /C "C:\Program^ Files^ ^(x86^)\Microsoft^ Visual^ Studio\2017\BuildTools\VC\Auxiliary\Build\vcvarsall.bat x64 && powershell -Command -"
cd C:\Crystal
del cross.exe

cl cross.obj /Fecross pcre.lib gc.lib advapi32.lib libcmt.lib # C:\data\programming\crystal-lang\crystal\windows\src\llvm\ext\llvm_ext.obj "$(llvm-config --libs --system-libs --ldflags --link-static)"

echo ""
./cross.exe --verbose
EOF
```

# Bindings

Just match namings 1:1 for types, functions and struct fields as much as possible. If Windows uses UPPERCASE, then use UPPERCASE, if it uses CamelCase then use CamelCase, and so on. The only exception is lowercased type names, which must be transformed. Habit in bindings is to CamelCase them (e.g. `size_t` -> `SizeT`).

Binding functions can start with an uppercase letter since some versions back, so `LibC.GetTimeZoneInformation` or `LibC.LLVMDisposeModule` work nicely.

# How to Build Libs

These are instructions on how to manually build the libraries on Windows ([original instructions](https://github.com/crystal-lang/crystal/pull/3582#issuecomment-303991016) by @txe). Currently, only `pcre.lib` and `gc.lib` are required.

Each lib should be build in a custom build folder (called `build_path`) and the built lib files need to be in `PATH` for running the linker on Windows.

## LibPCRE

Install [`cmake`](https://cmake.org/download/)
Download and unpack [libpcre 8.41](https://ftp.pcre.org/pub/pcre/pcre-8.41.tar.gz)

```bash
mkdir build && cd build`
cmake .. -G "Visual Studio 15 2017 Win64" -DBUILD_SHARED_LIBS=OFF -DPCRE_SUPPORT_UTF=ON -DPCRE_SUPPORT_JIT=ON -DPCRE_STATIC_RUNTIME=ON
cmake --build . --config release
```

The lib file is in `release/pcre.lib`

## LibGC

```bash
git clone -b v7.6.4 https://github.com/ivmai/bdwgc/
cd bdwgc
git clone -b v7.6.2 https://github.com/ivmai/libatomic_opts
```

Download [win32.mak](https://gist.github.com/ynkdir/688e62f419e5374347bf/raw/d250598ddf5129addd212b8390279a01bca12706/win32.mak) ([Gist win32.mak](https://gist.github.com/ynkdir/688e62f419e5374347bf)) and save it as `ntwin32.mak` in current folder (`bwdgc`)

Run `nmake -f NT_X64_STATIC_THREADS_MAKEFILE nodebug=1 _CL_=-DDONT_USE_USER32_DLL` (at least this command needs to be run in *Visual C++ 2015 x64 Native Build Tools Command Prompt* inside `bwdgc`)

## LLVM
```bash
cmake .. -G "Visual Studio 15 2017 Win64" -Thost=x64 -DCMAKE_INSTALL_PREFIX="C:\Program Files\llvm" -DLLVM_TARGETS_TO_BUILD="X86" -DLLVM_PARALLEL_LINK_JOBS=1 -DLLVM_BUILD_LLVM_DYLIB=ON -DLLVM_USE_CRT_RELEASE=MT
cmake --build . --config release
cmake --build . --config release --target install
```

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