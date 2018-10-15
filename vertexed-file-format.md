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
    * Is the reco vertex contained in fiducial volume (10cm inward from each TPC side, where side boundaries are defined by <geo::Geometry>()->DetHalfHeight()=116.5cm, <geo::Geometry>()->DetHalfWidth()=128.2cm, <geo::Geometry>()->DetHalfLength()=1037.cm) (**Note this is not necessarily what we use in analysis**)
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

*  closest_asso_shower_dist_to_flashzcenter (double) [cm]
    * Shortest Z-axis distance between an in-beam-gate reconstructed flash and a shower associated with this reco-vertex. Calculated by for each shower by finding the shower projection on the Z-axis from the shower start on the Z-axis to (reco_shower_startz) to reco_shower_startz + reco_shower_dirz*reco_shower_length, if the closest flash z-position is within these two points the distance = 0 else the distance is between flash z-position and closest of the two points. The shortest distance of all associated shower, reconstructed flash combinations is the value of closest_asso_shower_dist_to_flashzcenter.
*  most_energetic_shower_index (int)
   * The index of the most energetic shower associated with this vertex determined using reco_shower_helper_energy; this is a vector index for vector variables below
*  second_most_energetic_shower_index (int)
   * The index of the second most energetic shower associated with this vertex determined using reco_shower_helper_energy; this is an array index for array variables below
