Super4PCS is now supported for Linux and Windows platforms using the CMake build chain. 
MACOSX support is currently buggy.

***


## Windows Builds
Super4PCS requires c++11 features and CMake support. We recommend to use Microsoft Visual Studio 2017 with [CMake plugin](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/cmake-support-in-visual-studio/).


### Dependencies
The libraries and the standalone application require:
* [Eigen](http://eigen.tuxfamily.org/)

In order to load textures for 3d meshes, the IO module needs:
* [OpenCV](http://opencv.org/): you need to download the binaries from the [OpenCV website](http://opencv.org/downloads.html) (tested with opencv_world310).

Tests:
* [Boost-filesystem](http://www.boost.org/doc/libs/1_57_0/libs/filesystem/doc/index.htm), used to read dataset folders


The dependency directories must be properly configured in Visual Studio to run the provided CMake project.
They can be set either when calling [CMake](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/cmake-support-in-visual-studio/#configure-cmake) or globally by configuring Visual Studio (see how-to [here](https://social.msdn.microsoft.com/Forums/vstudio/en-US/a494abb8-3561-4ebe-9eb0-6f644a679862/visual-studio-2010-professional-how-to-add-include-directory-for-all-projects?forum=vcgeneral#7b5ab5f2-f793-4b0e-a18a-679948d12bdd)):
* Include directories: `path-to-eigen\`, `path-to-opencv\build\include`,
* Library directories: `path-to-opencv\build\x64\vc14\lib`.

![](https://raw.githubusercontent.com/nmellado/Super4PCS/gh-pages/images/VStudio-globalFolders.png)

### Compile and Run

Once you installed the CMake plugin, open the Super4PCS directory.
The CMakeList.txt script should be recognized automatically.
Set the build output to `Super4pcs.exe` and build to solution.

***

## Linux Builds
We use the CMake build system, to compile the standalone application and the unit-tests. An internet connection is required when compiling the tests to download datasets from the Internet (Standford repository). 


###Dependencies
Library and standalone application:
* [Eigen](http://eigen.tuxfamily.org/)
* [OpenCV](http://opencv.org/)

Tests:
* [Boost-filesystem](http://www.boost.org/doc/libs/1_57_0/libs/filesystem/doc/index.htm), used to read dataset folders

Super4PCS also requires [Chealpix](http://healpix.jpl.nasa.gov/html/csubnode4.htm), but we included it in the source tree to ease the installation procedure.


###Compiling
From the source directory:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DANN_DIR=/your/path/to/ann_1.1.2/ ..
```
Note: For now Super4PCS has been tested on Linux plateforms (Ubuntu, Debian).

Chealpix sources are now part of the Super4PCS repository and are compiled automatically.
However, ANN doesn't come with a cmake package, so you need to set its path by hand (this will be fixed later).

***

## MacOS Builds
Tested with Sierra (10.12.1) by [xinkang](https://github.com/xinkang). See issue #23 for details.

We use the CMake build system as for Linux builds.

###Dependencies
* [Eigen](http://eigen.tuxfamily.org/)
* [LibANN-1.1.2](http://www.cs.umd.edu/~mount/ANN/)
* [OpenCV](http://opencv.org/)
* [CFITSIO](http://heasarc.gsfc.nasa.gov/fitsio/fitsio.html), a dependency of chealpix. Tested with version 3.390, installed with Homebrew.

###Compiling
Follow Linux platform instructions.


***



##Compilation errors
You may encounter compilation issues when compiling with old versions of Eigen and C++11:
```
/somePath/eigen3/Eigen/src/Core/util/Macros.h:252:35: error: unable to find string literal operator ‘operator""X’
 #define EIGEN_ASM_COMMENT(X)  asm("#"X)
                                    ^
/somePath/eigen3/Eigen/src/Core/products/GeneralBlockPanelKernel.h:604:1: note: in expansion of macro ‘EIGEN_ASM_COMMENT’
 EIGEN_ASM_COMMENT("mybegin2");
 ^
```
You can easily fix it by:
* update and use an up-to-date version of [Eigen](http://eigen.tuxfamily.org/). You may need to call
```
cmake -DEIGEN3_INCLUDE_DIR=/your/path/to/eigen/ ..
```
* Not recommended: modify one line in Eigen sources (Instructions [here](https://sourceforge.net/p/pagmo/mailman/message/30074799/)).


***


##Debug mode and performances
Note that we heavily use template mechanisms that requires to enable inlining in order to be efficient. Compiling in Debug mode without inlining may result in longer running time than expected.