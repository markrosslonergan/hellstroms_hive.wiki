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

## Running the Single Photon MCC9.1 Analyzer Code
Once setup there is a variety of `.fcl`s available. Most likely your workflow will be 
```
Artroot file -> Singlephoton_analyzer -> Simple vertexed_root file -> Hive2.0
```
The primary .fcl's are
```
run_SinglePhoton_Overlay.fcl
run_SinglePhoton_BNBext.fcl
run_SinglePhoton_Data.fcl
run_SinglePhoton_Dirt.fcl
run_SinglePhoton_MC.fcl
```

Example usage:

```
lar -c run_SinglePhoton_Overlay.fcl -s /pnfs/uboone/overlay/uboone/reconstructed/prod_v08_00_00_15/prodgenie_bnb_nu_uboone_overlay_mcc9.1_beta/run1_reco2/BeamOffRun-2016_9_13_22_7_1-0007688-00023_20160914T061204_ext_unbiased_20160914T071443_merged_gen_20190427T191944_g4_detsim_mix_r1a_r1b_postdlmctruth_r1c_postwcct_postdlmc_20190621T222037_reco2.root  > Log
```

### Grid usage 
The analyzer needs access to a small root file (for proton length to energy conversion database) so make sure you have this line in your project.py xml:
```
<jobsub_start> --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -f /pnfs/uboone/resilient/users/markross/tars/proton_conversion.root -f /pnfs/uboone/resilient/user    s/markross/tars/MCC9_channel_list.txt </jobsub_start>
```
For an example project.py xml that works, see
```
/uboone/app/users/markrl/SinglePhotonMCC9_Mar2019/workingdir/MCC9.1/example_XML_mcc9.1/bnb_overlay_run1_v19.4.xml
```


