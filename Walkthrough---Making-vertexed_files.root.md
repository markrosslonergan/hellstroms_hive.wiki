If you don't have a `FillLightEvent.root` file on hand, learn how to make one 
[HERE](https://github.com/markrosslonergan/hellstroms_hive/wiki/Walkthrough---Making-FillLightFiles.root)

This document will go though whats needed to go from this `FillLightEvent.root` file and perform vertexing, resulting in a `vertexed.root` file



## RunVertexReconstruction 

```
./RunVertexReconstruction -i <input_fillightfile.root> -o <output directory> -f <flash_type>
```
where `<flash_type>` can be  `Data`, `MC`, `Overlay`, `BNBext`


so for example
```
./RunVertexReconstruction -i /pnfs/uboone/persistent/users/markross/single_photon_persistent_data/fill_light_files/bnbcosmic/6308771_52/FillLightEvent.root -o ./ -f MC
```

So thats how you run over a single file. Say now you want to run over lots of files.. Well here is a very simple script 

```/pnfs/uboone/persistent/users/markross/xml_examples/run_all_vertex.sh```

```
./run_all_vertex.sh filesana.list
```