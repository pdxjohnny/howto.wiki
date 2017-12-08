## Dependencies

### Ubuntu

```console
sudo apt-get install -y build-essential cmake git libgtk2.0-dev pkg-config \
    libavcodec-dev libavformat-dev libswscale-dev
# Optional
sudo apt-get install -y python-dev python-numpy libtbb2 libtbb-dev \
    libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

### Arch Linux

```console
sudo pacman -Syu
# Optional
sudo pacman -Sy libraw1394 cuda vtk
```

### Solus

```console
sudo eopkg install -y -c system.devel
sudo eopkg install -y intel-tbb intel-tbb-devel libjpeg-turbo-devel libjpeg-turbo \
  jasper jasper-devel libpng libpng-devel python3-devel ffmpeg-devel pkg-config
sudo eopkg install -y \
  https://archive.solus-project.com/unstable/libd/libdc1394/libdc1394-devel-2.2.3-1-1-x86_64.eopkg \
  https://archive.solus-project.com/unstable/libd/libdc1394/libdc1394-2.2.3-1-1-x86_64.eopkg
```

## Install

```console
curl -L https://github.com/opencv/opencv/archive/3.3.1.tar.gz | tar xvz
curl -L https://github.com/opencv/opencv_contrib/archive/3.3.1.tar.gz | tar xvz
cd opencv-3.3.1/
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release \
  -DWITH_CUDA=ON \
  -DWITH_CUBLAS=ON \
  -DWITH_TBB=ON \
  -DWITH_V4L=ON \
  -DWITH_QT=OFF \
  -DWITH_OPENGL=ON \
  -DBUILD_PERF_TESTS=OFF \
  -DBUILD_TESTS=OFF \
  -DCUDA_NVCC_FLAGS="-D_FORCE_INLINES" \
  -DCMAKE_INSTALL_PREFIX=$(python3 -c "import sys; print(sys.prefix)") \
  -DPYTHON3_EXECUTABLE=/usr/bin/python3 \
  -DPYTHON_INCLUDE_DIR=/usr/include/python3.6m \
  -DPYTHON3__NUMPY_INCLUDE_DIRS=~/.tensorflow/lib/python3.6/site-packages/numpy/core/include/ \
  -DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.3.1/modules -DBUILD_opencv_legacy=OFF \
  ..
