### This is a (somewhat obsolete:)) step-by-step guide on how to deploy OpenCV 3.0.0 beta, but it should work for other, more recent versions of OpenCV as well.
**NOTE!** Only Ubuntu 14.04 is supported by this guide, despite it might work on different systems as well.

1) Install prerequisites
```
sudo apt-get install build-essential
sudo apt-get install cmake cmake-qt-gui git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```
It is also recommended to install the latest graphics drivers

2) [Download](https://github.com/Itseez/opencv/archive/3.0.0-beta.zip) OpenCV itself

3) Configure and install OpenCV
+ Create a directory for the lib
```
sudo mkdir /randomstuff
sudo chown $USER /randomstuff
sudo chmod 744 /randomstuff
```
+ Unpack the contents of the downloaded archive to the created directory
+ Launch CMake
```
cd /randomstuff/opencv-3.0.0-beta
mkdir build
cd build
cmake-gui
```
+ Configure the build with CMake
  + set full path to OpenCV source code (/randomstuff/opencv-3.0.0-beta)
  + set full path to <cmake_build_dir> (/randomstuff/opencv-3.0.0-beta/build)
  + run “Configure” than press “Finish” 
  + check the boxes you want
  + ensure that installation path (CMAKE_INSTALL_PREFIX) is */usr/local*
  + run “Configure” again
  + run “Generate” and close CMake
+ Build OpenCV
```
make -j8
sudo make install
```

###### Useful links:
+ The official site: <http://opencv.org/>
+ Source download link: <https://github.com/Itseez/opencv/archive/3.0.0-beta.zip>
+ Reference manual: <http://docs.opencv.org/3.0-beta/modules/refman.html>
+ User guide: <http://docs.opencv.org/3.0-beta/doc/user_guide/user_guide.html>
+ Tutorials: <http://docs.opencv.org/3.0-beta/doc/tutorials/tutorials.html>
+ Official installation instructions: <http://docs.opencv.org/trunk/doc/tutorials/introduction/linux_install/linux_install.html>