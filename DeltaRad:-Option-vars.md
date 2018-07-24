The option **vars** makes two plots (before and after precuts, i.e stage 0 and stage 1) for each variable in the analysis. These variables are laid out in the `/src/variable_list.cxx` and take the form of a `bdt_variable`. `bdt_variable` is a simple class used to keep track of everything we want to know about a variable. Details about the class can be found in the single header [`/inc/bdt_var.h`](https://github.com/markrosslonergan/hellstroms_hive/blob/master/deltaRad/inc/bdt_var.h). A variable is constructed by:  

`bdt_variable(std::string inname, std::string inbin, std::string inunit, bool istrack, std::string intype)`

which we can get the idea by looking at an example:  

`bdt_variable vertex_x("reco_nuvertx","(52,0,250)"," Reconstructed Vertex X pos [cm]",false,"d");`

The first argument is a string representing the exact variable you want to plot, as defined in the root TTree branchs. The form is the same as one would use in a TTree->Draw("reco_nuvertx"), so you can have simple maths functions of these branches. The second argument is the binning you want to use for plotting. **_Note that this is just for visual plotting! the BDT has access to the full range, if you want to restrict you must include this in a precut!_** . The third argument is a simple human-readable description (with units) that is used in plotting also. The forth argument is a boolean true/false as to whether the variable requires a track (this is mostly obsolete at this stage, will remove in future). The final argument just stores if its a double "d" or a integer "i" number that we are storing. 

Note, there must be a `var/` directory in the folder for this to work. TODO: make the folder automatically.  

If given no arguments:  

`./deltarad -x example.xml -o vars`    

It will run over both Cosmics and BNB BDT's for all variables (note can take a bit of time). You can specify one or the other by:

`./deltarad -x example.xml -o vars --cosmic`      
`./deltarad -x example.xml -o vars --bnb` 

If you only want to plot 1 variable, you can add --number or -n 2, to plot only the second of the variables as defined in variable_list.cxx. E.g 

`./deltarad -x example.xml -o vars --bnb -n 4`   

Will only plot the 4th variable of the BNB BDT. 

  



