This is a list of known required libraries needed to build Crystal from source, and run Crystal's specs.

## General

You will need a [supported](https://github.com/crystal-lang/crystal/blob/master/src/llvm/ext/llvm-versions.txt) LLVM version.

You will also need [BOEHM GC](http://www.hboehm.info/gc/) 7.6 or greater (because of [this commit](https://github.com/ivmai/bdwgc/commit/e2a14481796cd4b073298a9c895b03015c72e02c)). 
If your distro does not have a new enough package, one way is to install the latest bdw git master:

You may need `autoreconf`, `automake`, `libtool`, `make`, `g++`, `pkg-config` and `diff` packages prerequisites, then install from source:

```
git clone https://github.com/ivmai/bdwgc.git
cd bdwgc
git clone https://github.com/ivmai/libatomic_ops.git
autoreconf -vif
./configure --enable-static --disable-shared
make -j
make check
sudo make install
```

Note: For experimental multi-thread, an [upstream patch](https://github.com/ivmai/bdwgc/commit/5668de71107022a316ee967162bc16c10754b9ce) from bdw git master is needed until the next bdw-gc official release. The compiler ships with an embedded GC with this patch already.

To build crystal, a requisite is to have a working version of crystal itself already installed, see one of the non "from sources" option or use [cross compilation](https://crystal-lang.org/docs/syntax_and_semantics/cross-compilation.html) to bootstrap a compiler for your current OS.

### Ubuntu

Here's an example using llvm-8:

```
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

You will likely have to install bdw gc from source, above, most distro's don't have a new enough package of it.  However, some distros might, test it via `apt install libgc-dev` and if crystal `make` works OK, it's new enough, regardless of release number.

For compiling crystal make `std_spec` it is required to have `lld` symlinked as `/usr/bin/ld.lld` so `cc -fuse-ld=lld` works.

### Fedora

```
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

## Mac OSX (with homebrew)

> You may find some more up-to-date packages in [./bin/ci](https://github.com/crystal-lang/crystal/blob/master/bin/ci#L108) (see the `brew install` commands in the `prepare_build` function.)

```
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
brew link --force llvm@11 # it'll fail and give you instructions for adding llvm your PATH, do it, restart terminal.
```

No boehm gc from source needed OS X, the bdw-gc brew package works well.

## Done!

You are now ready to build crystal, you can run `make help` from the crystal source dir to see options available.