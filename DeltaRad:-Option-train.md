This option performs the actual training of the BDT based on the variables in `/src/variable_list.cxx` and samples defined in the `deltarad.cxx`. The details of the BDT training parameters as fed into TMVA are defined in the .xml file that is loaded at run time. Here is an example:  

![](https://i.imgur.com/x53XNXY.png)

A more detailed meaning of the parameters can be found in the TMVA documentation [Here](http://tmva.sourceforge.net/docu/TMVAUsersGuide.pdf).

training can be performed by either
`./deltarad -x default.xml -o train --cosmic`  
`./deltarad -x default.xml -o train --bnb`  

This will produce a folder containing resulting BDT weights as well as a `cosmic_TAG_training.root` root file containing an overview of the training results and input. It can be explored using a TMVA viewer with the following command: 

`TMVA::TMVAGui("cosmic_TAG_training.root")`  

After training (and investigating to make sure there is no overtraining) the next step is to apply the BDT to all the files that you want to, [app stage](https://github.com/markrosslonergan/hellstroms_hive/wiki/DeltaRad:-Option-app)

## Overtraining: Important step.
Overtraining is a issue one must be careful with when training BDTs. Depending on the number of events in your training sample, the correct number of trees in the forest (as defined in the xml) will vary. There is not a strict formula for choosing this a priori and one must test for each analysis (a good rule of thumb is start smaller and increase). TMVA::TMVAGui gives some tools for checking if you are overtraining. You can directly compare the "test" and "training" samples response to the BDT. If the training sample  has markedly better performance then you are overtraining the BDT on the specific details of the sample (I recommend you stick the plot into LogY axis before deciding if the samples agree as we do cut hard on the tails of these distributions). These can be viewed by looking at option (4b) in the TMVA::TMVAGui() **4b Classifier Output Distributions , test and training sample overlayed** 

This agreement is summerized in the [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) test numbers that are overlayed on the overtraining plots, it should be nonzero closer to 1 if the samples both look like draws from the same underlying distribution:
 
### This is an example of a good, well trained BDT  

![Good Training](https://i.imgur.com/E0GQ4F4.png)  

### This is an example of an overtrained BDT  

Note how the training sample provides better rejection, the BDT has learned specifics of the exact MC events in the training sample rather than the general aspects:
![Bad Training](https://i.imgur.com/2YMGUwx.png)