make -j $(((nproc)+1))
sudo make install
```

```
-- General configuration for OpenCV 3.3.1 =====================================
--   Version control:               unknown
--
--   Extra modules:
--     Location (extra):            /home/pdxjohnny/Documents/cpp/opencv/opencv_contrib-3.3.1/modules
--     Version control (extra):     unknown
--
--   Platform:
--     Timestamp:                   2017-11-08T23:17:53Z
--     Host:                        Linux 4.13.11-1-ARCH x86_64
--     CMake:                       3.9.4
--     CMake generator:             Unix Makefiles
--     CMake build tool:            /bin/make
--     Configuration:               Release
--
--   CPU/HW features:
--     Baseline:                    SSE SSE2 SSE3
--       requested:                 SSE3
--     Dispatched code generation:  SSE4_1 SSE4_2 FP16 AVX AVX2
--       requested:                 SSE4_1 SSE4_2 AVX FP16 AVX2
--       SSE4_1 (3 files):          + SSSE3 SSE4_1
--       SSE4_2 (1 files):          + SSSE3 SSE4_1 POPCNT SSE4_2
--       FP16 (1 files):            + SSSE3 SSE4_1 POPCNT SSE4_2 FP16 AVX
--       AVX (5 files):             + SSSE3 SSE4_1 POPCNT SSE4_2 AVX
--       AVX2 (8 files):            + SSSE3 SSE4_1 POPCNT SSE4_2 FP16 FMA3 AVX AVX2
--
--   C/C++:
--     Built as dynamic libs?:      YES
--     C++11:                       YES
--     C++ Compiler:                /bin/c++  (ver 7.2.0)
--     C++ flags (Release):         -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wuninitialized -Winit-self -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-comment -Wno-implicit-fallthrough -fdiagnostics-show-option -Wno-long-long -pthread -fomit-frame-pointer -ffunction-sections  -msse -msse2 -msse3 -fvisibility=hidden -fvisibility-inlines-hidden -O3 -DNDEBUG  -DNDEBUG
--     C++ flags (Debug):           -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wuninitialized -Winit-self -Wno-narrowing -Wno-delete-non-virtual-dtor -Wno-comment -Wno-implicit-fallthrough -fdiagnostics-show-option -Wno-long-long -pthread -fomit-frame-pointer -ffunction-sections  -msse -msse2 -msse3 -fvisibility=hidden -fvisibility-inlines-hidden -g  -O0 -DDEBUG -D_DEBUG
--     C Compiler:                  /bin/cc
--     C flags (Release):           -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wuninitialized -Winit-self -Wno-narrowing -Wno-comment -Wno-implicit-fallthrough -fdiagnostics-show-option -Wno-long-long -pthread -fomit-frame-pointer -ffunction-sections  -msse -msse2 -msse3 -fvisibility=hidden -O3 -DNDEBUG  -DNDEBUG
--     C flags (Debug):             -fsigned-char -W -Wall -Werror=return-type -Werror=non-virtual-dtor -Werror=address -Werror=sequence-point -Wformat -Werror=format-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wuninitialized -Winit-self -Wno-narrowing -Wno-comment -Wno-implicit-fallthrough -fdiagnostics-show-option -Wno-long-long -pthread -fomit-frame-pointer -ffunction-sections  -msse -msse2 -msse3 -fvisibility=hidden -g  -O0 -DDEBUG -D_DEBUG
--     Linker flags (Release):
--     Linker flags (Debug):
--     ccache:                      NO
--     Precompiled headers:         YES
--     Extra dependencies:          dl m pthread rt /lib64/libGLU.so /lib64/libGL.so /lib64/libtbb.so
--     3rdparty dependencies:
--
--   OpenCV modules:
--     To be built:                 core flann hdf imgproc ml objdetect phase_unwrapping photo plot reg surface_matching video xphoto bgsegm dnn face freetype fuzzy img_hash imgcodecs shape videoio xobjdetect highgui superres bioinspired dpm features2d line_descriptor saliency text calib3d ccalib cvv datasets rgbd stereo structured_light tracking videostab xfeatures2d ximgproc aruco optflow stitching python3
--     Disabled:                    js world contrib_world
--     Disabled by dependency:      -
--     Unavailable:                 cudaarithm cudabgsegm cudacodec cudafeatures2d cudafilters cudaimgproc cudalegacy cudaobjdetect cudaoptflow cudastereo cudawarping cudev java python2 ts viz cnn_3dobj dnn_modern matlab sfm
--
--   GUI:
--     QT 5.x:                      YES (ver 5.9.2)
--     QT OpenGL support:           YES (Qt5::OpenGL 5.9.2)
--     OpenGL support:              YES (/lib64/libGLU.so /lib64/libGL.so)
--     VTK support:                 NO
--
--   Media I/O:
--     ZLib:                        /lib64/libz.so (ver 1.2.11)
--     JPEG:                        /lib64/libjpeg.so (ver )
--     WEBP:                        /lib64/libwebp.so (ver encoder: 0x020e)
--     PNG:                         /lib64/libpng.so (ver 1.6.34)
--     TIFF:                        /lib64/libtiff.so (ver 42 - 4.0.8)
--     JPEG 2000:                   /lib64/libjasper.so (ver 2.0.14)
--     OpenEXR:                     /lib64/libImath.so /lib64/libIlmImf.so /lib64/libIex.so /lib64/libHalf.so /lib64/libIlmThread.so (ver 2.2.0)
--     GDAL:                        NO
--     GDCM:                        NO
--
--   Video I/O:
--     DC1394 1.x:                  NO
--     DC1394 2.x:                  YES (ver 2.2.5)
--     FFMPEG:                      YES
--       avcodec:                   YES (ver 57.107.100)
--       avformat:                  YES (ver 57.83.100)
--       avutil:                    YES (ver 55.78.100)
--       swscale:                   YES (ver 4.8.100)
--       avresample:                YES (ver 3.7.0)
--     GStreamer:
--       base:                      YES (ver 1.12.3)
--       video:                     YES (ver 1.12.3)
--       app:                       YES (ver 1.12.3)
--       riff:                      YES (ver 1.12.3)
--       pbutils:                   YES (ver 1.12.3)
--     OpenNI:                      NO
--     OpenNI PrimeSensor Modules:  NO
--     OpenNI2:                     NO
--     PvAPI:                       NO
--     GigEVisionSDK:               NO
--     Aravis SDK:                  NO
--     UniCap:                      NO
--     UniCap ucil:                 NO
--     V4L/V4L2:                    NO/YES
--     XIMEA:                       NO
--     Xine:                        NO
--     Intel Media SDK:             NO
--     gPhoto2:                     YES
--
--   Parallel framework:            TBB (ver 2018.0 interface 10000)
--
--   Trace:                         YES (with Intel ITT)
--
--   Other third-party libraries:
--     Use Intel IPP:               2017.0.3 [2017.0.3]
--                at:               /home/pdxjohnny/Documents/cpp/opencv/opencv-3.3.1/build/3rdparty/ippicv/ippicv_lnx
--     Use Intel IPP IW:            sources (2017.0.3)
--                   at:            /home/pdxjohnny/Documents/cpp/opencv/opencv-3.3.1/build/3rdparty/ippicv/ippiw_lnx
--     Use VA:                      NO
--     Use Intel VA-API/OpenCL:     NO
--     Use Lapack:                  NO
--     Use Eigen:                   NO
--     Use Cuda:                    NO
--     Use OpenCL:                  YES
--     Use OpenVX:                  NO
--     Use custom HAL:              NO
--
--   OpenCL:                        <Dynamic loading of OpenCL library>
--     Include path:                /home/pdxjohnny/Documents/cpp/opencv/opencv-3.3.1/3rdparty/include/opencl/1.2
--     Use AMDFFT:                  NO
--     Use AMDBLAS:                 NO
--
--   Python 2:
--     Interpreter:                 /bin/python2.7 (ver 2.7.14)
--
--   Python 3:
--     Interpreter:                 /usr/bin/python3 (ver 3.6.3)
--     Libraries:                   /lib64/libpython2.7.so (ver 3.6.3)
--     numpy:                       /home/pdxjohnny/.local/lib/python3.6/site-packages/numpy/core/include (ver 1.13.3)
--     packages path:               lib/python3.6/site-packages
--
--   Python (for build):            /bin/python2.7
--
--   Java:
--     ant:                         NO
--     JNI:                         /usr/lib/jvm/default/include /usr/lib/jvm/default/include/linux /usr/lib/jvm/default/include
--     Java wrappers:               NO
--     Java tests:                  NO
--
--   Matlab:                        Matlab not found or implicitly disabled
--
--   Documentation:
--     Doxygen:                     NO
--
--   Tests and samples:
--     Tests:                       NO
--     Performance tests:           NO
--     C/C++ Examples:              NO
--
--   Install path:                  /usr
--
--   cvconfig.h is in:              /home/pdxjohnny/Documents/cpp/opencv/opencv-3.3.1/build
-- -----------------------------------------------------------------
--
-- Configuring done
-- Generating done
-- Build files have been written to: /home/pdxjohnny/Documents/cpp/opencv/opencv-3.3.1/build
```

