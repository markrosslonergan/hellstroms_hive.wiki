This option performs the actual training of the BDT based on the variables in `/src/variable_list.cxx` and samples defined in the `deltarad.cxx`. The details of the BDT training parameters as fed into TMVA are defined in the .xml file that is loaded at run time. Here is an example:  

![](https://i.imgur.com/x53XNXY.png)

A more detailed meaning of the parameters can be found in the TMVA documentation [Here](http://tmva.sourceforge.net/docu/TMVAUsersGuide.pdf).

training can be performed by either
`./deltarad -x default.xml -o train --cosmic`  
`./deltarad -x default.xml -o train --bnb`  

This will produce a folder containing resulting BDT weights as well as a `cosmic_TAG_training.root` root file containing an overview of the training results and input. It can be explored using a TMVA viewer with the following command: 

`TMVA::TMVAGui("cosmic_TAG_training.root")`  
