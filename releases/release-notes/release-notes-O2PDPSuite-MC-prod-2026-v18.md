# Release Notes


These are release notes for O2PDPSuite::MC-prod-2026-v18 in comparison to the previous tag O2PDPSuite::MC-prod-2026-v15.

The release is based on the daily tag O2PDPSuite::daily-20261216-0000-1.


## Important fixes

This section lists the changes since MC-prod-2026-v15, the last announced release. MC-prod-2026-v17-1 (14/12/2026) is an intermediate release that was not announced. It lacks the p–O fix below, so p–O MC made with it has mirrored beam directions; for other collision systems it is an ordinary build, but MC-prod-2026-v18-1 should be used instead.

This release fixes the beam directions of p–O MC. In MC anchored to the 2025 p–O data (LHC25ad) the proton and the oxygen flew in the opposite directions compared to the data: in data the proton moves towards the C side (−z) and the oxygen towards the A side (+z), in the MC it was the other way round. Anchored MC now passes the beams in LHC order and translates them once for the generator, and the p–O configurations for Pythia8, EPOS4 and STARlight follow the data. For two different beam species `-eA`/`-eB` are no longer accepted; the new options `-e1`/`-e2` give the energy per nucleon of LHC beam 1 and beam 2, in the order of the species in `-col`. Existing p–O productions are affected; the list is in the ticket (https://its.cern.ch/jira/browse/O2-7413, https://github.com/AliceO2Group/O2DPG/pull/2590).

The FT0 digitizer is corrected in two places. The pulse shape introduced with AliceO2 PR 15209 was inconsistently normalised and only partly applied, and the previous pulse shape is restored; the crosstalk between FT0 channels, dropped by the digitizer refactoring, is restored as well. Both were found while following up the deficit of events passing `kIsGoodZvtxFT0vsPV` in anchored OO MC (https://its.cern.ch/jira/browse/O2-7371, https://its.cern.ch/jira/browse/O2-7330, https://github.com/AliceO2Group/AliceO2/pull/16197). The interaction sampler now draws its random numbers directly instead of from fixed rings (https://github.com/AliceO2Group/AliceO2/pull/16189).

The MCH residual misalignment now has an effect in anchored MC. The simulation applied the residual misalignment, but the reconstruction geometry was built from the same misaligned objects, so the two cancelled. The reconstruction geometry is now created from the alignment of the data, and it uses the same set of aligned detectors as the transport (https://its.cern.ch/jira/browse/O2-7374, https://github.com/AliceO2Group/O2DPG/pull/2566, https://github.com/AliceO2Group/O2DPG/pull/2569, https://github.com/AliceO2Group/O2DPG/pull/2571, https://github.com/AliceO2Group/O2DPG/pull/2568).

The local CCDB cache used by MC jobs is improved in two ways. When an object was first downloaded into the cache, the limit on its creation time (the time machine, set with `ALIEN_JDL_CCDB_CONDITION_NOT_AFTER`) was not passed on, so a job reading through the cache could get a newer version of the object than requested (https://github.com/AliceO2Group/AliceO2/pull/16213). Header queries are now also answered from the local cache, so a job whose objects were downloaded at the start no longer fails in the TPC digitizer without network (https://github.com/AliceO2Group/AliceO2/pull/16288).

TPC loopers are no longer generated twice when a signal is embedded into a background (https://its.cern.ch/jira/browse/O2-7272, https://github.com/AliceO2Group/O2DPG/pull/2524). The TPC ionisation of a step in which a particle stops is now taken from its energy deposit; before, such a 1 mm step could produce more ionisation electrons than the particle's energy allows (https://github.com/AliceO2Group/AliceO2/pull/16131).

Light nuclei and hypernuclei are transported correctly. 6Li and 7Li were not transported and made the job abort, and hypernuclei now get their Geant4 physics (https://github.com/AliceO2Group/AliceO2/pull/16191). The charges and baryon numbers of several special particles are corrected; for transport this matters for 4XiH, which is now neutral, and CTriton, which now has charge +2 (https://github.com/AliceO2Group/AliceO2/pull/16238).

When one process runs several instances of the AOD producer, each instance is now initialised, not only the first (https://github.com/AliceO2Group/AliceO2/pull/16250). The POWHEG generator no longer fails for seeds above 200 or with "ReadEvent fail" (https://github.com/AliceO2Group/O2DPG/pull/2586).

The software stack moves to ROOT 6.40.04 (from 6.36.10) and is compiled with Clang 22 (from Clang 20). The GPU support package no longer includes ROCm and OpenCL. The 2-tag test and an anchored pp test production on the daily this release is based on ran with this stack.

New options, all off by default: a TPC dE/dx transfer-function correction in the simulation (`TPCDetParam.TransferLogSlope`, https://github.com/AliceO2Group/AliceO2/pull/16242); a dedicated MC gain map for the TPC digitizer (`--TPCuseGainMapMC`, https://github.com/AliceO2Group/AliceO2/pull/16159); multi-threaded Geant4 transport (`--GeantMT`, https://github.com/AliceO2Group/O2DPG/pull/2575); a memory limit for the workflow runner in anchorMC (`ALIEN_JDL_MEMLIMIT`, https://github.com/AliceO2Group/O2DPG/pull/2581); and a CCDB prefetch task for anchored MC (https://its.cern.ch/jira/browse/O2-6543, https://github.com/AliceO2Group/O2DPG/pull/2577).

Expected differences with respect to MC-prod-2026-v15: FT0 amplitudes and the FT0-based event selection change with the restored pulse shape and crosstalk; MCH tracks see the residual misalignment; the ZDC fast simulation is replaced by an ONNX model of the channel response (https://github.com/AliceO2Group/AliceO2/pull/16147); and the collision context changes statistically with the new random-number drawing of the interaction sampler. p–O MC changes by construction. Known open problem: in the 2-tag test the AnalysisQC step fails in 5 of 11 cases, because converters for older AODs are missing and the shared memory of the merged analysis is too small. This is a configuration problem of AnalysisQC in O2DPG; simulation, reconstruction and AOD are not affected.


## Repository Updates
- **libjpeg**: `None` → `3.2.1`
- **madgraph**: `v3.5.13` → `v3.5.13-alice1`
- **QualityControl**: `v1.196.2` → `v1.197.0`
- **O2**: `daily-20261122-0000` → `daily-20261216-0000`
- **AliGenO2**: `v20261122` → `v20261216`
- **Clang**: `v20.1.7` → `v22.1.8`
- **MCStepLogger**: `v0.6.3` → `v0.6.4`
- **gpu-system**: `cuda_13.1.115_arch_75_virtual-rocm_6.3.42134_arch_gfx906-opencl-miopen-cudnn-tensorrt` → `cuda_13.1.115_arch_75_virtual-cudnn-tensorrt`
- **lhapdf**: `v6.5.2` → `v6.5.2-alice1`
- **Control-OCCPlugin**: `v1.51.0` → `v1.52.0`
- **cgal**: `6.1.1` → `v6.1.4`
- **xjalienfs**: `1.7.0` → `1.7.5`
- **O2DPG**: `daily-20261122-0000` → `daily-20261216-0000`
- **JAliEn-ROOT**: `0.7.22` → `0.7.23`
- **O2Physics**: `daily-20261122-0000` → `daily-20261216-0000`
- **ROOT**: `v6-36-10-alice4` → `v6-40-04-alice6`
- **Millepede-II**: `V05-01-06` → `V05-01-07`
- **Monitoring**: `v3.19.17` → `v3.19.20`
- **Ppconsul**: `v0.2.3-alice3` → `v0.2.3-alice5`
- **O2sim**: `async-20261122.1` → `async-20261216.1`

## MC Relevant Changes

### O2
This is the list of commits in dirs matching: `^CCDB/.*`, `^Common/SimConfig/.*`, `^Common/MathUtils/.*`, `^Common/Utils/.*`, `^DataFormats/.*`, `^Detectors/AOD/.*`, `^Detectors/Base/.*`, `^Detectors/.*/simulation/.*`, `^Detectors/.*/base/.*`, `^Detectors/.*sim.*`, `^Generators/.*`, `^Common/.*`, `^run/.*`

- 6cab53612d [ALICE3] TRK/FT3 digitizer: ALMIRA Pixel Macro implementation (spatial grouping+logic) + MC truth of the digit time (#16329)
- 862c366886 ITSMFT: TimeDeadMap can return the dead chips at a given orbit (#16349)
- 10d9842c85 MemoryResources: drop the unused Boost.Container pmr includes
- 4d9629c314 TPC: sector edge fluctuation correction with two maps per sector (#16313)
- 7cae41cd7e TPC_MC: dEdx transfer function correction in the simulation
- 8539c8f378 [ALICE3] IOTOF: Add time update in hit propagation (#16319)
- d5df565d50 CTF Entropy Encoders: Move pipelines out of headers and place them in a separate cxx file, to compile only once, and in parallel
- 2900748bff ITS: GPU: minor change in vertex candidate finding and fixes to deterministic output (#16178)
- 49d856ec19 ConfigurableParam: copy and compare containers element by element
- 3584ff586e ConfigurableParam: containers through ROOT's collection proxy
- 20828a5c86 Optimize basket handling in the o2-sim hit merger
- 161d10a7ad Improve CPU accounting of external generators
- 40ab45fe66 Try every host in CcdbApi::retrieveHeaders
- 533e64e381 Keep the validity of the requested entry when following a CCDB redirect
- a0b034d241 Serve CCDB headers from the local snapshot like objects
- 20541ae016 SV study: --full-output writes V0s with the raw clusters of their prongs (#16277)
- abdc3ad81a [ALICE 3 OT] Updates to the OT barrel geometry (#16299)
- 97b39ef9ad Common: use function pointers in ConfigurableParam container handlers
- d93d89b113 Include what you use
- 59f4d97025 GPU: Simplify TPCClusterDecompressor
- d67c8b0a9c SVertexer: optionally record track pool and V0 pair rejections (#16276)
- 14bb029205 Remove the propagating VecGeom navigator from o2-sim
- 87f818846b Fix compiler warnings
- 38f943b8a2 Fix ROOT Dictionary Warnings
- 8ea0ac255a CommonConstants: add pdg code and mass for SigmaC+,SigmaC*+ (#16258)
- 0d16204346 Add a unit test for the charges in O2DatabasePDG
- 30172d38fa Fix charges and baryon numbers of several special particles
- b9daf15989 MCTrackStudy output documentation+SV rejections vector->map (#16265)
- a3a976e2c9 ZDC: replace legacy fast simulation with an ONNX channel-response model (#16147)
- 012d7e4f9b TPC painter: SCD y/x grid edge from the pad plane
- 2d49554586 AOD: initialise each instance of the producer, not only the first
- bc3adc92f1 Base: accept the same GRP/geometry request again
- 88a7b50b94 [ALICE3] TRK/FT3 digitizer: implementation of the signal edge detection + add TW and ToT parametrization and their influence in timestamping (#16229)
- f385785480 Propagator: Workaround for OpenCL with Clang
- 3654f43347 CommonConstants: add PDG codes and masses for Lc+2595,2625 (#16241)
- 2e50be6c7d Draw InteractionSampler random numbers directly instead of from fixed rings (#16189)
- fbff1679a3 Simulation: anti-particle charges of the light nuclei and exotica
- 0ee16fdb56 Simulation: Geant4 physics for the light hypernuclei; anti-hypernucleus charges
- b338eb4a0d Allow alternative alignment objects in the simulation geometry
- 88bc15ef3a Fixed headers that cannot be parsed alone
- b9bc1d2db7 Complete dictionary rootmaps with all public headers + include FairLogger in Generator.h
- 5d1d5b465c Apply created-not-after when filling the local CCDB snapshot cache
- 459eabdcea SVertexer records pools entry rejections (currently #ifdef-ed) (#16218)
- 3f1e2da184 FT0: Restore previous digitizer pulse shape
- 0c90beb8e8 Take TRD hit local coordinates from the current volume
- 2033c39070 Apply the -t trigger to the Hyperloop hybrid expansion
- f40c23edfa Return an error from o2-ccdb-downloadccdbfile when a download fails
- 9bdab2b7c5 Sample every physical placement in the geometry doctor's reachability audit
- 22f5f43135 Fix a crash of the geometry doctor on aligned geometries
- 5d776202c4 FT0: Restore crosstalk in digitizer (#16197)
- e9548f944d Use the BVH and safety caching for the TGeo parallel world by default
- 46f2f29768 DPL / MC: Add std::span support, switch some things from gsl::span to std::span
- 1a0157ee73 FT3 OT Stave width and tiling update (#16190)
- 685d17630a ITS: let the tracklet-finding device headers compile as Metal code
- 89e3260075 GPU TPC: Deduplicate clusterNative state enums
- b97213fd3e [ALICE3] Open, partially open modes for VD (#16163)
- f67b1f0581 Give every Geant4 worker thread its own VecGeom navigator
- 690afcdba2 Fix in ITS/MFT/ITS3 predigits labeling (#16177)
- 8d815a4384 TPC digitizer: option --TPCuseGainMapMC to apply PadGainFullMC
- 3d97751366 TPC: read the digitizer gain map from TPC/Calib/PadGainFullMC
- 9e6edb5c9d Make the lean crossing locate the default
- a9362c4eff Take the TPC charge of a stopping step from the energy deposit
- bfdf2833f1 Add a lean crossing locate to the relocating VecGeom navigator
- a9b0690bcf Cap hybrid workers to configured generators
- b7cdb4652a Set hybrid expansion to num_workers in HY
- 1e3256a7a3 Do not transport Angantyr nucleus remnants, and give them a mass (#16160)
- 60745d796b CTF: fill an existing branch from the object passed now, not the first one (#16172)
- 3225ff9a31 TPC SC: faster and more robust space-charge distortion calculation (#16070)

### O2DPG
This is the list of commits in dirs matching: `^MC/.*`, `^GRID/.*`, `UTILS/.*`

- 66ee56e0 [PWGEM] Update charm and beauty cocktails to use appropriate matrix element (#2591)
- 9bafa4ea Generator of two gamma to p pbar (Jifeng Deng) (#2578)
- 6012e836 Keep -eA/-eB with the first and second species of the embedding background
- 7413ab96 Accept -eA/-eB for a mixed-species embedding background again
- b9d7ebe7 Keep the proton as EPOS4 projectile and turn the pO event
- 36804606 Ignore -eA/-eB in anchored MC of two different species
- 37698feb Cover the full muon-arm rapidity range in STARlight for either beam order
- 2641f1f7 EPOS4 pO configs: oxygen as projectile (+z), proton as target (-z)
- 89a608b7 STARlight interface: assign the beam gammas to the same species as Z and A
- 7568b12b pO Pythia8 configs: oxygen as beam A (+z), proton as beam B (-z)
- e21a2814 Anchored MC: pass the beams in LHC order and translate once to the generator
- 7d529f5c [PWGGAJE] param model: better multiplicity for bkg (#2589)
- 51a6c366 [PWGEM] fix matrix-element mode for dalitz decays in config (#2588)
- 3cde5fe8 [PWGGAJE] param model: update to 2024 PbPb and mult -> use particle count instead of track count (to use with O2Physics fast detector) (#2584)
- 95621b16 Fix multiple POWHEG generator issues (#2586)
- 7e967b53 [PWGEM] Fixes for PWGEM cocktail generator (#2585)
- 92619838 Add an anchoring-only mode to o2dpg_sim_workflow_anchored.py
- 0973c345 [PWGGAJE] parametrisedModel: Npx of TF1 PDFs was too small, increased (#2582)
- a3c3a4b7 Increase TF1 sampling resolution in parameterized single-muon generator (#2572)
- 634c8ee3 Pass a memory limit to the workflow runner in anchorMC
- c020d1d3 Record the aarch64 core ids and SVE flags in the metric log
- c885cf4e Record the processor family, flags, cgroup limits and kernel in the metric log
- 422de2f8 Record the processor model and count in the runner's metric log
- b48b3469 Add a CCDB prefetch for anchored MC
- 2e4df755 Simplify the geometry_detectors tests
- 5f214227 Read alignment only for detectors in the geometry in geomprefetch
- 98d8a924 Add a --GeantMT option for multi-threaded Geant4 transport
- 3f23a78b Make HGPythia thread safe (#2574)
- ea6bd032 PWGEM: Add proper matrix element for charm decays in cocktail (#2565)
- 35c79f4c Fix second mother + charm decays (#2573)
- 01426905 Use the transport alignment settings for the MC reconstruction geometry
- 6e7a07e6 Add HG-Pythia in OO (#2570)
- 3243edd9 Check the aligned geometry creation in geomprefetch (#2569)
- 34be3c34 Replace the sim_alignment task by align-geom.mAlignPaths
- 68f42555 Improve MCProdInfo CCDB consistency
- b28ab828 Use consistent TPC loopers settings for signal and background when embedding (#2524)
- d4fdb4f7 Fix residual MCH misalignment prefetch ordering (#2566)
- 64755dc3 Implement external generator for Monopoles (#2557)
- 1646b35c [PWGJE] added capability for empty gap production
- d3e17f50 [PWGLF] Add fileName and funcName (#2563)
- 2c93bd39 Restrict the active detectors to the chosen detector list
- dec980ee Set usePVAssociation as an integer in the AnalysisQC associator config
- 068192dc Run AnalysisQC with the MC tag's O2Physics in 2-tag mode
- e081f29d Update FIT DPG configuration and workflows 2026 (#2502)
- 3d58e1c7 Improve hybrid configuration maker

## Contributors
- Andrea Sofia Triolo
- Autumn McKee
- Berkin Ulukutlu
- Daiki Sekihata
- David Rohr
- Davide Fuligno
- Ernst Hellbar
- Fabrizio Chinu
- Felix Schlepper
- Florian Jonas
- Gabriele Cimador
- Giulio Eulisse
- Joshua Koenig
- Justus Rudolph
- Marco Giacalone
- Mario Ciacco
- Matthias Kleiner
- Nazar Burmasov
- Pavel Larionov
- SCHOTTER Romain
- Sandro Wenzel
- Sebastian Scheid
- Szymon Pulawski
- aimeric-landou
- alcaliva
- mbroz84
- rbailhac
- shahor02
- spulawsk
- tubagundem