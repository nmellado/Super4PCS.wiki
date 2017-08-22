Tests are currently under active development. We use the following tools in this project:
* Travis: continuous integration for linux and MacOS
* AppVeyor: continuous integration for windows
* [CDash](http://my.cdash.org/index.php?project=Super4PCS): reporting

Continuous Integration status:

| Linux/MacOS | Windows  |
|-------------|----------|
| [![Build Status](https://api.travis-ci.org/nmellado/Super4PCS.svg?branch=master)](https://travis-ci.org/nmellado/Super4PCS) | [![Build Status](https://ci.appveyor.com/api/projects/status/reg4cmhn309w1s8k/branch/master?svg=true)](https://ci.appveyor.com/project/nmellado/super4pcs) |

To simply run the tests on your computer, call `make buildtest && make test` from your `build` folder.
To submit the result of the tests from your computer, and run `ctest -D Experimental`. 

Tests currently available:
* `pair_extraction`: generate random point clouds in 2, 3 and 4D, and query the pair generation structure with various radius.
* `quad_extraction`: generate random point clouds in 3D and query the quad generation structure with various radius. Routines from 4PCS and Super4PCS are then compared. This test is still in development mode and would need some improvements.
* `matching`: test the whole Super4PCS pipeline by registering range maps from the standford repository. You need an internet connection to build this test, since the datasets are downloaded at this time. Here range maps are registered sequentially, and the test is passed only if the estimated transformation is close enough to the GT provided in the dataset.