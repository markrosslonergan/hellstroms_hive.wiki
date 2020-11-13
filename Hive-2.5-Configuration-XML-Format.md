This page will explain the format of the xmls.

An XML file defines the topological cuts, pre-selection cuts, the BDT training configuration (variables, training signal/background files, training definition cuts, XGBoost parameters), and plotting parameters.

# Components Defined in the XML
## Topological Cuts
The `tag`, `name`, topological definition cuts `def`, and the BDT cut values `bdtcut` are all defined in the `<topology />`. Here is an example for a 1 track + 1 shower topology: 

```<topology tag="1g1pExample2020" name ="1#gamma1p" def = "reco_vertex_size==1 &amp;&amp; reco_asso_showers==1  &amp;&amp; reco_asso_tracks==1" bdtcut = "(0.901,0.863)" />```

The `tag` is a string which corresponds to a specific training. Different topologies should have unique tags, and different trainings of the same topology should also have unique tags. The output files will also have this tag in the file name as an identifier.

The `name` is also a string that will appear on the body of the output plots to identify the topology.

The `def` is the cut which is applied to all events for the topological definition. Typically this includes a cut on the number of tracks and showers, but it can also include any of the variables defined in the vertexed root files.

The `bdtcut` lists the BDT cut values sequentially, which should be in the range [0.0,1.0]. In the example above there are two BDTs, for the first the cut is `0.901` and for the second the cut is `0.863`. The ordering of the BDTs is set by the order in which they are listed in the XML. For first two stages, topological and precuts (0 and 1 respectively), the values of the BDT cuts are not important since the BDT scores are not used for these stages.

## BDT Files to Plot
### MC BDT Files
### Data BDT Files
## Pre-Selection Cuts
## BDT Training Files
## BDT Configuration
## BDT Training Variables

Each variable is defined in a `<var />` which can be set to either training or spectator (plotting only). Here is an example training variable:

`<var def = "reco_shower_nuscore[0]" binning = "(18, 0, 1)" unit = "Neutrino Slice Score" type = "d" training="01"/>`

The `def` is a string which defines the variable in terms of variables in the vertexed file.

The `binning` is a string in the root TH1 format for binning, i.e. (# bins, min x, max x).

The `unit` is the x-axis label and will also be in the filename of the output file.

The `type` is the data type i.e. "d" corresponds to double, "i" corresponds to int.

The `training` option signals which if any of the BDTs use this variable as a training variable. In this example it is set to `01`, indicating that the first two BDTs (b = 0 and b = 1) use this variable for training. `training  = "0"` or `training = "1"` could be used to set this as a training variable for only one of the BDTs. `training = ""` means that the variable is not trained on by any BDT.

One optional addition is `logplot`: `logplot = "true"` sets the y-axis to log scale.

Another optional addition is `group`. This can be used for plotting a specific variable or group of variables. For example, you can add `group = "7"` to one or more variables and then plot only these variables with the `stack` or `datamc` options with the `-g` flag, i.e. `hive -o datamc -s <stage> -g7 --xml <XML>`.

**It is very important to know that when you run `-o app` the order of the training variables must be identical to the order they were when `-o train` was run.** For this reason it's recommended to have a separate training and plotting xml.

# XML Formatting Tips
There are a few characters for strings that need special formatting for xmls:
* `&&` -> `&amp;&amp;`
* `>` -> `&gt;`
* `<` -> `&lt;`

You can also use LaTeX formatting for text by replacing `\`with `#`. For example `\nu_{\mu}` can be written using `#nu_{#mu}`.

# Troubleshooting Common Problems
