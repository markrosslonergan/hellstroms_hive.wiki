# Current variables
Remember that vertex_tree has one entry per _vertex_ and not per _event_ . Thus there can be multiple vertices per event (i.e have same run_number, subrun_number and event_number). These vertices are all candidate nu vertices.

The FillVertexTree uses pandoraNu output (after pandoraCosmics), specifically pandoraNu tagged tracks and showers (which have already been associated with a pandora neutrino interaction). 

*  run_number      (int) 
*  subrun_number   (int)
*  event_number    (int)
*  tracknumber     (int) 
    * total number of reco track objects (in whole event, not just associated to any vertex)
*  showernumber    (int) 
    * same as above but for reco showers
*  passed_swtrigger (int) 
    * whether the whole event has passed the software trigger 
*  totalpe_sum     (double) 
    * total number of Photo Electrons over all flashes during the beam window of the event (23us)
*  totalpe_ibg_sum (double)
    *  total number of PE in the beam gate (over all flashes in the beam gate, which should be 1.6us in total for BNB, but start/end boundaries could vary [see https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Ana_checklist] )
*  totalpe_bbg_sum (double)
    * total number of PE before the beam gate inside the beam window, nominally 0-3.2us or whatever the beam gate offset is [3.2us]. It should be defined according to https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Ana_checklist 
Note about event structure: 
<------ 4.8ms----||------------------> TPC info
<  - -      -  --||23us----  -   -   > PMT info

*  reco_nuvertx    (double)
    * Reconstructed vertex position in X [cm] ; note: only one vertex per entry in the tree
*  reco_nuverty    (double)
    * Reconstructed vertex position in Y [cm] ; note: only one vertex per entry in the tree
*  reco_nuvertz    (double)
    * Reconstructed vertex position in Z [cm] ; note: only one vertex per entry in the tree
*  reco_nu_vtx_dist_to_closest_tpc_wall (double)
    * Distance from reconstructed vertex to closest TPC wall [cm]
*  reco_nu_vtx_fid_contained (int)
    * Is the neutrino vertex contained in fiducial volume (10cm inward from each TPC side, where side boundaries are defined by <geo::Geometry>()->DetHalfHeight()=116.5cm, <geo::Geometry>()->DetHalfWidth()=128.2cm, <geo::Geometry>()->DetHalfLength()=1037.cm) (**Note this is not necessarily what we use in analysis**)
*  reco_asso_tracks (int)
    * Number of reconstructed tracks that are associated to this vertex
*  reco_asso_showers (int)
    * Number of reconstructed showers that are associated to this vertex
*  longest_asso_track_index (int)
    * The index of the longest associated track associated with this vertex; this is an array index for array variables below
*  reco_track_displacement[track_index] (double)
    * reco_track_displacement is an array of length reco_asso_tracks. Each entry in the array is defined as the length of a straight line connecting reconstructed track start point to reconstructed track end point (cm) for a given track_index
*  reco_track_energy[track_index] (double)
    * reco_track_energy is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed energy for a given track_index. From hits from the plane that has the most hits. (Obsolete.)
