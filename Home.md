Welcome to the hellstroms_hive wiki!

Broadly speaking, hellstroms_hive is broken up into two main subsections:
* **[VertexReconstruction](https://github.com/markrosslonergan/hellstroms_hive/wiki/VertexReconstruction):** Takes as input all pandora tracks and showers, finds possible vertex candidates that contain _at least_ one shower and any number of tracks and saves to a lighter vertexed.root file
* **[DeltaRad](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad-:-A-dual-BDT-based-multivariate-analysis-framework):** Takes as input the vertexed.root file produced by VertexReconstruction stage and performs a dual BDT based selection for a given topological and signal criteria. 