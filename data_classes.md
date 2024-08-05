# DSelector Data Classes
- [DSelector Data Classes](#dselector-data-classes)
  - [Variable names prefixes and suffixes](#variable-names-prefixes-and-suffixes)
  - [`DBeamParticle.h`](#dbeamparticleh)
  - [`DChargedTrackHypothesis.h`](#dchargedtrackhypothesish)
  - [`DNeutralParticleHypothesis.h`](#dneutralparticlehypothesish)
  - [`DParticleCombo.h`](#dparticlecomboh)
  - [`DParticleComboStep.h`](#dparticlecombosteph)



All the quantities in the ROOT file are accessed through some wrapper
objects defined in your `DSelector`. The variable names used in the ROOT
trees and the generated *DSelector* code have distinct qualifiers to
help to indicate their meaning and are explained here in more detail.

## Variable names prefixes and suffixes
  - <span style="color:blue;">`Beam_`</span> Beam photon related quantity/ies for a given event before Kinematic Fit.
  - <span style="color:blue;">`NeutralHypo_`</span> Neutral Particle related quantity/ies for a given event before Kinematic Fit.
  - <span style="color:blue;">`ChargedHypo_`</span> Charged Particle related quantity/ies for a given event before Kinematic Fit.
  - <span style="color:blue;">`_Measured`</span> A measured quantity as determined by the reconstruction software.
  - <span style="color:blue;">`_KinFit`</span> A measured quantity that has been altered by the Kinematic Fitter.
  - <span style="color:blue;">`_X4`</span> 4-vector containing position and time (`TLorentzVector`).
  - <span style="color:blue;">`_P4`</span> 4-vector containing momentum and energy (`TLorentzVector`).
  - <span style="color:blue;">`BeamCombo_`</span> Initial state beam photon for a given combo.
  - <span style="color:blue;">`Proton_`</span> Final state proton for a given combo.
  - <span style="color:blue;">`PiPlus_`</span> Final state π<sup>+</sup> for a given combo.
  - <span style="color:blue;">`PiMinus_`</span> Final state π<sup>-</sup> for a given combo.
  - <span style="color:blue;">`Photon1_`</span> First final state photon for a given combo. Subsequent photons are labeled <span style="color:blue;">`Photon2_`</span>, <span style="color:blue;">`Photon3_`</span>, ...
  - <span style="color:blue;">`PiZero_`</span> Final state π<sup>0</sup> for a given combo if the mass was constrained by the kinematic fitter. Other particles, such as `Eta`, `Kshort`, and `Lambda` can also be specified.


Note, in the above example the $\pi^{0}$ is not a final state particle,
as it does decay into photons and only those are detected directly.
Therefore, such a particle is only listed explicitly as a separate
particle in the ROOT tree if its mass was constrained by the kinematic
fit to a fixed value, usually the PDG value.

In order to access the variables in the tree, one must use the
above-mentioned wrappers and their methods. The detailed functionality
and implementations of all these wrapper methods can be found in
[`DBeamParticle.h`](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DBeamParticle.h), [`DChargedTrackHypothesis.h`](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DChargedTrackHypothesis.h),
[`DNeutralParticleHypothesis.h`](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DNeutralParticleHypothesis.h), and [`DParticleCombo.h`](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DParticleCombo.h) located in
[`gluex_root_analysis`](https://github.com/JeffersonLab/gluex_root_analysis/tree/master) library. These methods are discussed in more
detail below.

## `DBeamParticle.h`

Most of the methods needed by the incoming photon are inherited from
[`DKinematicData.h`](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DKinematicData.h):

- **PID & KINEMATIC DATA**
  - <span style="color:blue;">`Get_PID()`</span> Returns type `Particle_t` defined in [`halld_recon/src/libraries/include/particleType.h`](https://github.com/JeffersonLab/halld_recon/blob/master/src/libraries/include/particleType.h).
  - <span style="color:blue;">`Get_P4()`</span> Get the 4-momentum of this particle.
  - <span style="color:blue;">`Get_X4()`</span> Get the 4-vector position (time and position) of this particle at the production vertex from the kinematic fit.
  - <span style="color:blue;">`Get_P4_Measured()`</span> Same as above.
  - <span style="color:blue;">`Get_X4_Measured()`</span> Same as above but with the measured quantities, see example code above using the wrapper `dComboBeamWrapper` to get the vertex 4-vector.


Note that since the kinematic fitter does not change the 4-momentum of
the beam photon `_P4()` and `_P4_Measured()` are the same in for the
incident beam particle! The vertex position still can change though.

## `DChargedTrackHypothesis.h`

Note that this class does inherit from `DKinematicData.h` and as such
has the above listed methods as well as the following ones:

- **IDENTIFIERS**
  - <span style="color:blue;">`Get_TrackID()`</span> Each physical particle has its own identifier but is fit by multiple mass hypotheses, refers back to the parent particle, returns int.
  - <span style="color:blue;">`Get_ThrownIndex()`</span> Array index of thrown particle if match found, returns int (-1 otherwise). MC data only.
  - <span style="color:blue;">`Get_ID()`</span> Same as `Get_TrackID()`.

- **TRACKING INFO**
  - <span style="color:blue;">`Get_ChiSq_Tracking()`</span> The χ² from the charged particle fit (Kalman filter), returns float.
  - <span style="color:blue;">`Get_NDF_Tracking()`</span> The number of degrees of freedom in the fit, equal to the number of hits - 5, returns uint.
  - <span style="color:blue;">`Get_ChiSq_DCdEdx()`</span> The χ² between the measured energy loss in the drift chamber and the value expected for the given mass hypotheses, where the most appropriate value between the CDC and FDC dE/dx's is used, returns float.
  - <span style="color:blue;">`Get_NDF_DCdEdx()`</span> The number of degrees of freedom in the fit, returns uint.
  - <span style="color:blue;">`Get_dEdx_CDC()`</span> The calculated energy loss in the CDC, returns float.
  - <span style="color:blue;">`Get_dEdx_FDC()`</span> The calculated energy loss in the FDC, returns float.

- **TIMING INFO**
  - <span style="color:blue;">`Get_HitTime()`</span> The time of the hit in whatever timing detector the charged particle is matched to, returns float.
  - <span style="color:blue;">`Get_RFDeltaTVar()`</span> The variance of the Δt<sub>RF</sub> variable using the above hit time, returns float.
  - <span style="color:blue;">`Get_Beta_Timing()`</span> The calculated β from the above hit time, returns float.
  - <span style="color:blue;">`Get_ChiSq_Timing()`</span> The corresponding χ² from the above hit time for the given mass hypothesis, returns float.
  - <span style="color:blue;">`Get_NDF_Timing()`</span> The number of degrees of freedom used in this χ², returns uint.
  - <span style="color:blue;">`Get_ConfidenceLevel_Timing()`</span> The corresponding confidence level, returns float.
  - <span style="color:blue;">`Get_Beta_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_ChiSq_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_ConfidenceLevel_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_Detector_System_Timing()`</span> The detector in which the matched timing hit was measured (BCAL/FCAL/SC/TOF), returns `DetectorSystem_t`.

- **HIT ENERGY**
  - <span style="color:blue;">`Get_dEdx_TOF()`</span> Measured energy loss in the TOF paddles, returns float.
  - <span style="color:blue;">`Get_dEdx_ST()`</span> Measured energy loss in the Start Counter paddles, returns float.
  - <span style="color:blue;">`Get_Energy_BCAL()`</span> Energy of a matched BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALPreshower()`</span> Energy deposited in the first layer of a matched BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer2()`</span> Energy deposited in the second layer of a matched BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer3()`</span> Energy deposited in the third layer of a matched BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer4()`</span> Energy deposited in the fourth layer of a matched BCAL shower, returns float.
  - <span style="color:blue;">`Get_SigLong_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the longitudinal direction, returns float.
  - <span style="color:blue;">`Get_SigTheta_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the polar angle, returns float.
  - <span style="color:blue;">`Get_SigTrans_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the transverse direction, returns float.
  - <span style="color:blue;">`Get_RMSTime_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower time, returns float.
  - <span style="color:blue;">`Get_Energy_FCAL()`</span> Energy of a matched FCAL shower, returns float.
  - <span style="color:blue;">`Get_E1E9_FCAL()`</span> The E1/E9 ratio for the matched FCAL shower, returns float.
  - <span style="color:blue;">`Get_E9E25_FCAL()`</span> The E9/E25 ratio for the matched FCAL shower, returns float.
  - <span style="color:blue;">`Get_SumU_FCAL()`</span> The SumU value for the matched FCAL shower, returns float.
  - <span style="color:blue;">`Get_SumV_FCAL()`</span> The SumV value for the matched FCAL shower, returns float.

- **SHOWER MATCH**
  - <span style="color:blue;">`Get_TrackBCAL_DeltaPhi()`</span> Difference in azimuthal positions of the shower and matched track along the face of the BCAL, returns float, 999.0 if not matched, units are radians.
  - <span style="color:blue;">`Get_TrackBCAL_DeltaZ()`</span> Difference in z positions of the shower and matched track along the face of the BCAL, returns float, 999.0 if not matched.
  - <span style="color:blue;">`Get_TrackFCAL_DOCA()`</span> Difference in positions of the shower and matched track along the face of the FCAL, returns float, 999.0 if not matched.

- **DIRC INFO**
  - <span style="color:blue;">`Get_Track_NumPhotons_DIRC()`</span> Number of DIRC photons associated with the track, returns float, 999.0 if no DIRC info.
  - <span style="color:blue;">`Get_Track_ThetaC_DIRC()`</span> Measured Cherenkov angle, returns float, 999.0 if no DIRC info.
  - <span style="color:blue;">`Get_Track_Lele_DIRC()`</span> Measured Likelihood for the electron hypothesis, returns float, 999.0 if no info.
  - <span style="color:blue;">`Get_Track_Lpi_DIRC()`</span> Measured Likelihood for the pion hypothesis, returns float, 999.0 if no info.
  - <span style="color:blue;">`Get_Track_Lk_DIRC()`</span> Measured Likelihood for the kaon hypothesis, returns float, 999.0 if no info.
  - <span style="color:blue;">`Get_Track_Lp_DIRC()`</span> Measured Likelihood for the proton hypothesis, returns float, 999.0 if no info.


## `DNeutralParticleHypothesis.h`

Note that this class does inherit from `DKinematicData.h` and as such
has those methods as well as the following ones:

- **IDENTIFIERS**  
  - <span style="color:blue;">`Get_NeutralID()`</span> Each physical particle has its own number, returns int.
  - <span style="color:blue;">`Get_ThrownIndex()`</span> Array index of thrown particle if match found, returns int (-1 otherwise). MC data only.  
  - <span style="color:blue;">`Get_ID()`</span> Same as `Get_NeutralID()`

- **TIMING**
  - <span style="color:blue;">`Get_HitTime()`</span> The reconstructed shower time, returns float.
  - <span style="color:blue;">`Get_RFDeltaTVar()`</span> The variance of the Δt<sub>RF</sub> variable using the above shower time, returns float.
  - <span style="color:blue;">`Get_Beta_Timing()`</span> The calculated β from the above hit time, returns float.
  - <span style="color:blue;">`Get_ChiSq_Timing()`</span> The corresponding χ² from the above hit time for the given mass hypothesis, returns float.
  - <span style="color:blue;">`Get_NDF_Timing()`</span> The number of degrees of freedom used in this χ², returns uint.
  - <span style="color:blue;">`Get_ConfidenceLevel_Timing()`</span> The corresponding confidence level, returns float.
  - <span style="color:blue;">`Get_Beta_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_ChiSq_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_ConfidenceLevel_Timing_Measured()`</span> The same as above, but using the measured momentum, returns float.
  - <span style="color:blue;">`Get_Detector_System_Timing()`</span> The detector in which the matched timing hit was measured (BCAL/FCAL/SC/TOF), returns `DetectorSystem_t`.

- **SHOWER INFO**  
  - <span style="color:blue;">`Get_Energy_BCAL()`</span> Energy of the BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALPreshower()`</span> Energy deposited in the first layer of the BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer2()`</span> Energy deposited in the second layer of the BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer3()`</span> Energy deposited in the third layer of the BCAL shower, returns float.
  - <span style="color:blue;">`Get_Energy_BCALLayer4()`</span> Energy deposited in the fourth layer of the BCAL shower, returns float.
  - <span style="color:blue;">`Get_SigLong_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the longitudinal direction, returns float.
  - <span style="color:blue;">`Get_SigTheta_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the polar angle, returns float.
  - <span style="color:blue;">`Get_SigTrans_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower energy in the transverse direction, returns float.
  - <span style="color:blue;">`Get_RMSTime_BCAL()`</span> The r.m.s. deviation (?) of the BCAL shower time, returns float.
  - <span style="color:blue;">`Get_Energy_FCAL()`</span> Energy of an FCAL shower, returns float.
  - <span style="color:blue;">`Get_E1E9_FCAL()`</span> The E1/E9 ratio for the FCAL shower, returns float.
  - <span style="color:blue;">`Get_E9E25_FCAL()`</span> The E9/E25 ratio for the FCAL shower, returns float.
  - <span style="color:blue;">`Get_SumU_FCAL()`</span> The SumU value for the FCAL shower, returns float.
  - <span style="color:blue;">`Get_SumV_FCAL()`</span> The SumV value for the FCAL shower, returns float.

- **SHOWER MATCH** 
  - <span style="color:blue;">`Get_TrackBCAL_DeltaPhi()`</span> Difference in azimuthal positions of the shower and matched track along the face of the BCAL, returns float, 999.0 if not matched, units are radians.
  - <span style="color:blue;">`Get_TrackBCAL_DeltaZ()`</span> Difference in z positions of the shower and matched track along the face of the BCAL, returns float, 999.0 if not matched.
  - <span style="color:blue;">`Get_TrackFCAL_DOCA()`</span> Difference in positions of the shower and matched track along the face of the FCAL, returns float, 999.0 if not matched.


As an important reminder note that in order to make the
`Energy_BCALLayerX` data available in the root tree the reaction filter
requires to be run with the following command line parameter:
`-PANALYSIS:BCAL_VERBOSE_ROOT_OUTPUT=1`
and similarly for FCAL if the `E1E9, E9E25, SumU` and `SumV` data should
be in the root tree the following command line parameter is required on
the command line when running the reaction filter:
`-PANALYSIS:FCAL_VERBOSE_ROOT_OUTPUT=1`

## `DParticleCombo.h`

- **SHOWER MATCH** 
  - <span style="color:blue;">`Get_RFTime_Measured()`</span> RF bucket time for the given combination, measured at the center of the target, returns float.
  - <span style="color:blue;">`Get_RFTime()`</span> Same as above, returns float.

- **TARGET** 
  - <span style="color:blue;">`Get_TargetPID()`</span> Particle type of target, returns `Particle_t`.
  - <span style="color:blue;">`Get_TargetCenter()`</span> Position of target center, returns `TVector3`.

- **KINFIT** 
  - <span style="color:blue;">`Get_ChiSq_KinFit()`</span> χ² of kinematic fit of this combo to the assumed reaction, returns float.
  - <span style="color:blue;">`Get_NDF_KinFit()`</span> Number of degrees of freedom for the above kinematic fit, returns float.
  - <span style="color:blue;">`Get_ConfidenceLevel_KinFit()`</span> Confidence level determined from χ² and number of degrees of freedom, returns float.

- **UNUSED ENERGY** 
  - <span style="color:blue;">`Get_Energy_UnusedShowers()`</span> Total energy of unmatched showers that are in time with the combo but are not part of the combo, returns float.

- **UNUSED TRACKS** 
  - <span style="color:blue;">`Get_NumUnusedTracks()`</span> Number of charged particle tracks in the event and not used in the combo, returns `UChar_t`.
  - <span style="color:blue;">`Get_NumUnusedShowers()`</span> Number of unmatched showers in the event and not used in the combo, returns `UChar_t`.

- **EVENT INFO** 
  - <span style="color:blue;">`Get_RunNumber()`</span> Run number of the event, returns `UInt_t`.
  - <span style="color:blue;">`Get_EventNumber()`</span> Event number of the event, returns `ULong64_t`.
  - <span style="color:blue;">`Get_L1TriggerBits()`</span> Trigger bit information, returns `UInt_t`.
  - <span style="color:blue;">`Get_MCWeight()`</span> Optional event weight factor for MC events, returns float.

## `DParticleComboStep.h`

-   Vertex position and time for this step of the reaction, returns
    TLorentzVector.
