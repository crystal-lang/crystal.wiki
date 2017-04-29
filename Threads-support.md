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

## Concurrency related build options

### Thread count

You can configure the number of system threads used by the scheduler to schedule Fibers using the `--threads N` option when running or building your program.

### Enabling concurrency debug

You can enable verbose debug output from the fiber scheduler by enabling the `concurrency_debug` flag. To do so, build or run your code with the `-Dconcurrency_debug` option.

## Random notes

### Some notes from @mverzilli on gitter:

> Most of the work is on the branch “thread-support”. There are (almost) all the necessary fixes to support multiple threads in the stdlib. It’s almost usable, but the scheduler isn’t reentrant-safe. The scheduler makes some memory allocations that may trigger GC collection. If the GC collects FileDescriptors, it ends up calling finalize on them, which reschedules their pending readers and writers (if any). That’s where the scheduler reentry happens, which derives in memory allocations, which causes a deadlock in the GC mutex.
> For that reason, and in attempt to take step back, work with simpler concepts and reduce complexity, we spend the ‘single-msqueue’ branch. That’s basically a rework of the scheduler. Fundamentally, it implements a single queue of runnable from where all threads consume. The event loop runs on its own thread just like in the thread-support branch. It’s all very early stages. We still haven’t correctly implemented wait for the worker threads (there are a couple of usleep() here and there).