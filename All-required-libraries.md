This is a list of known required libraries needed to run Crystal's specs.

## General

You will need LLVM 3.5, 3.6, 3.8 or 3.9 (3.7 is not supported)

You will also need [BOEHM GC](http://www.hboehm.info/gc/) 7.6 or greater (because of [this commit](https://github.com/ivmai/bdwgc/commit/e2a14481796cd4b073298a9c895b03015c72e02c). 
If your distro does not have a package, one way is to install the latest master (you may need autoreconf, automake, libtool, make, g++ and diff packages):

```
git clone https://github.com/ivmai/bdwgc.git
cd bdwgc
git clone https://github.com/ivmai/libatomic_ops.git
autoreconf -vif
automake --add-missing
./configure
make
make check
sudo make install
```

To build crystal, a requisite is to have a working version of crystal itself already installed, see one of the non "from sources" option or use [cross compilation](https://crystal-lang.org/docs/syntax_and_semantics/cross-compilation.html) to bootstrap a compiler for your current OS.

### Ubuntu

```
sudo apt-get install \
  libbsd-dev \
  libedit-dev \
  libevent-core-2.0-5 \
  libevent-dev \
  libevent-extra-2.0-5 \
  libevent-openssl-2.0-5 \
  libevent-pthreads-2.0-5 \
  libgmp-dev \
  libgmpxx4ldbl \
  libssl-dev \
  libxml2-dev \
  libyaml-dev \
  libreadline-dev \
  automake \
  libtool \
  git \
  llvm
```

You will likely have to install bdw gc from source, above.

### Fedora

```
sudo dnf -y install \
  gmp-devel \
  libbsd-devel \
  libedit-devel \
  libevent-devel \
  libxml2-devel \
  libyaml-devel \
  llvm-static \
  openssl-devel \
  readline-devel
```

Fedora 25 (current version as of writing) only packages Boehm GC 7.4. You can pull the 7.6 packages from Fedora Rawhide with:

```
sudo dnf install fedora-repos-rawhide
sudo dnf install gc gc-devel # get all dependencies from Fedora 25
sudo dnf install gc gc-devel --enablerepo=rawhide --best --allowerasing # upgrade only gc and gc-devel to the version in Rawhide
```

This will not upgrade any other part of your system to Fedora Rawhide.

## Mac OSX (with homebrew)

```
xcode-select --install
brew install \
  bdw-gc \
  gmp \
  libevent \
  libxml2 \
  libyaml \
  llvm
brew link llvm --force
```

### Cygwin

On cygwin, make sure to install and run pkg-config once before the bdw autoreconf to avoid "syntax error near unexpected token ATOMIC_OPS" failure.

Also, install libatomic_ops-dev package instead of git cloning and building it inline, as above, as there is some problem with its configure and line endings (?)

Also install other dependency libraries from setup.exe as needed.  Cygwin is a work in progress please update this space if you get it to work...