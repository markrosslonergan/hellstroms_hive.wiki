If you don't have a `FillLightEvent.root` file on hand, learn how to make one 
[HERE](https://github.com/markrosslonergan/hellstroms_hive/wiki/Walkthrough---Making-FillLightFiles.root)

This document will go though whats needed to go from this `FillLightEvent.root` file and perform vertexing, resulting in a `vertexed.root` file



## RunVertexReconstruction - single file

```
./RunVertexReconstruction -i <input_fillightfile.root> -o <output directory> -f <flash_type>
```
where `<flash_type>` can be  `Data`, `MC`, `Overlay`, `BNBext`


so for example
```
./RunVertexReconstruction -i /pnfs/uboone/persistent/users/markross/single_photon_persistent_data/fill_light_files/bnbcosmic/6308771_52/FillLightEvent.root -o ./ -f MC
```
The output should be in the correct directory and with the correct name, based off the input FillLightFile folder.

## RunVertexReconstruction - multiple files (e.g from project.py)

So thats how you run over a single file. Say now you want to run over lots of files.. Well here is a very simple script 

```
/pnfs/uboone/persistent/users/markross/xml_examples/run_all_vertex.sh
```
This takes as an imput the filesana.list produced in your BOOK directory when you run --checkana. Copy this to your location where your RunVertexReconstruction is and modify it to set the output where you want and what flash timing you want (this step important!!). The fileana.list can be found

```
./run_all_vertex.sh filesana.list
```

If the fileana.list is very long, you might want to split it up (e.g by lines of 100)
```
split -l 100 fileana.list fileana.list.a
```
you can then run each one separately in a different GPVM. The final bunch of vertexed_files.root can then be combined together via the standard root `hadd` command:
```
hadd output_vertexed.root RunVertexReconstruction_*root
```