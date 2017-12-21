This page will give some help and rules for working on porting Crystal to windows. Ongoing efforts will be tracked and coordinated in #

To compile Crystal for windows, you need to cross-compile from a supported platform (Ubuntu on Windows Subsystem for Linux or native/virtual machine running Linux or Mac OSX).

# Preparations

* Install [Visual Studio Build Tools 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48159) on Windows
* Install windows libs in project folder (at least `gc.lib` and `pcre.lib`)
  * [How to build libs](https://github.com/crystal-lang/crystal/pull/3582#issuecomment-303991016)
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
