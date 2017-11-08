## Install

```console
wget https://github.com/opencv/opencv/archive/3.3.1.zip
unzip 3.3.1.zip
cd opencv-3.3.1/
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DPYTHON3_EXECUTABLE=/usr/bin/python3 \
  -DPYTHON_INCLUDE_DIR=/usr/include/python3.6m \
  -DPYTHON3__NUMPY_INCLUDE_DIRS=~/.tensorflow/lib/python3.6/site-packages/numpy/core/include/ \
  ..
make -j $(((nproc)+1))
sudo make install
```

