## Environment Variables

### For System-wide Libraries or Vision Group Libraries
Some required libraries are already installed in ICSI machines.
```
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
```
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

## OpenCV 2.3 (I couldn’t install OpenCV2.4)
### Install ffmpeg
OpenCV2.3 requires ffmpeg <= 0.8.xx. Download tar.bz2 from a homepage and extract it, then go to that folder.
```
./configure —prefix=$OPENCV23_ROOT —enable-shared && make all && make install
```
### install opencv 2.3.1
Download the package and extract it, and then go into that folder.
```
cmake -DCMAKE_INSTALL_PREFIX=$OPENCV23_ROOT -DWITH_PNG=OFF -DWITH_CUDA=OFF .. && make all && make install
```
If you needs Python extensions, you may needs more setting here. Compiling with libpng and CUDA didn’t work.

## gflags 2.1.2
```
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=$CAFFE_DEPS_ROOT -DBUILD_SHARED_LIBS=ON ..
make all && make install
```
## gtest
Do NOT install gtest. It is shipped with Caffe.

### glog 0.3.3
```
./configure --prefix=$CAFFE_DEPS_ROOT&& make all && make install
```

## lmdb
```
git clone https://github.com/LMDB/lmdb
cd lmdb/libraries/liblmdb
make && make prefix=$CAFFE_DEPS_ROOT install
```
You will see man error at the end of installation. I think it’s not a issue for our usage.

## hdf5 1.8.15 patch1
```
./configure --prefix=$CAFFE_DEPS_ROOT&& make all && make install
```

## openblas (I use OpenBLAS here rather than ATLAS)
```
git clone git@github.com:xianyi/OpenBLAS
make && make PREFIX=$BLAS_ROOT  install
```

## protobuf 2.6
```
./configure --prefix=$CAFFE_DEPS_ROOT && make all && make install
```