*  reco_track_energy_new_legacy[track_index] (double)
    * reco_track_energy_new_legacy is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed energy for a given track_index. From hits from the plane that has the most hits. (Mark's most recent implementation.)
*  reco_track_is_flipped[track_index] (int)
    * xxxxxx what is this??????
*  reco_track_startx[track_index] (double)
    * reco_track_startx is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed start point x (cm) for a given track_index
*  reco_track_starty[track_index] (double)
    * reco_track_starty is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed start point y (cm) for a given track_index
*  reco_track_startz[track_index] (double)
    * reco_track_startz is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed start point z (cm) for a given track_index
*  reco_track_endx[track_index] (double)
    * reco_track_endx is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed end point x (cm) for a given track_index
*  reco_track_endy[track_index] (double)
    * reco_track_endy is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed end point y (cm) for a given track_index
*  reco_track_endz[track_index] (double)
    * reco_track_endz is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed end point z (cm) for a given track_index
*  reco_track_dirx[track_index] (double)
    * reco_track_dirx is an array of length reco_asso_tracks. Each entry in the array is defined as the x-component of the vector connecting the track reco start point and track reco endpoint (with direction from start to end), normalized by the vector magnitude, for a given track_index. 
*  reco_track_diry[track_index] (double)
    * reco_track_diry is an array of length reco_asso_tracks. Each entry in the array is defined as the  y-component of the vector connecting the track reco start point and track reco endpoint (with direction from start to end), for a given track_index
*  reco_track_dirz[track_index] (double)
    * reco_track_dirz is an array of length reco_asso_tracks. Each entry in the array is defined as the z-component of the vector connecting the track reco start point and track reco endpoint (with direction from start to end), for a given track_index
*  reco_track_vertdirx[track_index] (double)
    * This is recob::track VertexDirection().X()
*  reco_track_vertdirz[track_index] (double)
    * This is recob::track VertexDirection().Y()
*  reco_track_vertdiry[track_index] (double)
    * This is recob::track VertexDirection().Z()
*  reco_track_thetayx[track_index] (double)
    * reco_track_thetayx is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed angle between the track and the 2D x-y plane, for a given track_index
*  reco_track_thetaxz[track_index] (double)
    * reco_track_thetaxz is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed angle between the track and the 2D x-z plane, for a given track_index
*  reco_track_thetayz[track_index] (double)
    * reco_track_thetayz is an array of length reco_asso_tracks. Each entry in the array is defined as the reconstructed angle between the track and the 2D y-z plane, for a given track_index
*  reco_track_calo_dEdx (vector<vector<double>>*)
    * reco_track_calo_dEdx is a vector of vectors. For each reco associated track (outer vector), we have a vector of dE/dx at each 3D spacepoint along the track [MeV/cm]
*  reco_track_calo_dEdxnew (vector<vector<double>>*)
    * Same as above but with newer calo 
*  reco_track_calo_resrange (vector<vector<double>>*)
    * reco_track_calo_resrange is a vector of vectors. For each reco associated track (outer vector), we have a vector of residual range at each 3D spacepoint along the track [cm]. **How is residual range at each 3D spacepoint calculated???? xxxxx**
*  reco_track_X    (vector<vector<double>>*)
    * for each reco associated track (outer vector) , a vector of 3D spacepoint locations in X direction [cm] for all spacepoints belonging to the track
*  reco_track_Y    (vector<vector<double>>*)
    * for each reco associated track (outer vector) , a vector of 3D spacepoint locations in Y direction [cm] for all spacepoints belonging to the track
*  reco_track_Z    (vector<vector<double>>*)
    * for each reco associated track (outer vector) , a vector of 3D spacepoint locations in Z direction [cm] for all spacepoints belonging to the track
*  reco_track_energy_new (vector<vector<double>>*)
    * for each reco associated track (outer vector) , a vector of energy from collected charge at each 3D spacepoint, via calorimetry product [MeV] CHECK THIS!! xxxxxx
*  reco_track_energy_from_dEdx (vector<vector<double>>*)
    * for each reco associated track (outer vector) , a vector of energy from summing dEdx at each 3D spacepoint [MeV] CHECK THIS!! xxxxxx
*  all_reco_tracks_dist_from_vertex (vector<double>*)
   * all_reco_tracks_dist_from_vertex is a vector of length tracknumber (the number of reco tracks in the event). Each entry in the vector is defined as the reconstructed distance between the reco track start point and the given vertex of the this vertex_tree entry, for a given track in the whole event [cm]
*  all_reco_showers_dist_from_vertex  (vector<double>*)
   * all_reco_showers_dist_from_vertex is a vector of length showernumber (the number of reco showers in the event). Each entry in the vector is defined as the reconstructed distance between the reco shower start point and the given vertex of the this vertex_tree entry, for a given shower in the whole event [cm]
*  all_reco_tracks_bp_dist_from_vertex  (vector<double>*)
   * this is a vector of length tracknumber (the number of reco tracks in the event). Each entry in the vector is defined as the backward projected distance between the reco track and the given vertex of the this vertex_tree entry, for a given track in the whole event [cm] CHECK THIS WITH MARK!!! xxxxxx
*  all_reco_showers_bp_dist_from_vertex  (vector<double>*)
   * this is a vector of length showernumber (the number of reco showers in the event). Each entry in the vector is defined as the backward projected distance between the reco shower and the given vertex of the this vertex_tree entry, for a given shower in the whole event [cm] CHECK THIS WITH MARK!!! xxxxxx Is it impact parameter?? or with respect to point of closest approach???? 


------covered thru here--------
*  closest_asso_shower_dist_to_flashzcenter (double)
   *
*  most_energetic_shower_index = 0
   *
*  second_most_energetic_shower_index = 0
   *
*  shortest_asso_shower_to_vert_dist = 0
   *
*  summed_associated_helper_shower_energy = 0
   *
*  nu_pdg          = 0
   *
*  nu_energy       = 0
   *
*  lep_pdg         = 0
   *
*  lep_energy      = 0
   *
*  ccnc            = 0
   *
*  mode            = 0
   *
*  interaction_type = 0
   *
*  exiting_photon_number = 0
   *
*  exiting_proton_number = 0
*  exiting_neutron_number = 0
*  exiting_electron_number = 0
*  exiting_antielectron_number = 0
*  exiting_muon_number = 0
*  exiting_antimuon_number = 0
*  exiting_piplus_number = 0
*  exiting_piminus_number = 0
*  exiting_pi0_number = 0
*  total_exiting_particles = 0
*  exiting_particle_vector = NULL
*  is_single_photon = 0
*  is_delta_rad    = 0
*  delta_true_pdg  = 0
*  delta_true_energy = 0
*  delta_photon_energy = 0
*  delta_proton_energy = 0
*  delta_mcshower_true_pdg = 0
*  delta_mcshower_true_energy = 0
*  delta_mcshower_detprofile_energy = 0
*  delta_mctrack_true_pdg = 0
*  delta_mctrack_true_energy = 0
*  delta_mctrack_true_length = 0
*  pi0_class_number = 0
*  mctracknumber   = 0
*  mcshowernumber  = 0
*  true_nuvertx    = 0
*  true_nuverty    = 0
*  true_nuvertz    = 0
*  true_nu_E       = 0
*  reco_true_nuvert_dist = 0
*  reco_true_nuvert_distx = 0
*  reco_true_nuvert_disty = 0
*  reco_true_nuvert_distz = 0
*  true_nu_vtx_tpc_contained = 0
*  true_nu_vtx_fid_contained = 0
*  true_track_matching_ratio (double)
    * The ratio of charge of the most contributing mcobject and the total charge associated with the reco object
*  true_track_index = NULL
*  true_track_matched_to (int)
    * Tells you the type of true object the reco shower was matched to(  1 mcshower, 2 mctrack, 3 mcparticle)
*  true_track_pdg  = NULL
*  true_track_parent_pdg = NULL
*  true_track_ancestor_pdg = NULL
*  true_track_origin = NULL
*  true_track_startx = NULL
*  true_track_starty = NULL
*  true_track_startz = NULL
*  true_track_endx = NULL
*  true_track_endy = NULL
*  true_track_endz = NULL
*  track_matched_to_ncdeltarad_photon = NULL
*  track_matched_to_ncdeltarad_proton = NULL
*  true_track_energy = NULL
*  true_shower_matching_ratio = NULL
*  true_shower_index = NULL
*  true_shower_matched_to = NULL
*  true_shower_pdg = NULL
*  true_shower_parent_pdg = NULL
*  true_shower_ancestor_pdg = NULL
*  true_shower_origin = NULL
*  true_shower_startx = NULL
*  true_shower_starty = NULL
*  true_shower_startz = NULL
*  true_shower_endx = NULL
*  true_shower_endy = NULL
*  true_shower_endz = NULL
*  shower_matched_to_ncdeltarad_photon = NULL
*  shower_matched_to_ncdeltarad_proton = NULL
*  true_shower_energy = NULL
*  true_shower_detprofile_energy = NULL

# Suggestions/What people want/need!
Please put down any info you would like to be contained here!