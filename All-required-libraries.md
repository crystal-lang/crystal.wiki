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
sudo dnf -y install libxml2-devel gmp-devel libevent-devel pcl-devel pcllib-devel gc-devel libunwind-devel libbsd-devel libyaml-devel readline-devel libedit-devel llvm-static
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