*  reco_shower_startx (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed start point x (cm) for a given shower_index
*  reco_shower_starty (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed start point y (cm) for a given shower_index
*  reco_shower_startz (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed start point z (cm) for a given shower_index
*  reco_shower_endx (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reco_shower_endx + reco_shower_endx*reco_shower_length for a given shower_index
*  reco_shower_endy (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reco_shower_endy + reco_shower_endy*reco_shower_length for a given shower_index
*  reco_shower_endz (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the reco_shower_endz + reco_shower_endz*reco_shower_length for a given shower_index
*  reco_shower_dist (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the distance 3-D between reco-vertex and shower start (0 when no tracks are associated with the reco-vertex, i.e. reco_asso_tracks == 0)
*  reco_shower_distx (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the x component of reco_shower_dist
*  reco_shower_disty (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the y component of reco_shower_dist
*  reco_shower_distz (vector<double>*) [cm]
   * a vector of length reco_asso_showers. Each entry in the vector is defined as the z component of reco_shower_dist
*  reco_shower_thetayx (vector<double>*)
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed angle between the shower and the 2D x-y plane, for a given shower_index
*  reco_shower_thetaxz (vector<double>*)
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed angle between the shower and the 2D x-z plane, for a given shower_index
*  reco_shower_thetayz (vector<double>*)
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed angle between the shower and the 2D y-z plane, for a given shower_index
*  reco_shower_opening_angle (vector<double>*)
    * recob::Shower OpenAngle()
*  reco_shower_length (vector<double>*)
    * recob::Shower Length()
*  reco_shower_dirx (vector<double>*)
    * recob::Shower Direction().X()
*  reco_shower_diry (vector<double>*)
    * recob::Shower Direction().Y()
*  reco_shower_dirz (vector<double>*)
    * recob::Shower Direction().Z()
*  reco_shower_helper_energy (vector<double>*) [GeV]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed energy for a given shower_index. From hits from the plane that has the most hits. (Obsolete.)
*  reco_shower_helpernew_energy (vector<double>*) [GeV]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the reconstructed energy for a given shower_index. From hits from the plane that has the most hits. (More up-to-date.)
*  reco_shower_bp_dist_to_tpc (vector<double>*) [cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the distance between the shower start and the point of intersection between the shower backwards-projection and the tpc wall it passes through.
*  reco_shower_dedx_plane0 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane0. (Obsolete.)
*  reco_shower_dedx_plane1 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane1. (Obsolete.)
*  reco_shower_dedx_plane2 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane2. (Obsolete.)
*  reco_shower_dedxnew_plane0 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane0. (More up-to-date.)
*  reco_shower_dedxnew_plane1 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane0. (More up-to-date.)
*  reco_shower_dedxnew_plane2 (vector<double>*) [MeV/cm]
    * a vector of length reco_asso_showers. Each entry in the vector is defined as the hit calculated shower dE/dx 
in a 4x2 cm^2 box surrounding the trunk of the shower on plane0. (More up-to-date.)
*  reco_shower_dist_to_closest_flashzcenter (vector<double>*) [cm]
    * a vector of length reco_asso_showers. Each entry in the vector is calculated using the same  method as closest_asso_shower_dist_to_flashzcenter but for each individual shower. The shortest of these is closest_asso_shower_dist_to_flashzcenter.
*  shortest_asso_shower_to_vert_dist (double) [cm]
    * the shortest of the reco_shower_dist for the showers associated to the reco-vertex
*  summed_associated_helper_shower_energy (double) [GeV]
    * sum of all reco_shower_helper_energy values for showers associated with the reco-vertex (Obsolete.)
*  nu_pdg (int)
    * pdg of true neutrino in interaction
*  nu_energy (double) [GeV]
    * energy of true neutrino in interaction
*  lep_pdg (int)
    * pdg of true particle resulting from neutrino interaction (lepton for CC, neutrino for NC)
*  lep_energy (double) [GeV]
    * energy of true particle resulting from neutrino interaction (lepton for CC, neutrino for NC)
*  ccnc (int)
    * true CC or NC interaction, CC == 0, NC == 1
*  mode
    * simb::MCNeutrino Mode()
*  interaction_type (int)
    * simb::MCNeutrino InteractionType()
*  exiting_photon_number (int)
    * number of photons exiting argon nucleus
*  exiting_proton_number (int)
    * number of protons exiting argon nucleus
*  exiting_neutron_number (int)
    * number of neutrons exiting argon nucleus
*  exiting_electron_number (int)
    * number of electrons exiting argon nucleus
*  exiting_antielectron_number (int)
    * number of antielectrons exiting argon nucleus
*  exiting_muon_number (int)
    * number of muons exiting argon nucleus
*  exiting_antimuon_number (int)
    * number of antimuons exiting argon nucleus
*  exiting_piplus_number (int)
    * number of pipluses exiting argon nucleus
*  exiting_piminus_number (int)
    * number of piminuses exiting argon nucleus
*  exiting_pi0_number (int)
    * number of pi0s exiting argon nucleus
*  total_exiting_particles (int)
    * sum of particles exiting argon nucleus
*  exiting_particle_vector (vector<int>*)0x2aa1620
    * pdg of each particle that exits the nucleus, size == total_exiting_particles
*  is_single_photon (int)
    * if(exiting_photon_number == 1) is_single_photon == 1 else == 0
*  is_delta_rad (int)
    * if true interaction was NC, and exiting particles are only one photon and any number of protons and neutrons == 1 else == 0
*  delta_true_pdg (int)
    * if is_delta_rad, delta_true_pdg == pdg of delta baryon else == 0
*  delta_true_energy (double) [GeV]
    * if is_delta_rad, delta_true_energy == energy of delta baryon else == -1
*  delta_photon_energy (double) [GeV]
    * if is_delta_rad, delta_photon_energy == energy of radiative photon else == -1
*  delta_proton_energy (double) [GeV]
    * if is_delta_rad and radiative nucleon is a proton, delta_proton_energy == energy of radiative proton else == -1
*  delta_mcshower_true_pdg (int)
    * if is_delta_rad and exiting photon is successfully matched to an mcshower, pdg of mcshower (should always be 22) else == 0
*  delta_mcshower_true_energy (double) [MeV]
    * if is_delta_rad and exiting photon is successfully matched to an mcshower, sim::MCShower Start().E() else == -1
*  delta_mcshower_detprofile_energy (double) [MeV]
    * if is_delta_rad and exiting photon is successfully matched to an mcshower, sim::MCShower Detprofile().E() else == -1
*  delta_mctrack_true_pdg (int)
    * if is_delta_rad and exiting proton is successfully matched to an mctrack, pdg of mctrack (should always be 2212) else == 0
*  delta_mctrack_true_energy (double) [MeV]
    * if is_delta_rad and exiting proton is successfully matched to an mctrack, sim::MCTrack Start().E() else == -1
*  delta_mctrack_true_length (double) [cm]
    * if is_delta_rad and exiting proton is successfully matched to an mctrack, distance between mctrack start and end
*  pi0_class_number (int)
    * ?
*  mctracknumber (int)
    * total number of mctracks in the event
*  mcshowernumber (int)
    * total number of mcshowers in the event
*  true_nuvertx (double) [cm]
    * True neutrino interaction vertex position x
*  true_nuverty (double) [cm]
    * True neutrino interaction vertex position y
*  true_nuvertz (double) [cm]
    * True neutrino interaction vertex position z
*  true_nu_E (double) [GeV]
    * True neutrino energy (same as nu_energy)
*  reco_true_nuvert_dist (double) [cm]
    * 3-D distance between true neutrino interaction vertex and reco-vertex
*  reco_true_nuvert_distx (double) [cm]
    * x component of reco_true_nuvert_dist
*  reco_true_nuvert_disty (double) [cm]
    * y component of reco_true_nuvert_dist
*  reco_true_nuvert_distz (double) [cm]
    * z component of reco_true_nuvert_dist
*  true_nu_vtx_tpc_contained (int)
    * is the true neutrino vertex contained in the TPC where side boundaries are defined by <geo::Geometry>()->DetHalfHeight()=116.5cm, <geo::Geometry>()->DetHalfWidth()=128.2cm, <geo::Geometry>()->DetHalfLength()=1037.cm)
*  true_nu_vtx_fid_contained (int)
    * is the true neutrino vertex contained in a 10 cm from TPC boundaries fiducial volume.

*  Note: the following true_track variables contain reco - truth matching from reco tracks to mcobjects. Each entry in a true_track vector corresponds to the same entry in the reco_track array (i.e. true_track_pdg of the longest associated track is  true_track_pdg[longest_asso_track_index]). Reco tracks are associated with mc objects by finding the mc object contributing the largest amount of charge to the reco object. Note that reco tracks can be matched to mctracks, mcshowers or mcparticles, the variables will be filled depending on what information is available. true_track variables will be filled using the information available from the matched mcobject. For mcparticles: only true_track_matching_ratio, true_track_index, true_track_matched_to and true_track_pdg are filled. If not match is found, all values are set to default.

*  true_track_matching_ratio (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the ratio of the largest charge-contributing mc object to the total charge associated with the reco track.
*  true_track_index (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the mc index of the mc object the reco track is matched to (essentially useless, ignore. This is NOT the index needed to access the true_track vectors)
*  true_track_matched_to (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the mc object the reco track is associated with: 0 == no match, 1 == mcshower, 2 == mctrack, 3 == mcparticle.
*  true_track_pdg (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the true pdg of the mcobject the reco track is associated with.
*  true_track_parent_pdg (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the true pdg of the parent of the mcobject the reco track is associated with.
*  true_track_ancestor_pdg (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the true pdg of the ancestor of the mcobject the reco track is associated with.
*  true_track_origin (vector<int>*)
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the ``origin'' of the mcobject, 1 for BNB 2 for cosmic. I.e did the track originate from GENIE induced BNB interactions or Corisika generator
*  true_track_startx (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the x-component of the true start of the mcobject.
*  true_track_starty (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the y-component of the true start of the mcobject.
*  true_track_startz (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the z-component of the true start of the mcobject.
*  true_track_endx (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the x-component of the true end of the mcobject.
*  true_track_endy (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the y-component of the true end of the mcobject.
*  true_track_endz (vector<double>*) [cm]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the z-component of the true end of the mcobject.
*  track_matched_to_ncdeltarad_photon (vector<int>*)
    * a vector of length reco_asso_tracks. For each entry in the vector: if reco track has been matched to the radiatively produced photon == 1 else == 0
*  track_matched_to_ncdeltarad_proton (vector<int>*)
    * a vector of length reco_asso_tracks. For each entry in the vector: if reco track has been matched to the radiatively produced proton == 1 else == 0
*  true_track_energy (vector<double>*) [MeV]
    * a vector of length reco_asso_tracks. Each entry in the vector is defined as the true energy of the mcobject the reco track is matched to.

*  Note: true_shower variables are the same as true_track variables but for reco_showers instead of reco_tracks. Vectors are of length reco_asso_showers. true_shower_detprofile_energy is a special case.

*  true_shower_matching_ratio (vector<double>*)
*  true_shower_index (vector<int>*)
*  true_shower_matched_to (vector<int>*)
*  true_shower_pdg (vector<int>*)
*  true_shower_parent_pdg (vector<int>*)
*  true_shower_ancestor_pdg (vector<int>*)
*  true_shower_origin (vector<int>*)
*  true_shower_startx (vector<double>*) [cm]
*  true_shower_starty (vector<double>*) [cm]
*  true_shower_startz (vector<double>*) [cm]
*  true_shower_endx (vector<double>*) [cm]
*  true_shower_endy (vector<double>*) [cm]
*  true_shower_endz (vector<double>*) [cm]
*  shower_matched_to_ncdeltarad_photon (vector<int>*)
*  shower_matched_to_ncdeltarad_proton (vector<int>*)
*  true_shower_energy (vector<double>*) [MeV]
*  true_shower_detprofile_energy (vector<double>*) [MeV]
    * a vector of length reco_asso_tracks. For each entry: if mcshower entry == true energy deposited in the TPC (not the same as true_shower_energy which is the true energy of the primary particle), else entry == -10000

# Suggestions/What people want/need!
Please put down any info you would like to be contained here!