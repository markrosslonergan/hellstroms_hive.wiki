Start with a samweb definition, for example the NC delta radiative with corsika overlays 
```
prodgenie_common_cosmic_uboone_NCDeltaRadFiltered_mcc8.7_reco2
```
For a full list see the GoogleSheets [HERE](https://docs.google.com/spreadsheets/d/1u69kFGD4_jMR3IBPpk1vy6xjTmKVBGCm9YlZa1sddk0/edit#gid=1377203112)

We need to turn these artroot files into a FillLightFile format. This is done via a .fcl file. The most up to date version is on the uboonecode feature branch `feature/markross_deltaRadLEE`. To run on a single file its as simple as (with a test file)
```
lar -c FillLightEventMC.fcl -s /pnfs/uboone/mc/uboone/reconstructed/prod_v06_26_07/prodgenie_common_cosmic_uboone_NCDeltaRadFiltered_reco/reco/prodgenie_common_cosmic_uboone_NCDeltaRadFiltered_753_20180222T020409_gen2_126b199a-a5e7-4b36-b9bb-16fc0f26563c_20180222T213840_reco1_20180222T221241_reco2.root
```
The output of this is a single root file, `FillLightEvent.root`. 

Note that there is different .fcl for different types of files
* FillLightEventMC.fcl
* FillLightEventData.fcl
* FillLightEventMCIntime.fcl

## Latest Tar'd up version for use with project.py
Latest tar'd up local products (for uboonecode v06_26_01_22) can be found at:
```
/pnfs/uboone/persistent/users/markross/tars/tar_markross_deltarad_v1.0.tar
```

## Example .xml file for use with project.py
You can find a simple 1-job test run at  
```
/pnfs/uboone/persistent/users/markross/xml_examples/ncdeltaradcosmic_v4.0_fresh.xml
```
**Remember to change the user-id at the start!!**
