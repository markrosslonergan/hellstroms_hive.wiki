Welcome to the HIVE 2.0 wiki!

A bad tutorial will be build here: [https://github.com/markrosslonergan/hellstroms_hive/wiki/Hive-v2.0-Tutorial](https://github.com/markrosslonergan/hellstroms_hive/wiki/Hive-v2.0-Tutorial)

For running the singlephoton analyzer module see here: [https://github.com/markrosslonergan/hellstroms_hive/wiki/SinglePhoton_Analyzer_Module](https://github.com/markrosslonergan/hellstroms_hive/wiki/SinglePhoton_Analyzer_Module)

### Quick Install
```
git clone https://github.com/markrosslonergan/hellstroms_hive.git
cd hellstroms_hive
git checkout -b feature/markross_hive_v2.0 origin/feature/markross_hive_v2.0
cd hive
source gpvm_setup.sh
cd build
cmake ..
make -j4
```








### Everything Below Here is Obsolete! YA


Broadly speaking, hellstroms_hive is broken up into two main subsections:
* **[VertexReconstruction](https://github.com/markrosslonergan/hellstroms_hive/wiki/VertexReconstruction):** Takes as input all pandora tracks and showers, finds possible vertex candidates that contain _at least_ one shower and any number of tracks and saves to a lighter vertexed.root file
* **[DeltaRad](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad-:-A-dual-BDT-based-multivariate-analysis-framework):** Takes as input the vertexed.root file produced by VertexReconstruction stage and performs a dual BDT based selection for a given topological and signal criteria. 

Although not part of the hellstroms_hive repo. Here we will disucss the MCC9 uboonecode that builds the vertexed files
* **[feature/markross_SinglePhotonMCC9](https://github.com/markrosslonergan/hellstroms_hive/wiki/markross_SinglePhotonMCC9):** Is the ubana branch that creates the vertexed_singlephoton.root simple files from artroot files.   


As a very quick overview of the analysis:  
1. [ArtRoot -> FillLight.root] Simple analysis light-trees (.root files) are created from artroot files using **feature/markross_deltaRadLEE**
2. [FillLight.root -> vertexed.root] These simple (but still large) light-trees are then run over by **VertexReconstruction** to produced a vertexed root file (smaller, even simpler only containing info related to vertexs)
3. [vertexed.root -> Results!] Vertexed.root files are then used to train the BDT and produce all the results (**DeltaRad**)

![](https://i.imgur.com/UKoq6sO.png)