Since Release v1.1.x we improved the usability of Super4PCS as an application or as a library.

To run the application, you just need to:

1. Compile the source code (checkout the [Compilation](https://github.com/nmellado/Super4PCS/wiki/Compilation)), or download the latest [release](https://github.com/nmellado/Super4PCS/releases) to obtain the Super4PCS binary.
2. Go to the script folder, and run the `run-example` script from there.


If you want to go further, you can also download the demo datasets, including 3D models from the original paper. To do so, you can either call `cmake dl-datasets` if you use Super4PCS from sources, or directly at downloading this [file](https://www.irit.fr/~Nicolas.Mellado/dl/datasets/point-clouds/Super4PCS-dataset-demo1.zip) (MD5: `ad1e172902b41a3f17e9b4901adf3ba5`). To run the demo, 
 * Go to `assets/demo1/`,
 * Call the `run` script, which will register the 3D models (point clouds, meshes, etc). 
 * To check the registration output, you can use the meshlab projects (files `*.mlp`) provided in the dataset subfolders.
   * Note that this demo does not include local registration, ICP must be ran in post-process to obtain fine alignment.

You may also want to check out the [usage](Usage) page for more details on the Super4PCS parameters.