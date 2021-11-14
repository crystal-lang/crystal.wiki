This is a list of known required libraries needed to build Crystal from source, and run Crystal's specs.

## General

- You will need a [supported](https://github.com/crystal-lang/crystal/blob/master/src/llvm/ext/llvm-versions.txt) LLVM version.

- You will also need [Boehm GC](http://www.hboehm.info/gc/) 7.6 or greater (because of [this commit](https://github.com/ivmai/bdwgc/commit/e2a14481796cd4b073298a9c895b03015c72e02c)).  

  If your distro does not have a new enough package, one way is to install the latest bdw from git `master`.  
  You may need `autoreconf`, `automake`, `libtool`, `make`, `g++`, `pkg-config` and `diff` packages for that.

  ```shell
  git clone https://github.com/ivmai/bdwgc.git
  cd bdwgc
  git clone https://github.com/ivmai/libatomic_ops.git
  autoreconf -vif
  ./configure --enable-static --disable-shared
  make -j
  make check
  sudo make install
  ```

  Note: For experimental multi-thread, an [upstream patch](https://github.com/ivmai/bdwgc/commit/5668de71107022a316ee967162bc16c10754b9ce) from bdw git `master` is needed unless you're using version 8.2.0+. The compiler ships with an embedded GC with this patch already.

To build Crystal, a requirement is to have a working version of Crystal itself already installed, see one of the non "from sources" options, or use [cross compilation](https://crystal-lang.org/docs/syntax_and_semantics/cross-compilation.html) to bootstrap a compiler for your current OS.

### Ubuntu

Here's an example using `llvm-8`:

```shell
sudo apt-get install -y \
  automake \
  build-essential \
  git \
  libbsd-dev \
  libedit-dev \
  libevent-dev \
  libgmp-dev \
  libgmpxx4ldbl \
  libpcre3-dev \
  libssl-dev \
  libtool \
  libxml2-dev \
  libyaml-dev \
  lld-8 \
  llvm-8 \
  llvm-8-dev

ln -sf /usr/bin/ld.lld-8 /usr/bin/ld.lld
```

You will likely have to install bdw GC from the source (see above), as most distro's don't have a new enough package of it.  
However, some distros might test it via `apt install libgc-dev` and if Crystal's `make` works OK, it's new enough, regardless of the release number.

For compiling Crystal `make std_spec` it is required to have `lld` symlinked as `/usr/bin/ld.lld` so `cc -fuse-ld=lld` works.

### Fedora

```shell
sudo dnf -y install \
  gcc \
  gcc-c++ \
  gmp-devel \
  libbsd-devel \
  libedit-devel \
  libevent-devel \
  libxml2-devel \
  libyaml-devel \
  llvm-devel \
  llvm-static \
  libstdc++-static \
  make \
  openssl-devel \
  pcre-devel \
  redhat-rpm-config
```

## macOS (with homebrew)

> You may find some more up-to-date packages in [./bin/ci](https://github.com/crystal-lang/crystal/blob/master/bin/ci#L108) (see the `brew install` commands in the `prepare_build` function.)

```shell
xcode-select --install # shouldn't be needed, homebrew installs it for you
brew install \
  bdw-gc \
  gmp \
  libevent \
  libxml2 \
  libyaml \
  llvm@11 \
  openssl \
  pcre \
  pkg-config
brew link --force llvm@11 # it'll fail and give you instructions for adding llvm your PATH, do it and restart the terminal
```

No Boehm GC from source installation is needed, as the `bdw-gc` brew package works well.

## Done!

You are now ready to build crystal, you can run `make help` from the crystal source dir to see options available.