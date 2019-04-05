### Libfabric
The communication among nodes depends on [Libfabric](https://ofiwg.github.io/libfabric/).
it can be either compiled from source 
```
# Get Libfabric 1.6.1
wget https://github.com/ofiwg/libfabric/releases/download/v1.6.1/libfabric-1.6.1.tar.gz
tar -xvf libfabric-1.6.1.tar.gz
mkdir /opt/libfabric
cd libfabric-1.6.1 && ./configure --prefix=/opt/libfabric && make -j4 && make install
rm -rf /libfabric-1.6.1 libfabric-1.6.1.tar.gz
```
or, on ubuntu (>= 17.10), it can be installed from apt.
### Deep learning framework
FAST currently supports only MxNet C++ training.
Please refer to [MxNet home page](https://mxnet.incubator.apache.org/versions/master/install/index.html?platform=Linux&language=Python&processor=CPU) for installation.

C++ header files for MxNet 1.4.0 are already shipped with FAST, hence it is not necessary to build the cpp-package. Any dynamic library, even installed from pip, is sufficient to run training with FAST.