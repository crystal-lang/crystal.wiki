This is a list of known required libraries needed to run Crystal's specs.

## Linux

You will need LLVM 3.5, 3.6, 3.8 or 3.9 (3.7 is not supported)

You will also need [BOEHM GC](http://www.hboehm.info/gc/) 7.6 or greater (because of [this commit](https://github.com/ivmai/bdwgc/commit/e2a14481796cd4b073298a9c895b03015c72e02c). You may install the latest master:

```
git clone git://github.com/ivmai/bdwgc.git
cd bdwgc
git clone git://github.com/ivmai/libatomic_ops.git
autoreconf -vif
automake --add-missing
./configure
make
make check
sudo make install
```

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
  libreadline-dev
```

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