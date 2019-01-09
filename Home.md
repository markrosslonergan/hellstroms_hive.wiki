Welcome to the hellstroms_hive wiki!

Broadly speaking, hellstroms_hive is broken up into two main subsections:
* **[VertexReconstruction](https://github.com/markrosslonergan/hellstroms_hive/wiki/VertexReconstruction):** Takes as input all pandora tracks and showers, finds possible vertex candidates that contain _at least_ one shower and any number of tracks and saves to a lighter vertexed.root file
* **[DeltaRad](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad-:-A-dual-BDT-based-multivariate-analysis-framework):** Takes as input the vertexed.root file produced by VertexReconstruction stage and performs a dual BDT based selection for a given topological and signal criteria. 

Although not part of the hellstroms_hive repo. [OLD MCC8]
* **[feature/markross_deltaRadLEE](https://github.com/markrosslonergan/hellstroms_hive/wiki/markross_deltaRadLEE):** Is the uboonecode branch that creates the FillLightTree.root simple files from artroot files that the VertexReconstruction is ran on.   

Although not part of the hellstroms_hive repo. Here we will disucss the uboonecode that builds the vertexed files
* **[feature/markross_SinglePhotonMCC9](https://github.com/markrosslonergan/hellstroms_hive/wiki/markross_SinglePhotonMCC9):** Is the ubana branch that creates the vertexed_singlephoton.root simple files from artroot files.   


As a very quick overview of the analysis:  
1. [ArtRoot -> FillLight.root] Simple analysis light-trees (.root files) are created from artroot files using **feature/markross_deltaRadLEE**
2. [FillLight.root -> vertexed.root] These simple (but still large) light-trees are then run over by **VertexReconstruction** to produced a vertexed root file (smaller, even simpler only containing info related to vertexs)
3. [vertexed.root -> Results!] Vertexed.root files are then used to train the BDT and produce all the results (**DeltaRad**)

![](https://i.imgur.com/UKoq6sO.png)