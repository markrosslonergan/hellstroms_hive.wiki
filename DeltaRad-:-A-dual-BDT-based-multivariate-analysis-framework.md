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

Now that we have a concept of the "flow" of the analysis we need to define what we mean by a given "sample" or "dataset". This introduces the concept of the `bdt_file`

## bdt_file: The core working class of DeltaRad
The `bdt_file` class is one of the core classes of deltarad that we will be working with. It represents a single sample or group of Monte Carlo or Data. Examples of this would be the "NC Delta Radiative decay" signal sample or the "5e19" data set. In consists of one header [`/inc/bdt_file.h`](https://github.com/markrosslonergan/hellstroms_hive/blob/master/deltaRad/inc/bdt_file.h) and one source file [`/src/bdt_file.cxx`](https://github.com/markrosslonergan/hellstroms_hive/blob/master/deltaRad/src/bdt_file.cxx). 

We can look into the constructor of a `bdt_file` class to learn more about how it works. 

`bdt_file::bdt_file(std::string directory, std::string filename, std::string tag, std::string options, std::string rootdir, int color, bdt_flow flow)`  

This means that we have a root file called "filename", located in the directory "directory". If the root file contains many samples in different folders, then the internal folder structure can be defined in the 5th argument "rootdir" (although we dont often use this). The 3rd argument "tag" is a unique identifier chosen by you, used for bookkeeping and saving files (e.g BNBCosmics, BNBPure, IntimeCosmics ..etc..) Its important that is isn't changed during an analysis. The next argument is for plotting options in root (e.g if you want it to be filled or line plots whenever it is plotted). The second last argument is for the color to be used whenever this sample is plotted in any of the many plotting routines later. The final argument is very important, it defines what `bdt_flow` this file should follow. This way if we ask for all the events in this bdt_file at stage (3), it knows what cuts to place. Each bdt_file needs to have this bdt_flow assigned to it. 

### Pre-calculating friend trees (bdt_precalc)
This is not something most people should need, as I have prececomputed all necessary files, however, I will fill this out soon for anyone who needs to precalculate their own files.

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
