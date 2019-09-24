This is probably obsolete, try here instead: 


## Getting Setup to Single Photon MCC9.1 Analyzer Code
For each product you will have to checkout the correct tag followed by the branch. Full instructions on setting up a new repo begin in "Starting From Scratch". If you've already completed the instructions in that step, the next time you want to run the code you can setup the environment again following "Quick Start".

## Starting From Scratch
First setup uboonecode:

```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_19 -qe17:prof
```
In your app directory (```uboone/app/users/$USER```), make an empty directory (Named in some clever scheme) and create a new development area with the following:
```
mkdir <your folder name here>
cd <your folder name here>
mrb newDev
```
This will create a build directory `build_slf6.x86_64`, a local products directory `local_products_XXX` and a source directory `srcs` inside the directory you just made. 

`srcs` is where we pull down source files so lets move in here and grab the necessary files:

```cd srcs```

We then do the following (from inside srcs) for each of the required larsfot and uboonecode products we need. Currently this is only `ubana` but has been a larger list in the past. 
```
mrb gitCheckout -t UBOONE_SUITE_v08_00_00_19 ubana
```
This will (probably) leave you in a deteched head state. You then jump onto the corresponding branch by:
```
cd ubana
git remote update
git checkout -b feature/markross_SinglePhotonMCC9 origin/feature/markross_SinglePhotonMCC9
```
That commands says "make a local branch called feature/markross_SinglePhotonMCC9 which tracks the remote /origin/feature/markross_SinglePhotonMCC9"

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
If you've already done all of the above steps, the next time you want to set up this environment just do the following (most likely you can put this is a setup script for ease)
```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_19 -qe17:prof
cd <totally awesome MCC9 Single Photon repo name>
source localProducts_larsoft_v08_00_00_e17_prof/setup
mrbslp
```
If you've made changes and want to recompile:
```
cd $MRB_BUILDDIR
ninja install
```

