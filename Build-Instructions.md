## Overview

The EmuSC project consist of two independent parts; libEmuSC and EmuSC frontend application. Both parts have their own build system and built separately. The source directory tree looks like this:
```
   /emusc                 Project root folder

   /emusc/libemusc/       Root folder for libEmuSC
   /emusc/libemusc/src    Source files for libEmuSC

   /emusc/emusc/          Root folder for EmuSC
   /emusc/emusc/cmake     CMake files for finding external libraries
   /emusc/emusc/res       Resource files, such as fonts and icons
   /emusc/emusc/src       Source files for EmuSC
   /emusc/emusc/utils     Utilities for creating deployable packages
```

The build system is [CMake](https://cmake.org/) and programming language is C++.


## General

The generic build instructions are:
1. Enter the project's root directory
```
cd emusc
```
2. Run cmake
```
cmake . -DCMAKE_BUILD_TYPE=Release
```
3. Build the application by running
```
make
```

This will generate all needed build files for both libEmuSC and EmuSC, and will make EmuSC binary link dynamically to libEmuSC in the source tree. For more detailed platform specific build instructions, see the following sections.

> [!TIP]
> If you are running on a computer with multiple cores, compiling the software can be much faster if you use the _-j_ parameter to make. E.g. _make -j4_ on a quad core computer.


## libEmuSC


### Dependencies

libEmuSC only depends on C++17 with thread support and CMake to build.


### Building on Linux

Exact instructions depends on the Linux distribution being used, but the general instructions are:
1. Install a C++17 compiler (typically g++), make, cmake and git. On a Debian based distribution this is done by
```
sudo apt install g++ make cmake git
```
2. Download the source code from GitHub by running
```
git clone https://github.com/skjelten/emusc.git
```
3. Enter the correct build directory
```
cd emusc/libemusc
```
4. Run cmake
```
cmake . -DCMAKE_BUILD_TYPE=Release
```
Or, if you want to build a static library
```
cmake . -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release
```
5. And finally build the library by running
```
make
```


### Building on macOS

While the C++ compiler comes with macOS, git and CMake must be installed manually. This can be done either by downloading them from their respective homepages, or be installed via 3rd. party package managers such as [Homebrew](https://brew.sh). For building libEmuSC you can follow these steps:

1. Install Homebrew by going to https://brew.sh and follow the install instruction
2. Install git and cmake
```
brew install git cmake
```
3. Download the source code from GitHub by running
```
git clone https://github.com/skjelten/emusc.git
```
4. Enter the correct build direcotory
```
cd emusc/libemusc
```
5. Run cmake
```
cmake . -DCMAKE_BUILD_TYPE=Release
```
Or, if you want to build a static library
```
cmake . -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release
```
6. And finally build the library by running
```
make
```

### Building on Windows

To build libEmuSC on MSYS2/MinGW-w64 you need to do the following steps:

1. Install MSYS2 build environment: https://www.msys2.org
2. Start the **MSYS2 UCRT64** console and install the necessary programs by running
```
pacman -S git make libtool mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake
```
3. Download the source code from GitHub by running
```
git clone https://github.com/skjelten/emusc.git
```
4. Enter the correct build direcotory
```
cd emusc/libemusc
```
5. Run cmake (note that you have to specify the build generator)
```
cmake . -G "MSYS Makefiles" -DCMAKE_BUILD_TYPE=Release
```
Or, if you want to build a static library
```
cmake . -G "MSYS Makefiles" -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release
```
6. And finally build the library by running
```
make
```


## EmuSC


### Dependencies

EmuSC depends on C++17 and [libQT](https://www.qt.io/product/framework) (version 5 or 6) in addition to CMake and platform dependent APIs for MIDI and audio.


### Building on Linux

Note the following build dependencies for Linux:
* ALSA development files (libasound2-dev on Debian based distributions) is needed for MIDI input and ALSA audio.
* PulseAudio development files (libpulse-dev on Debian based distributions) is needed for PulseAudio support.
* JACK development files (libjack-jackd2-dev on Debian based distributions) is needed for JACK support
* QT Multimedia development framework (qtmultimedia5-dev or qt6-multimedia-dev on Debian based distributions) is needed for QT Multimedia support

After required dependencies are fixed, build EmuSC with the following steps:
1. Enter the correct build directory
```
cd emusc/emusc
```
2. Run cmake
```
cmake . -DCMAKE_BUILD_TYPE=Release
```
3. Build the application by running
```
make
```


### Building on macOS

For some weird reason has Apple decided to not follow the C standard in their MIDI implementation. Due to this, Clang is the required compiler for compiling MIDI support on macOS.

1. If you are using homebrew and do not have libQT installed, install homebrew's qt6 package
```
brew install qt6
```
2. Enter the correct build directory
```
cd emusc/emusc
```
3. Run cmake (modify the path to match your system)
```
cmake . -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt6/6.4.2
```
4. Build the application by running
```
make
```

> [!TIP]
> On mac EmuSC is built as a bundle. To make that bundle deployable to other macs that does not have libQT or libEmuSC installed, run the script _utils/macos_finalize_bundle.sh_. To create a dmg installer file you can run _utils/macos_create_dmg.sh_.


### Building on Windows

For building EmuSC on MSYS2/MinGW-w64 you need to do the following steps:

1. Install [MSYS2](https://www.msys2.org) build environment
2. Start the **MSYS2 UCRT64** console and install extra libraries needed by EmuSC
```
pacman -S mingw-w64-ucrt-x86_64-qt6-base mingw-w64-ucrt-x86_64-qt6-svg mingw-w64-ucrt-x86_64-qt6-charts mingw-w64-ucrt-x86_64-qt6-multimedia
```
3. Enter the correct build directory
```
cd emusc/emusc
```
4. Run cmake (note that you have to specify the build generator on Windows)
```
cmake . -G "MSYS Makefiles" -DCMAKE_BUILD_TYPE=Release
```
5. And finally build the application by running
```
make
```

To make EmuSC able to run outside the MSYS environment you need to run a deploy script that will copy all needed files to `emusc/BUILD_WIN32`. To run this script follow these steps:
1. Install libQT deployment tools
```
pacman -S mingw-w64-ucrt-x86_64-qt6-tools
```
2. Run the script:
```
cd emusc/utils
./msys_create_dll_bundle.sh ../src
```

The `emusc/BUILD_WIN32` directory shall now contain all files needed to run EmuSC on any Windows computer.

> [!TIP]
> If you run in a Linux environment you can also cross-compile the Windows binary by using the MinGW toolchain.
