# Release Notes


These are release notes for O2PDPSuite::MC-prod-2026-v18 in comparison to the previous tag O2PDPSuite::MC-prod-2026-v17.

The release is based on the daily tag O2PDPSuite::daily-20261216-0000-1.


## Important fixes

This section lists the changes since MC-prod-2026-v15, the last announced release. MC-prod-2026-v17-1 was published on 14/12/2026 but is replaced by this release before being announced, because it lacks the p–O fix below; it should not be used.

This release fixes the beam directions of p–O MC. In MC anchored to the 2025 p–O data (LHC25ad) the proton and the oxygen flew in the opposite directions compared to the data: in data the proton moves towards the C side (−z) and the oxygen towards the A side (+z), in the MC it was the other way round. Anchored MC now passes the beams in LHC order and translates them once for the generator, and the p–O configurations for Pythia8, EPOS4 and STARlight follow the data. For two different beam species `-eA`/`-eB` are no longer accepted; the new options `-e1`/`-e2` give the energy per nucleon of LHC beam 1 and beam 2, in the order of the species in `-col`. Existing p–O productions are affected; the list is in the ticket (https://its.cern.ch/jira/browse/O2-7413, https://github.com/AliceO2Group/O2DPG/pull/2590).

The FT0 digitizer is corrected in two places. The pulse shape introduced with AliceO2 PR 15209 was inconsistently normalised and only partly applied, and the previous pulse shape is restored; the crosstalk between FT0 channels, dropped by the digitizer refactoring, is restored as well. Both were found while following up the deficit of events passing `kIsGoodZvtxFT0vsPV` in anchored OO MC (https://its.cern.ch/jira/browse/O2-7371, https://its.cern.ch/jira/browse/O2-7330, https://github.com/AliceO2Group/AliceO2/pull/16197). The interaction sampler now draws its random numbers directly instead of from fixed rings (https://github.com/AliceO2Group/AliceO2/pull/16189).

The MCH residual misalignment now has an effect in anchored MC. The simulation applied the residual misalignment, but the reconstruction geometry was built from the same misaligned objects, so the two cancelled. The reconstruction geometry is now created from the alignment of the data, and it uses the same set of aligned detectors as the transport (https://its.cern.ch/jira/browse/O2-7374, https://github.com/AliceO2Group/O2DPG/pull/2566, https://github.com/AliceO2Group/O2DPG/pull/2569, https://github.com/AliceO2Group/O2DPG/pull/2571, https://github.com/AliceO2Group/O2DPG/pull/2568).

CCDB conditions in anchored MC now respect the time machine everywhere. With the local CCDB cache, the created-not-after limit was ignored when an object was first downloaded into the cache, so a job could use a newer calibration than the anchor pass (https://github.com/AliceO2Group/AliceO2/pull/16213). Header queries are now also served from the local cache, so a job whose objects were downloaded at the start no longer fails in the TPC digitizer without network (https://github.com/AliceO2Group/AliceO2/pull/16288).

TPC loopers are no longer generated twice when a signal is embedded into a background (https://its.cern.ch/jira/browse/O2-7272, https://github.com/AliceO2Group/O2DPG/pull/2524). The TPC ionisation of a step in which a particle stops is now taken from its energy deposit; before, such a 1 mm step could produce more ionisation electrons than the particle's energy allows (https://github.com/AliceO2Group/AliceO2/pull/16131).

Light nuclei and hypernuclei are transported correctly. 6Li and 7Li were not transported and made the job abort, and hypernuclei now get their Geant4 physics (https://github.com/AliceO2Group/AliceO2/pull/16191). The charges and baryon numbers of several special particles are corrected; for transport this matters for 4XiH, which is now neutral, and CTriton, which now has charge +2 (https://github.com/AliceO2Group/AliceO2/pull/16238).

When one process runs several instances of the AOD producer, each instance is now initialised, not only the first (https://github.com/AliceO2Group/AliceO2/pull/16250). The POWHEG generator no longer fails for seeds above 200 or with "ReadEvent fail" (https://github.com/AliceO2Group/O2DPG/pull/2586).

New options, all off by default: a TPC dE/dx transfer-function correction in the simulation (`TPCDetParam.TransferLogSlope`, https://github.com/AliceO2Group/AliceO2/pull/16242); a dedicated MC gain map for the TPC digitizer (`--TPCuseGainMapMC`, https://github.com/AliceO2Group/AliceO2/pull/16159); multi-threaded Geant4 transport (`--GeantMT`, https://github.com/AliceO2Group/O2DPG/pull/2575); a memory limit for the workflow runner in anchorMC (`ALIEN_JDL_MEMLIMIT`, https://github.com/AliceO2Group/O2DPG/pull/2581); and a CCDB prefetch task for anchored MC (https://its.cern.ch/jira/browse/O2-6543, https://github.com/AliceO2Group/O2DPG/pull/2577).

Expected differences with respect to MC-prod-2026-v15: FT0 amplitudes and the FT0-based event selection change with the restored pulse shape and crosstalk; MCH tracks see the residual misalignment; the ZDC fast simulation is replaced by an ONNX model of the channel response (https://github.com/AliceO2Group/AliceO2/pull/16147); and the collision context changes statistically with the new random-number drawing of the interaction sampler. p–O MC changes by construction. Known open problem: in the 2-tag test the AnalysisQC step fails in 5 of 11 cases, because converters for older AODs are missing and the shared memory of the merged analysis is too small. This is a configuration problem of AnalysisQC in O2DPG; simulation, reconstruction and AOD are not affected.


## Repository Updates
- **ROOT**: `v6-36-10-alice4` → `v6-40-04-alice6`
- **O2**: `daily-20261214-0000` → `daily-20261216-0000`
- **QualityControl**: `v1.197.0` → `daily-20261216-0000`
- **AliGenO2**: `v20261214` → `v20261216`
- **O2sim**: `async-20261214.1` → `v20261216`
- **cgal**: `6.1.1` → `v6.1.4`
- **O2DPG**: `daily-20261214-0000` → `daily-20261216-0000`
- **madgraph**: `v3.5.13` → `v3.5.13-alice1`
- **MCStepLogger**: `v0.6.3` → `v0.6.4`
- **Clang**: `v20.1.7` → `v22.1.8`
- **O2Physics**: `daily-20261214-0000` → `daily-20261216-0000`
- **libjpeg**: `None` → `3.2.1`

## MC Relevant Changes

### O2
This is the list of commits in dirs matching: `^CCDB/.*`, `^Common/SimConfig/.*`, `^Common/MathUtils/.*`, `^Common/Utils/.*`, `^DataFormats/.*`, `^Detectors/AOD/.*`, `^Detectors/Base/.*`, `^Detectors/.*/simulation/.*`, `^Detectors/.*/base/.*`, `^Detectors/.*sim.*`, `^Generators/.*`, `^Common/.*`, `^run/.*`

- 6cab53612d [ALICE3] TRK/FT3 digitizer: ALMIRA Pixel Macro implementation (spatial grouping+logic) + MC truth of the digit time (#16329)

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

## Contributors
- Andrea Sofia Triolo
- Ernst Hellbar
- Sandro Wenzel
- Sebastian Scheid
- mbroz84