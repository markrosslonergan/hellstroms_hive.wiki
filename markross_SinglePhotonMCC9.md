## Getting Setup to Run the Better-Than-Ever Single Photon MCC9 Code
For each product you will have to checkout the correct tag followed by the branch. See "Required Products" below for the versions. Full instructions on setting up a new repo begin in "Starting From Scratch".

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
larana: master
lardataobj: feature/markross_PID_plus_SinglePhoton
```
## Starting From Scratch
```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_01 -qe17:prof
```
find a nice new clean directory and do
```mrb newDev```
This will create a build directory `build_slf6.x86_64`, a local products directory `local_products_XXX` and a source directory `srcs`.

`srcs` is where we pull down source files so lets move in here and grab the necessary files.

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

