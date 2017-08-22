Super4PCS is now supported for Linux, MacOS and Windows platforms using the CMake build chain. 
In this file we first review the general compilation process, and then describe platform-specific aspects.

For people in a hurry:
```
git clone ...
mkdir build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=./install
make install
cd install/scripts/
./run-example.sh
```

## Compilation with CMAKE

### Dependencies
Super4PCS takes care of its own dependencies, and downloads them when required. As a result, **you may need an internet connection for the first compilation**.

The libraries and the standalone application require:
* [Eigen](http://eigen.tuxfamily.org/). The library is automagically downloaded and configured by the cmake process. If you need to force using Eigen from a specific path, call CMAKE with `-DEIGEN3_INCLUDE_DIR=/path/to/eigen`.

In order to load textures for 3d meshes, the IO module needs:
* [OpenCV](http://opencv.org/): binaries can be downloaded from the [OpenCV website](http://opencv.org/downloads.html). Texture loading is disabled if OpenCV is not available. Point-clouds with colors are not affected.

Tests:
* [Boost-filesystem](http://www.boost.org/doc/libs/1_57_0/libs/filesystem/doc/index.htm), used to read dataset folders. Tests can be disabled by calling CMAKE with `-DSUPER4PCS_BUILD_TEST=FALSE`.

### CMake Options
Our CMake scripts can be configured using the following options:
* `OPTION (SUPER4PCS_COMPILE_TESTS "Enable testing" TRUE)`
* `OPTION (IO_USE_OPENCV "Use OpenCV for texture loading" TRUE)`
* `OPTION (ENABLE_TIMING "Enable computation time recording" FALSE)`
* `OPTION (SUPER4PCS_USE_CHEALPIX "Use Chealpix for orientation filtering (deprecated)" FALSE)` We recommend to keep this option to `FALSE`. 
* `OPTION (DL_DATASETS "Download demo datasets and associated run scripts" FALSE)`

Options can be set by calling `cmake -DMY_OPTION=TRUE`, or by editing the file [CMakeList.txt](https://github.com/nmellado/Super4PCS/blob/master/CMakeLists.txt) (not recommended).

### Compilation targets
Our CMAKE scripts provide several targets:
* `install`: build the libraries, the main application and install them to a dedicated folder alongside with demo scripts and assets. This is **recommended** target. The installation folder is by default: `ROOT_DIR/Super4PCS-${Super4PCS_VERSION_MAJOR}.${Super4PCS_VERSION_MINOR}`.
It can be customized by calling cmake with `-DINSTALL_DIR=your_path`.
* `all`/`Super4PCS`: build the libraries and the main Super4PCS application,
* `buildtests`: compile tests. This target is generated only if `SUPER4PCS_BUILD_TEST` option is set to `TRUE`,
* `test`: run the tests locally
* `dl-datasets`: download the demo datasets. 

### Installed directories structure:
After compilation and installation, you should obtain the following structure:
```
installation-directory/
  - assets     -> contains the demo hippo files, and the downloaded datasets if any
  - bin        -> contains the main Super4PCS application
  - include    -> header files of the Super4PCS library
  - lib        -> contains the libs super4pcs_algo and super4pcs_io, and chealpix if compiled
  - scripts    -> demo scripts allowing to register the hippo meshes
```

***

## Linux and MacOS Builds
Nothing specific here, just call:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make install
```

***

## Windows Builds
Super4PCS requires c++11 features and CMake support. We recommend to use Microsoft Visual Studio 2017 with [CMake plugin](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/cmake-support-in-visual-studio/). CMake standalone is also supported (and used for Continuous Integration on AppVeyor).

By default, the project can be opened and compiled straight away with no parameter setting.

If you want to compile with OpenCV and/or Boost support, the dependency directories must be properly configured in Visual Studio.
They can be set either when calling [CMake](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/cmake-support-in-visual-studio/#configure-cmake) or globally by configuring Visual Studio (see how-to [here](https://social.msdn.microsoft.com/Forums/vstudio/en-US/a494abb8-3561-4ebe-9eb0-6f644a679862/visual-studio-2010-professional-how-to-add-include-directory-for-all-projects?forum=vcgeneral#7b5ab5f2-f793-4b0e-a18a-679948d12bdd)):
* Include directories: ``path-to-opencv\build\include`,
* Library directories: `path-to-opencv\build\x64\vc14\lib`.

![](https://raw.githubusercontent.com/nmellado/Super4PCS/gh-pages/images/VStudio-globalFolders.png)

***

## Debug mode and performances
Note that we heavily use template mechanisms that requires to enable inlining in order to be efficient. Compiling in Debug mode without inlining may result in longer running time than expected.