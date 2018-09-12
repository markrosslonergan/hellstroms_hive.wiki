# Current variables
*  run_number   (int) 
*  subrun_number   (int)
*  event_number    (int)
*  tracknumber     (int) 
    * total number of reco track objects (in whole event, not just associated)
*  showernumber    (int) 
    * same as above but for reco showers
*  passed_swtrigger (int) 
    * pass the software trigger 
*  totalpe_sum     (double) 
    * total number of Photo Electrons
*  totalpe_ibg_sum (double)
    *  total number of PE in the beam gate
*  totalpe_bbg_sum (double)
    * total number of PE outside of the beam gate
*  reco_nuvertx    (double)
    * Reconstructed neutrino vertex position in X [cm]
*  reco_nuverty   (double)
    * Reconstructed neutrino vertex position in Y [cm]
*  reco_nuvertz    (double)
    * Reconstructed neutrino vertex position in Z [cm]
*  reco_nu_vtx_dist_to_closest_tpc_wall (double)
    * Distance from reconstructed neutrino vertex to closest TPC wall [cm]
*  reco_nu_vtx_fid_contained (int)
    * Is the neutrino vertex contained in fiducial volume (10cm each side) (**Note this is not necessarily what we use in analysis**)
*  reco_asso_tracks (int)
    * Number of reconstructed tracks that are associated to this vertex
*  reco_asso_showers (int)
    * Number of reconstructed showers that are associated to this vertex
*  longest_asso_track_index (int)
    * The index of the longest associated track associated with this vertex
*  reco_track_calo_dEdx = NULL
*  reco_track_calo_dEdxnew = NULL
*  reco_track_calo_resrange = NULL
*  reco_track_X    = NULL
*  reco_track_Y    = NULL
*  reco_track_Z    = NULL
*  reco_track_energy_new = NULL
*  reco_track_energy_from_dEdx = NULL
*  all_reco_tracks_dist_from_vertex = NULL
*  all_reco_showers_dist_from_vertex = NULL
*  all_reco_tracks_bp_dist_from_vertex = NULL
*  all_reco_showers_bp_dist_from_vertex = NULL
*  closest_asso_shower_dist_to_flashzcenter = 0
*  most_energetic_shower_index = 0
*  second_most_energetic_shower_index = 0
*  shortest_asso_shower_to_vert_dist = 0
*  summed_associated_helper_shower_energy = 0
*  nu_pdg          = 0
*  nu_energy       = 0
*  lep_pdg         = 0
*  lep_energy      = 0
*  ccnc            = 0
*  mode            = 0
*  interaction_type = 0
*  exiting_photon_number = 0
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
    * Tells you the type of true object the reco shower was matched to( 0 mctrack, 1 mcparticle or 2 mcshower)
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