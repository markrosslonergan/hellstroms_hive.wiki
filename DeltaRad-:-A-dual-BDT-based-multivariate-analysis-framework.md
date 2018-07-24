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
