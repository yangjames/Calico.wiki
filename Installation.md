# Library dependencies

## Dependency Installation instructions

### Ubuntu 22.04
```
sudo apt install -y build-essential libatlas-base-dev libgoogle-glog-dev \
    libgflags-dev libeigen3-dev libgtest-dev libgmock-dev libabsl-dev \
    python3-dev python3-pytest bind11-dev libceres-dev libyaml-cpp-dev \
    libopencv-dev python3-opencv
```
### Ubuntu 20.04
Ubuntu 20.04 does not have debian packages for Ceres Solver or Abseil, so these libraries will have to be built and installed separately.
```
sudo apt install -y build-essential libatlas-base-dev libgoogle-glog-dev \
    libgflags-dev libeigen3-dev libgtest-dev libgmock-dev python3-dev \
    python3-pytest pybind11-dev libyaml-cpp-dev libopencv-dev python3-opencv
```
```
cd ~
wget http://ceres-solver.org/ceres-solver-2.1.0.tar.gz
tar zxf ceres-solver-2.1.0.tar.gz
mkdir ceres-bin
cd ceres-bin
cmake ../ceres-solver-2.1.0
make -j3
sudo make install
```
```
cd ~
git clone https://github.com/abseil/abseil-cpp.git
cd ~/abseil-cpp
cmake -S . -B build -DCMAKE_CXX_STANDARD=17 -DCMAKE_POSITION_INDEPENDENT_CODE=ON
cmake --build build
sudo cmake --install build
```

## Core dependencies
- [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page)
- [Ceres Solver](http://ceres-solver.org/)
- [Abseil](https://abseil.io/)
- [Pybind11](https://pybind11.readthedocs.io/en/stable/)
- [OpenCV](https://opencv.org/)
- [Gtest](https://github.com/google/googletest)
- [CMake 3.0](https://cmake.org/)
- [yaml-cpp](https://github.com/jbeder/yaml-cpp)
- [Python](https://www.python.org/)

## Indirect dependencies
- [LAPACK](https://netlib.org/lapack/)
  - Required by Ceres Solver
- [glog](https://github.com/google/glog)
  - Required by Ceres Solver
