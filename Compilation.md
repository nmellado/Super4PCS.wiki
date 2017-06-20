Super4PCS is now supported for Linux and Windows platforms using the CMake build chain. 
In this file we first review the general compilation process, and then describe platform-specific aspects.

## Compilation with CMAKE

### Dependencies
The libraries and the standalone application require:
* [Eigen](http://eigen.tuxfamily.org/). Path can be set by calling CMAKE with `-DEIGEN3_INCLUDE_DIR=/path/to/eigen`.

In order to load textures for 3d meshes, the IO module needs:
* [OpenCV](http://opencv.org/): binaries can be downloaded from the [OpenCV website](http://opencv.org/downloads.html).

Tests:
* [Boost-filesystem](http://www.boost.org/doc/libs/1_57_0/libs/filesystem/doc/index.htm), used to read dataset folders. Tests can be disabled by calling CMAKE with `-DSUPER4PCS_BUILD_TEST=FALSE`.

### CMake Options
Our CMake scripts can be configured using the following options:
* `OPTION (SUPER4PCS_COMPILE_TESTS "Enable testing" TRUE)`
* `OPTION (IO_USE_OPENCV "Use OpenCV for texture loading" TRUE)`
* `OPTION (ENABLE_TIMING "Enable computation time recording" FALSE)`
* `OPTION (SUPER4PCS_USE_CHEALPIX "Use Chealpix for orientation filtering (deprecated)" FALSE)` We recommend to keep this option to `FALSE`. 
* `OPTION (DL_DATASETS "Download demo datasets and associated run scripts" FALSE)`

Options can be set by calling `cmake -DMY_OPTION=TRUE`, or by editing the file [CMakeList.txt](https://github.com/nmellado/Super4PCS/blob/master/CMakeLists.txt)

### Compilation targets
Our CMAKE scripts provide several targets:
* `all`/`Super4PCS`: build the libraries and the main Super4PCS application,
* `buildtests`: compile tests. This target is generated only if `SUPER4PCS_BUILD_TEST`option is set to `TRUE`,
* `test`: run the tests locally
* `dl-datasets`: download the demo datasets. 

***


## Windows Builds
Super4PCS requires c++11 features and CMake support. We recommend to use Microsoft Visual Studio 2017 with [CMake plugin](https://blogs.msdn.microsoft.com/vcblog/2016/10/05/cmake-support-in-visual-studio/).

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
Nothing specific here, just call:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DANN_DIR=/your/path/to/ann_1.1.2/ ..
```
QtCreator and other IDE supporting CMake may also be used.

***

## MacOS Builds
MACOS build should work as Linux builds.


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