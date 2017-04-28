This page explains how to build Crystal with multithread-enabled Fibers. This is considered as **highly experimental** work and should not be used for anything more than hacking :)

## Dependencies

In addition to Crystal standard dependencies, you need to build a fork of libgc (bdwgc). The repo is https://github.com/crystal-lang/bdwgc and the branch you need to build is `release-7_4-crystal`.

```
  git clone https://github.com/crystal-lang/bdwgc.git
  git checkout release-7_4-crystal
  git clone git://github.com/ivmai/libatomic_ops.git
  autoreconf -vif
  automake --add-missing
  ./configure --prefix=/usr/local/libgc-crystal
  make
  make check
  make install 
```

You then need to symlink the produced `libgc.a` in `crystal/src/gc/libgc.a` :

```
ln -sf /usr/local/libgc-crystal/lib/libgc.a /PATH_TO_CRYSTAL_SOURCES/src/gc/libgc.a
```

## Building

You can now build crystal as usual. On my system, that'd give:

```
LLVM_CONFIG=/usr/local/Cellar/llvm/4.0.0_1/bin/llvm-config make debug=1
```