This is a list of known required libraries needed to run Crystal's specs.

## Ubuntu

You will need **LLVM >= 3.5** and also:

```
sudo apt-get install \
  libbsd-dev \
  libedit-dev \
  libevent-core-2.0-5 \
  libevent-dev \
  libevent-extra-2.0-5 \
  libevent-openssl-2.0-5 \
  libevent-pthreads-2.0-5 \
  libgc-dev \
  libgmp-dev \
  libgmpxx4ldbl \
  libpcl1 \
  libpcl1-dev \
  libunwind8 \
  libunwind8-dev \
  libxml2-dev \
  libyaml-dev \
  readline-dev
```

## Fedora

```
sudo dnf -y install \
  gc-devel \
  gmp-devel \
  libbsd-devel \
  libedit-devel \
  libevent-devel \
  libunwind-devel \
  libxml2-devel \
  libyaml-devel \
  llvm-static \
  pcl-devel \
  pcllib-devel \
  readline-devel
```

You will also need a version of the library GC compiled from source because of [this](https://github.com/ivmai/bdwgc/commit/e2a14481796cd4b073298a9c895b03015c72e02c) commit:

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

## Mac OSX (with homebrew)

```
brew install \
  bdw-gc \
  gmp \
  libevent \
  libpcl \
  libxml2 \
  libyaml \
  llvm
brew link llvm --force
```