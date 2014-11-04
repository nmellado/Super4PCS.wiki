Super4PCS is currently under active refactoring, in order to provide:
* a generic API with limited dependencies: Eigen, and in some cases Healpix.
* wrappers to use with major related libraries, e.g. [Point Cloud Library](http://pointclouds.org/),
* a simple stand-alone application.

Testing procedures are also being developed in order to ensure stable performances during the refactoring process.

Here is the actual road-map:
* Use template functors classes to implement the different steps of the 4PCS algorithm. The idea is to provide different versions for each step (brute force, indexing-based) and ease the development of future variants. This item also requires a test running all variants and checking results and performances.
* **In progress**: Remove unwanted dependencies, such as OpenCV and libANN (an internal kdtree is already included).
* Develop wrappers to point-cloud and mesh processing libraries