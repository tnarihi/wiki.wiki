I recommend you do all installation procedures on a computation node that has CUDA capable GPUs.

## Environment Variables
You may create a source script that contains the following two environment variable settings, e.g. `$HOME/env/activate_caffe_deps`. Every time you run caffe, you will call:
```shell
source ~/env/activate_caffe_deps
```

### For System-wide Libraries or Vision Group Libraries
Some required libraries are already installed in ICSI machines.
```shell
# CUDA related                                                                                                                         
CUDA_ROOT=/usr/local64/lang/cuda-6.5
if [ -e $CUDA_ROOT ] ; then
    export CUDA_ROOT
    export PATH=$CUDA_ROOT/bin:$PATH
    export LD_LIBRARY_PATH=$CUDA_ROOT/lib64:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=$HOME/software/cudnnv2:$LD_LIBRARY_PATH
fi
CUDA_DRIVER_PATH=/usr/lib64/libcuda.so
if [ -e $CUDA_DRIVER_PATH ]; then
    export CUDA_DRIVER_PATH
fi

# boost                                                                                                                                
BOOST_ROOT=/u/vis/software/boost_1_55_0
if [ -e $BOOST_ROOT ] ; then
    export BOOST_ROOT
    export PATH=$BOOST_ROOT/bin:$PATH
    export LD_LIBRARY_PATH=$BOOST_ROOT/lib:$LD_LIBRARY_PATH
fi
```

### For Your Local Libraries
I am going to install dependencies to `$HOME/software/{opencv23,caffe-deps,openblas}`. 
```shell
# MINICONDA LIB (for PythonLayer if you have miniconda in your home folder.) 
# export LD_LIBRARY_PATH=$HOME/miniconda/lib:$LD_LIBRARY_PATH

# OpenCV2.3
export OPENCV23_ROOT=$HOME/software/opencv23
export PATH=$OPENCV23_ROOT/bin:$PATH
export LD_LIBRARY_PATH=$OPENCV23_ROOT/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=$OPENCV23_ROOT/lib/pkgconfig:$PKG_CONFIG_PATH

# HDF5, GLOG, PROTOBUF, LMDB, GFLAGS
export CAFFE_DEPS_ROOT=$HOME/software/caffe-deps
export LD_LIBRARY_PATH=$CAFFE_DEPS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$CAFFE_DEPS_ROOT/bin:$PATH
export PKG_CONFIG_PATH=$CAFFE_DEPS_ROOT/lib/pkgconfig:$PKG_CONFIG_PATH

# BLAS
export BLAS_ROOT=$HOME/software/openblas
export LD_LIBRARY_PATH=$BLAS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$BLAS_ROOT/bin:$PATH
export PKG_CONFIG_PATH=$BLAS_ROOT/lib/pkgconfig:$PKG_CONFIG_PATH
```
# Local Installation
## OpenCV 2.3 (I couldn’t install OpenCV2.4)
### Install ffmpeg
OpenCV2.3 requires ffmpeg <= 0.8.xx. Download tar.bz2 from a homepage and extract it, then go to that folder.
```shell
./configure --prefix=$OPENCV23_ROOT --enable-shared && make all && make install
```
### install libpng 1.6.x
```shell
./configure --prefix=$OPENCV23_ROOT && make all && make install
```

### install opencv 2.3.1
Download the package and extract it, and then go into that folder.
```shell
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=$OPENCV23_ROOT -DWITH_PNG=OFF -DWITH_CUDA=OFF .. && make all && make install
```
If you needs Python extensions, you may needs more setting here. Compiling with libpng and CUDA didn’t work.

## gflags 2.1.2
```shell
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=$CAFFE_DEPS_ROOT -DBUILD_SHARED_LIBS=ON ..
make all && make install
```
## gtest
Do NOT install gtest. It is shipped with Caffe.

### glog 0.3.3
```shell
./configure --prefix=$CAFFE_DEPS_ROOT&& make all && make install
```

## lmdb
```shell
git clone https://github.com/LMDB/lmdb
cd lmdb/libraries/liblmdb
make && make prefix=$CAFFE_DEPS_ROOT install
```
You will see man error at the end of installation. I think it’s not a issue for our usage.

## hdf5 1.8.15 patch1
```shell
./configure --prefix=$CAFFE_DEPS_ROOT&& make all && make install
```

## openblas (I use OpenBLAS here rather than ATLAS)
```shell
git clone git@github.com:xianyi/OpenBLAS
make && make PREFIX=$BLAS_ROOT  install
```

