
at tag `UBOONE_CODE_SUITE_V08_00_00_01`
```
ubana: feature/markross_SinglePhotonMCC9
ubreco: feature/markross_SinglePhotonShowerReco
```
at tag `LARSOFT_SUITE_V08_00_00_01`
```
lardata: feature/wketchum_OverlayG4RefCorrection
lardataalg: feature/wketchum_OverlayG4RefCorrection
larana: master
lardataobj: feature/markross_PID_plus_SinglePhoton
```
## Starting from scratch
```
source /grid/fermiapp/products/uboone/setup_uboone.sh 
setup ninja v1_8_2
setup uboonecode v08_00_00_01 -qe17:prof
```


If brand new development area this can be done with commands such as:
```
mrb gitCheckout -t UBOONE_SUITE_v08_00_00_01 ubreco
```
This will leave you in a deteched head state. You then jump onto the corresponding branch by:
```
cd ubreco
git remote update
git checkout -b feature/markross_SinglePhotonShowerReco origin/feature/markross_SinglePhotonShowerReco
```

if your having issues you can make sure you can see the right branch with:
```
git remote show origin | grep "markross"
```
for example