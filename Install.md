# Introduction

The following is a sequence of `commands` and their explanations of how to install PAMHD. The commands should be copied and pasted into a terminal. It is assumed that each command succeeds, if not you should probably **not** continue with the rest of the commands and instead figure out why the command failed. If you don't want to wait for every command to finish to see whether it succeeded you can start a new shell with e.g. `bash -e`, which will exit at the first error, and copy & paste all commands into the shell. You can request help by creating a new issue at <https://github.com/iljah/pamhd/issues/new>.

These instruction require that [git](http://git-scm.com) is installed. A C++11 compiler is also required such as GCC-4.7 or later. Also make sure that `$HOME/bin` is in your `PATH` environment variable and `$HOME/lib` is in your `LD_LIBRARY_PATH` environment variable (for example in bash do a `echo "export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH" >> $HOME/.bashrc`, similarly for PATH and then log out and log back in).

# Installing prerequisites

As many of the prerequisites are not available in package repositories these instructions install them into your home directory. This also allows better control of the versions to download/install. If a package is available via the system's package manager you can edit paths to the install location of the package in the makefile (default is to use the paths in makefiles/homedir).

### muparserx
```bash
cd $HOME
git clone https://github.com/beltoforion/muparserx.git
cd muparserx
mkdir -p obj bin
cmake .
make
cp libmuparserx.a $HOME/lib/
cp parser/*.h $HOME/include/
make clean
cd ..
```

### Open MPI
Some versions of Open MPI are known not to work, check the README file in the root directory of PAMHD. If you don't have a supported version of MPI, install one into your home directory:

```bash
cd $HOME
wget http://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.2.tar.bz2
tar xf openmpi-1.8.2.tar.bz2
cd openmpi-1.8.2
./configure --prefix=$HOME --enable-mpi-fortran=no
make
make install
```

### Zoltan
```bash
cd $HOME
wget https://github.com/sandialabs/Zoltan/archive/refs/tags/v3.83.tar.gz -O zoltan_distrib_v3.83.tar.gz
tar xf zoltan_distrib_v3.83.tar.gz 2> /dev/null
mkdir zoltan-build
cd zoltan-build
../Zoltan-3.83/configure --prefix=$HOME --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong
make
make install
cd ..
rm -rf zoltan-build Zoltan-3.83
```

### Boost
```bash
cd $HOME
wget https://boostorg.jfrog.io/artifactory/main/release/1.65.1/source/boost_1_65_1.tar.bz2
tar xf boost_1_65_1.tar.bz2
cd boost_1_65_1
./bootstrap.sh
echo "using mpi ;" >> ./tools/build/src/user-config.jam
./b2
./b2 --prefix=$HOME install
cd ..
rm -rf boost_1_65_1
```

# Installing PAMHD

Download PAMHD and it's submodules:
```bash
cd $HOME
git clone --recursive https://github.com/iljah/pamhd.git
```

and compile it running (GNU) make from the PAMHD root directory:
```bash
cd pamhd
make
```

Optionally select another environment to compile for:
```bash
make ENVIRONMENT_MAKEFILE=makefiles/macosx_macports_llvm
```

The `makefiles` directory houses all environment dependent makefiles, if none correspond to your environment request a new one by creating an issue at <https://github.com/iljah/pamhd/issues/new>