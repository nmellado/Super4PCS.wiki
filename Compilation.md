Super4PCS is now supported for both Linux and Windows platforms (thanks to [Yonatan Sade](http://github.com/Yonatan-Sade), who helped a lot on this topic). 

The two platforms are however requiring different compilation systems, and the compilation instructions differ.


***


## Windows Builds
Super4PCS requires c++11 features, and requires at least Microsoft Visual Studio 2015.


###Dependencies
The library and the standalone application require:
* [Eigen](http://eigen.tuxfamily.org/)
* [OpenCV](http://opencv.org/): you need to download the binaries from the [OpenCV website](http://opencv.org/downloads.html) (tested with opencv_world310).
Other dependencies (Chealpix, cfitsio and ann) are included in the solution.

Include (Eigen, OpenCV) and lib (OpenCV) directories must be properly configured in Visual Studio to run the provided solution (see how-to [here](https://social.msdn.microsoft.com/Forums/vstudio/en-US/a494abb8-3561-4ebe-9eb0-6f644a679862/visual-studio-2010-professional-how-to-add-include-directory-for-all-projects?forum=vcgeneral#7b5ab5f2-f793-4b0e-a18a-679948d12bdd)):
* Include directories: `path-to-eigen\`, `path-to-opencv\build\include`,
* Library directories: `path-to-opencv\build\x64\vc14\lib`.

![](https://raw.githubusercontent.com/nmellado/Super4PCS/gh-pages/images/VStudio-globalFolders.png)

###Compiling
Open Super4PCS.sln, and compile the solution (default mode is Debug).
The output directory is defined as `$(SolutionDir)\$(Platform)\$(Configuration)\`

###Warning
Windows builds have been less tested than Linux builds.
Your feedback is welcome.


***

## Linux Builds
We use the CMake build system, to compile the standalone application and the unit-tests. An internet connection is required when compiling the tests to download datasets from the Internet (Standford repository). 

###Dependencies
Library and standalone application:
* [Eigen](http://eigen.tuxfamily.org/)
* [LibANN-1.1.2](http://www.cs.umd.edu/~mount/ANN/) (currently working on removing this dependency)
* [OpenCV](http://opencv.org/)
* [CFITSIO](http://heasarc.gsfc.nasa.gov/fitsio/fitsio.html), a dependency of chealpix. Both ubuntu and debian provide a virtual package 'cfitsio-dev' or 'libcfitsio-dev'.

Tests:
* [Boost-filesystem](http://www.boost.org/doc/libs/1_57_0/libs/filesystem/doc/index.htm), used to read dataset folders

Super4PCS also requires [Chealpix](http://healpix.jpl.nasa.gov/html/csubnode4.htm), but we included it in the source tree to ease the installation procedure.


###Compiling
The simplest solution is to use cmake, from the source directory:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DANN_DIR=/your/path/to/ann_1.1.2/ ..
```
Note: For now Super4PCS has been tested on Linux plateforms (Ubuntu, Debian).

Chealpix sources are now part of the Super4PCS repository and are compiled automatically.
However, ANN doesn't come with a cmake package, so you need to set its path by hand (this will be fixed later).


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