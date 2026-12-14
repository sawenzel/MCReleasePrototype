# Release Notes


These are release notes for O2PDPSuite::MC-prod-2026-v17 in comparison to the previous tag O2PDPSuite::MC-prod-2026-v16.

The release is based on the daily tag O2PDPSuite::daily-20261214-0000-1.


## Repository Updates
- **Monitoring**: `v3.19.17` → `v3.19.20`
- **O2sim**: `async-20261123.1` → `v20261214`
- **O2**: `daily-20261122-0000` → `daily-20261214-0000`
- **gpu-system**: `cuda_13.1.115_arch_75_virtual-rocm_6.3.42134_arch_gfx906-opencl-miopen-cudnn-tensorrt` → `cuda_13.1.115_arch_75_virtual-cudnn-tensorrt`
- **QualityControl**: `v1.196.2` → `daily-20261214-0000`
- **O2Physics**: `daily-20261122-0000` → `daily-20261214-0000`
- **xjalienfs**: `1.7.0` → `1.7.5`
- **JAliEn-ROOT**: `0.7.22` → `0.7.23`
- **O2DPG**: `daily-20261122-0000` → `daily-20261214-0000`
- **lhapdf**: `v6.5.2` → `v6.5.2-alice1`
- **Ppconsul**: `v0.2.3-alice3` → `v0.2.3-alice5`
- **Control-OCCPlugin**: `v1.51.0` → `v1.52.0`
- **Millepede-II**: `V05-01-06` → `V05-01-07`
- **AliGenO2**: `v20261123` → `v20261214`

## MC Relevant Changes

### O2
This is the list of commits in dirs matching: `^CCDB/.*`, `^Common/SimConfig/.*`, `^Common/MathUtils/.*`, `^Common/Utils/.*`, `^DataFormats/.*`, `^Detectors/AOD/.*`, `^Detectors/Base/.*`, `^Detectors/.*/simulation/.*`, `^Detectors/.*/base/.*`, `^Detectors/.*sim.*`, `^Generators/.*`, `^Common/.*`, `^run/.*`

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
- rbailhac
- shahor02
- spulawsk
- tubagundem