## protobuf 2.6
```shell
./configure --prefix=$CAFFE_DEPS_ROOT && make all && make install
```

# Bulding Caffe
## An Example of Makefile.config
```shell
## Refer to http://caffe.berkeleyvision.org/installation.html
# Contributions simplifying and improving our build system are welcome!

# cuDNN acceleration switch (uncomment to build with cuDNN).
# USE_CUDNN := 1

# CPU-only switch (uncomment to build without GPU support).
# CPU_ONLY := 1

# To customize your choice of compiler, uncomment and set the following.
# N.B. the default for Linux is g++ and the default for OSX is clang++
# CUSTOM_CXX := g++

# CUDA directory contains bin/ and lib/ directories that we need.
CUDA_DIR := $(CUDA_ROOT)
# On Ubuntu 14.04, if cuda tools are installed via
# "sudo apt-get install nvidia-cuda-toolkit" then use this instead:
# CUDA_DIR := /usr

# CUDA architecture setting: going with all of them.
# For CUDA < 6.0, comment the *_50 lines for compatibility.
CUDA_ARCH := -gencode arch=compute_20,code=sm_20 \
		-gencode arch=compute_20,code=sm_21 \
		-gencode arch=compute_30,code=sm_30 \
		-gencode arch=compute_35,code=sm_35 \
		-gencode arch=compute_50,code=sm_50 \
		-gencode arch=compute_50,code=compute_50

# BLAS choice:
# atlas for ATLAS (default)
# mkl for MKL
# open for OpenBlas
BLAS := open
# Custom (MKL/ATLAS/OpenBLAS) include and lib directories.
# Leave commented to accept the defaults for your choice of BLAS
# (which should work)!
BLAS_INCLUDE := $(BLAS_ROOT)/include
BLAS_LIB := $(BLAS_ROOT)/lib

# This is required only if you will compile the matlab interface.
# MATLAB directory should contain the mex binary in /bin.
# MATLAB_DIR := /usr/local
# MATLAB_DIR := /Applications/MATLAB_R2012b.app

# NOTE: this is required only if you will compile the python interface.
# We need to be able to find Python.h and numpy/arrayobject.h.
# PYTHON_INCLUDE := /usr/include/python2.7 \
# 		/usr/lib/python2.7/dist-packages/numpy/core/include
# Anaconda Python distribution is quite popular. Include path:
# Verify anaconda location, sometimes it's in root.
ANACONDA_HOME := $(HOME)/miniconda
PYTHON_INCLUDE := $(ANACONDA_HOME)/include \
		$(ANACONDA_HOME)/include/python2.7 \
		$(ANACONDA_HOME)/lib/python2.7/site-packages/numpy/core/include \

# We need to be able to find libpythonX.X.so or .dylib.
PYTHON_LIB := $(ANACONDA_HOME)/lib

# Homebrew installs numpy in a non standard path (keg only)
# PYTHON_INCLUDE += $(dir $(shell python -c 'import numpy.core; print(numpy.core.__file__)'))/include
# PYTHON_LIB += $(shell brew --prefix numpy)/lib

# Uncomment to support layers written in Python (will link against Python libs)
# WITH_PYTHON_LAYER := 1

# Whatever else you find you need goes here.
INCLUDE_DIRS := $(BOOST_ROOT)/include $(OPENCV23_ROOT)/include $(CAFFE_DEPS_ROOT)/include $(PYTHON_INCLUDE) /usr/local/include
LIBRARY_DIRS := $(BOOST_ROOT)/lib $(OPENCV23_ROOT)/lib $(CAFFE_DEPS_ROOT)/lib $(PYTHON_LIB) /usr/local/lib /usr/lib

# If Homebrew is installed at a non standard location (for example your home directory) and you use it for general dependencies
# INCLUDE_DIRS += $(shell brew --prefix)/include
# LIBRARY_DIRS += $(shell brew --prefix)/lib

# Uncomment to use `pkg-config` to specify OpenCV library paths.
# (Usually not necessary -- OpenCV libraries are normally installed in one of the above $LIBRARY_DIRS.)
# USE_PKG_CONFIG := 1

BUILD_DIR := build
DISTRIBUTE_DIR := distribute

# Uncomment for debugging. Does not work on OSX due to https://github.com/BVLC/caffe/issues/171
# DEBUG := 1

# The ID of the GPU that 'make runtest' will use to run unit tests.
TEST_GPUID := 0

# enable pretty build (comment to see full commands)
# Q ?= @
```
