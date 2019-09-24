NOTE! This is most likely obsolete, try here instead
[https://github.com/markrosslonergan/hellstroms_hive/wiki/SinglePhoton_Analyzer_Module](https://github.com/markrosslonergan/hellstroms_hive/wiki/SinglePhoton_Analyzer_Module)

## Getting Setup to Run the Better-Than-Ever Single Photon MCC9 Code
For each product you will have to checkout the correct tag followed by the branch. See "Required Products" below for the versions. Full instructions on setting up a new repo begin in "Starting From Scratch". If you've already completed the instructions in that step, the next time you want to run the code you can setup the environment again following "Quick Start".

## Required Products
At tag `UBOONE_SUITE_V08_00_00_01`
```
ubana: feature/markross_SinglePhotonMCC9
ubreco: feature/markross_SinglePhotonShowerReco
```
At tag `LARSOFT_SUITE_V08_00_00_01`
```
lardata: feature/wketchum_OverlayG4RefCorrection
lardataalg: feature/wketchum_OverlayG4RefCorrection
larana: feature/markross_SinglePhotonTestLarana
lardataobj: feature/markross_PID_plus_SinglePhoton
```
## Starting From Scratch
First setup uboonecode:

```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_01 -qe17:prof
```
In your app directory (```uboone/app/users/$USER```), make an empty directory (for legacy reasons it's recommended that your directory name reference pizza) and create a new development area with the following:
```
mkdir <totally awesome MCC9 Single Photon repo name>
cd <totally awesome MCC9 Single Photon repo name>
mrb newDev
```
This will create a build directory `build_slf6.x86_64`, a local products directory `local_products_XXX` and a source directory `srcs` inside the directory you just made. 

`srcs` is where we pull down source files so lets move in here and grab the necessary files:

```cd srcs```

We then do the following (from inside srcs) for each of the above larsoft and uboonecode products we need. For this example I will use `ubreco`.
```
mrb gitCheckout -t UBOONE_SUITE_v08_00_00_01 ubreco
```
This will (probably) leave you in a deteched head state. You then jump onto the corresponding branch by:
```
cd ubreco
git remote update
git checkout -b feature/markross_SinglePhotonShowerReco origin/feature/markross_SinglePhotonShowerReco
```

If you're having issues you can make sure you can see the right branch with:
```
git remote show origin | grep "markross"
```
for example, and check to see if the branch you want is there.

Once you've done this for all of the required products, you can jump to ```$MRB_BUILDDIR``` to build all the code you just grabbed. It's recommended you do this on the build machine.

```
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j16 --generator=ninja
```
IMPORTANT!: If you aren't on the build machine and you choose to include the ```-j``` flag to specify the number of cores, the maximum you can choose is ```-j4``` . If you exceed this you will by default be running on one.

(You may see a version conflict with larsim when you run ``` mrbsetenv``` but if you resolve this with ```mrb uv``` it should then build.)

## Quick Start
If you've already done all of the above steps, the next time you want to set up this environment just do the following:
```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_01 -qe17:prof
cd <totally awesome MCC9 Single Photon repo name>
source localProducts_larsoft_v08_00_00_e17_prof/setup
mrbslp
```
If you've made changes and want to recompile:
```
cd $MRB_BUILDDIR
ninja install
```

## A Handy Setup Script ##
You can also copy and source the following setup script, provided that you're on the build machine (not GPVM):
```
/nashome/a/amogan/single_photon_pizza.sh
```

which will do all of this for you automatically! On the off chance this script ever gets renamed/deleted, here's the complete text:
```
#!/bin/sh
# MAKE SURE YOU'RE ON THE BUILD MACHINE K THX BYE

# Initialization 
source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
setup uboonecode v08_00_00_01 -q e17:prof
setup ninja v1_8_2
mkdir /uboone/app/users/$USER/single_photon_pizza/
cd /uboone/app/users/$USER/single_photon_pizza/
mrb newDev
source /uboone/app/users/$USER/single_photon_pizza/localProducts_larsoft_v08_00_00_e17_prof/setup
cd srcs

# Checkout necessary repositories and feature branches
mrb gitCheckout -t UBOONE_SUITE_v08_00_00_01 ubreco
cd ubreco
git remote update
git checkout -b feature/markross_SinglePhotonShowerReco origin/feature/markross_SinglePhotonShowerReco
cd ..

mrb gitCheckout -t UBOONE_SUITE_v08_00_00_01 ubana
cd ubana
git remote update
git checkout -b feature/markross_SinglePhotonMCC9 origin/feature/markross_SinglePhotonMCC9
cd ..

mrb gitCheckout -t LARSOFT_SUITE_v08_00_00_01 lardata
cd lardata
git remote update
git checkout -b feature/wketchum_OverlayG4RefCorrection origin/feature/wketchum_OverlayG4RefCorrection
cd ..

mrb gitCheckout -t LARSOFT_SUITE_v08_00_00_01 lardataalg
cd lardataalg
git remote update
git checkout -b feature/wketchum_OverlayG4RefCorrection origin/feature/wketchum_OverlayG4RefCorrection
cd ..

mrb gitCheckout -t LARSOFT_SUITE_v08_00_00_01 larana
cd larana
git remote update
git checkout -b feature/markross_SinglePhotonTestLarana origin/feature/markross_SinglePhotonTestLarana
cd ..

mrb gitCheckout -t LARSOFT_SUITE_v08_00_00_01 lardataobj
cd lardataobj
git remote update
git checkout -b feature/markross_PID_plus_SinglePhoton origin/feature/markross_PID_plus_SinglePhoton
cd ..

# Build. Again, BE ON THE BUILD MACHINE, NOT GPVM
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j16 --generator ninja
mrbslp
cd /uboone/app/users/$USER/single_photon_pizza
```

