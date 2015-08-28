This is a list of known required libraries needed to run Crystal's specs.

## Ubuntu

You will need **LLVM >= 3.5** and also:

```
sudo apt-get install libbsd-dev
sudo apt-get install libedit-dev
sudo apt-get install libevent-core-2.0-5
sudo apt-get install libevent-extra-2.0-5
sudo apt-get install libevent-openssl-2.0-5
sudo apt-get install libevent-pthreads-2.0-5
sudo apt-get install libevent-dev
sudo apt-get install libgc-dev
sudo apt-get install libpcl1
sudo apt-get install libpcl1-dev
sudo apt-get install libunwind8
sudo apt-get install libunwind8-dev
sudo apt-get install libgmpxx4ldbl
sudo apt-get install libgmp-dev
sudo apt-get install libxml2-dev
sudo apt-get install libyaml-dev
sudo apt-get install readline-dev
```

## Fedora

```
sudo dnf install -y libxml2-devel
sudo dnf install -y gmp-devel
sudo dnf install -y libevent-devel
sudo dnf install -y pcl-devel
sudo dnf install -y pcllib-devel
sudo dnf install -y gc-devel
sudo dnf install -y libunwind-devel
sudo dnf install -y libbsd-devel
sudo dnf install -y libyaml-devel
sudo dnf install -y readline-devel
sudo dnf install -y libedit-devel
sudo dnf install -y llvm-static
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
brew install libevent
brew install libyaml
brew install bdw-gc
brew install libpcl 
brew install gmp
brew install libxml2
brew install llvm
brew link llvm --force
```