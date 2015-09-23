### Setting paths
```shell
export PYTHON27_ROOT=$HOME/miniconda
export PATH=$PYTHON27_ROOT/bin:$PATH

export CAFFE_DEPS_ROOT=$HOME/software/caffe_deps
export PATH=$CAFFE_DEPS_ROOT/bin:$PATH
export LD_LIBRARY_PATH=$CAFFE_DEPS_ROOT/lib:$LD_LIBRARY_PATH
```

### Install Miniconda Python (for Python bindings)
```shell
wget http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh -O miniconda.sh
chmod +x miniconda.sh
./miniconda.sh -b
export PATH=$HOME/miniconda/bin:$PATH
conda update --yes conda
conda install --yes numpy scipy matplotlib scikit-image pip
conda install protobuf --yes
```
### OpenBlas
```shell
git clone git@github.com:xianyi/OpenBLAS
cd OpenBLAS && make && make PREFIX=$BLAS_ROOT  install
```

### Snappy
```shell
wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz && tar xvf snappy-1.1.3.tar.gz
cd snappy-1.1.3
./configure --prefix=$CAFFE_DEPS_ROOT && make install
```

### OpenCV
```shell
wget https://github.com/Itseez/opencv/archive/2.4.11.zip && unzip 2.4.11.zip
cd opencv-2.4.11
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=$CAFFE_DEPS_ROOT -DPYTHON_INCLUDE_DIR=$PYTHON27_ROOT/include/python2.7 -DPYTHON_LIBRARY=$PYTHON27_ROOT/lib/libpython2.7.so -DCUDA_ARCH_BIN="3.0 3.5 5.0" -DBUILD_TIFF=ON ..
make install
cp lib/cv2.so $PYTHON27_ROOT/lib/python2.7/site-packages
````

### Install Boost
Since the NFS in ttic clusters don't allow copy with preserving permissions, which causes an error in bootstrap.sh, I work in /tmp for build
#### libbzip2
```shell
wget http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz
make PREFIX=$CAFFE_DEPS_ROOT install
make -f Makefile-libbz2_so PREFIX=$HOME/software/caffe_deps  # for shared lib
cp libbzip2.so.1.0.* $CAFFE_DEPS_ROOT/lib
(cd $CAFFE_DEPS_ROOT/lib && ln -s libbzip2.so.1.0.* libbzip2.so.1.0 && ln -s libbzip2.so.1.0 libbzip2.so)
```

#### boost-1.59
``` shell
wget http://downloads.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.bz2
tar xvf boost_1_59_0.tar.bz2
cd boost_1_59_0
./bootstrap --prefix=$CAFFE_DEPS_ROOT
./b2 -s BZIP2_INCLUDE=$CAFFE_DEPS_ROOT/include -s BZIP_LIBPATH=$CAFFE_DEPS_ROOT/lib install  # options are b2 to find a path to bzlib and libbz2.so
```

### Google Protobuf 2.6.1
```shell
wget https://github.com/google/protobuf/releases/download/v2.6.1/protobuf-2.6.1.tar.gz
tar xvf protobuf-2.6.1.tar.gz
cd protobuf-2.6.1
./configure --prefix=$CAFFE_DEPS_ROOT && make install
```

## Extras for my branch
### Python dependencies
```shell
pip install h5py
pip install pycuda
pip install scikit-cuda
conda install theano
```
