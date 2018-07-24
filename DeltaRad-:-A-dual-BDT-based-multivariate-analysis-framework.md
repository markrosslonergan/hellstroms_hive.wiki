## Building and compiling
The following environment on the uboone gpvms is guaranteed to work with the latest versions of hellstroms_hive. In general you have quite a bit of flexibility and you should be able to get it working under most versions of root/cmake/gcc. 

`source /grid/fermiapp/products/uboone/setup_uboone.sh`  
`setup ninja v1_6_0`  
`setup uboonecode v06_26_01_13 -qe10:prof`  
`setup gallery v1_03_08 -qe10:nu:prof`  
`setup cmake v3_7_1`  
`setup gcc v6_4_0`  
`setup root v6_12_04e -q e15:prof`   

Inside the `deltarad/` folder is a usual source (.cxx) `src/`  include (.h) `inc/` and `build/` folder structure. The following should be all that's needed to build the core program;  

`cd build`  
`cmake ..`   
`make`   

with the resulting executable being generated in `/build/src/`. 

## bdt_flow: What defines each stage of the analysis.
The class bdt_flow (header only in [`/inc/bdt_flow.h`](https://github.com/markrosslonergan/hellstroms_hive/blob/master/deltaRad/inc/bdt_flow.h)) stores the _"flow"_ of the analysis. By this I mean it stores the:  
* Topological cuts  (e.g 1 track 1 shower) 
* Base Cuts (e.g any signal definition `nu_pdg == 11`)
* Precuts (Pre-cuts can be used to remove badly reconstructed areas e.g reco_shower_energy[0]< 0.02)
* Cosmic focused BDT information
* BNB focused BDT information
* Postcuts (We don't currently use postcuts, but they can be used post BDT to restrict the region of a variable for physically motivated reasons)

Whenever you are working with a sample, be it Monte Carlo or Data, it will be associated with a bdt_flow that lets us know exactly what cut to make at what stage of the analysis. The 5 stages of the analysis are:

0. Topological Cuts + Base Cuts
1. Precuts
2. Cosmic BDT cuts
3. BNB BDT cuts
4. Postcuts

By using bdt_flow's no matter where we are in the code, if we ask for the sample at stage 2 we will always get the same events. Similarly we can compare completely different samples (e.g signal and BNB external) at the same stage and be confident they can be compared at face value. In many ways the `bdt_flow` amounts to simple bookkeeping of all the cuts involved (and there can be many precuts that you dont want to have to type out each time!).  

Now that we have a concept of the "flow" of the analysis we need to define what we mean by a given "sample" or "dataset". This introduces the concept of 

## bdt_file: The core working class of DeltaRad

### Pre-calculating friend trees (bdt_precalc)

## Running Modes (--option or -o)
This command line argument defines the main process that is run upon execution of the `deltarad` executable. The purpose of many can be gleamed from the name. Clicking on each mode below will bring you to a page describing the main classes, how they are called, and any other specific info you might need to modify the analysis. 

1. --option **[vars](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-vars)**
2. --option **[train](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-train)**
3. --option **[app](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-app)**
4. --option **[response](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-response)**
5. --option **[sig](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-sig)**
6. --option **[stack](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-stack)**
7. --option **[eff](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-eff)**
8. --option **[recomc](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-recomc)**
9. --option **[datmc](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-datamc)**
10. --option **[precalc](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-precalc)**

### The input XML configuration file (--xml or -x)

## A simple example program: deltarad_example.cxx
