Super4PCS is currently under active refactoring, in order to provide:
* a generic API with limited dependencies: Eigen, and in some cases Healpix. This issue has been partially solved by release [V.1.0.0](https://github.com/nmellado/Super4PCS/releases/tag/v1.0.0).
* wrappers to use with major related libraries, e.g. [Point Cloud Library](http://pointclouds.org/),
* a simple stand-alone application.

Testing procedures are also being developed in order to ensure stable performances during the refactoring process.

Here is the actual road-map:
* Use template functors classes to implement the different steps of the 4PCS algorithm. The idea is to provide different versions for each step (brute force, indexing-based) and ease the development of future variants. This item also requires a test running all variants and checking results and performances.
This issue has been partially solved by release [V.1.0.0](https://github.com/nmellado/Super4PCS/releases/tag/v1.0.0) using inheritance. Template functors will be used to call external Functors during major computation steps, mostly for monitoring and debugging purpose. Extendability should also be improved by this mean.
* Develop wrappers to point-cloud and mesh processing libraries