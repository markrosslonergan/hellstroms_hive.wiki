Tree level
* vertex_tree
     * The primary event-level TTree containing all info about reconstructed tracks/showers.
* run_subrun_tree
     * A list f all sub-runs with associated POT. 
* true_eventweight_tree
     * contains the standard uboone "eventweight" class structure of `std::map<std::string, std::vector<double>> ` for all simulated reweighable systematics (e.g flux/xs) that was processed.
* eventweight_tree
     * Despite the name does NOT save the  "eventweight" class as mentioned above, instead it contains all MCFlux and GTruth information required to **rebuild** the artroot structures and run reweighting on a vertexed file. Not used as much, but the GTruth info saved is often very useful.
* geant4_tree
     * Contains information from the Geant4 simulation stage. Note, this is often MANY particles and so is not saved by default in many vertexed files
* pot_tree
     * **Depreciated**, not in use anymore 

# **vertex_tree**
