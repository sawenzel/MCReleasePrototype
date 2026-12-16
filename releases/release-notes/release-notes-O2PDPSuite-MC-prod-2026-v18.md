# Release Notes


These are release notes for O2PDPSuite::MC-prod-2026-v18 in comparison to the previous tag O2PDPSuite::MC-prod-2026-v17.

The release is based on the daily tag O2PDPSuite::daily-20261216-0000-1.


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