# 27 GHz RF Front-End Design Space

Simulation-based design-space generation and AI-assisted design exploration for 27 GHz SiGe RF front-end amplifiers using the **IHP SG13G2 130 nm SiGe BiCMOS Open PDK**.

**Research context:** Mentored research with **Sultan Muhammad Ikram, RF/mmWave MMIC Designer, Neural Semiconductor Limited**.  
**Research profile:** [Academic website — 27 GHz research](https://aryanaditta.github.io/academic/research.html#rf27) · [CV](https://aryanaditta.github.io/academic/Arian_Rahman_Aditta_CV.pdf)

This repository documents the public-facing engineering workflow, circuit schematics, analysis setups and methodology. The parameter-performance datasets, trained models and the generation/verification code are **private and not distributed** (see [Data availability](#data-availability)).

## Project scope

Four RF amplifier families are studied within one consistent simulation, verification and data-generation framework:

| Circuit family | RF role | Status |
|---|---|---|
| [Common-Emitter PA](circuits/ce_pa/) | Transmitter / power amplifier | Design space generated and verified |
| [Cascode PA](circuits/cascode_pa/) | Transmitter / power amplifier | Design space generated and verified |
| [Common-Emitter LNA](circuits/ce_lna/) | Receiver / low-noise amplifier | Design space generated and verified |
| [Cascode LNA](circuits/cascode_lna/) | Receiver / low-noise amplifier | Design space generated and verified |

For each topology, physically meaningful parameters (bias voltages, HBT multipliers, emitter degeneration inductance, RF choke, supply voltage) are varied, the matching networks are tuned for every design point without changing the topology, and each configuration is characterized with small-signal, noise, stability, process-corner and harmonic-balance simulation. Only designs that pass explicit engineering checks become dataset rows.

## Highlights

- **Scale:** approximately 2,200 simulation-verified design records across the ideal and PDK-based passive models (about 1,100 per model), covering all four topologies and seeded by 57 hand-designed reference circuits.
- **Two passive models:** ideal L/C (as in the Qucs-S reference schematics) and a PDK-based model (MIM capacitors from the PDK, lossy spiral-inductor model, process corners), so the impact of realistic passives can be studied on the same design points.
- **Verified in the design tool itself:** 500+ designs, including a curated reference subset of 160 (40 per topology), were re-simulated **inside Qucs-S** (ngspice + Xyce) from the original schematics; small-signal results agree with the scripted flow to numerical precision.
- **Minimum passive-value constraints:** every inductor ≥ 35 pH and every matching capacitor ≥ 35 fF, enforced in tuning and applied retroactively to the whole design space.
- **AI design assistant:** GP/ensemble surrogates (cross-validated R² up to 0.999) and active learning support inverse design search of up to 400,000 candidates per specification. All 24 evaluated proposals met their specifications in full circuit simulation. These aggregate results describe the reported evaluation, not a guarantee for arbitrary specifications.

## Technology and workflow

[![27 GHz SiGe PA/LNA design-space generation and AI design assistant workflow](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rf27-workflow.webp)](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rf27-workflow.webp)

- **Technology:** IHP SG13G2 130 nm SiGe BiCMOS Open PDK (HBT models with typical / best / worst process corners)
- **Design frequency:** 27 GHz (5G n258 band, 24.25–27.5 GHz, used for in-band metrics)
- **Schematic environment:** Qucs-S
- **Small-signal / noise simulation:** ngspice
- **Large-signal / harmonic-balance simulation:** Xyce
- **Automation, post-processing and machine learning:** Python

```mermaid
flowchart TD
    A[Design-space sampling<br/>bias, multipliers, Lg, choke, VDD] --> B[Matching-network tuning<br/>fixed L-section topology, L ≥ 35 pH, C ≥ 35 fF]
    B --> C[Small-signal + noise<br/>ngspice, 0.5–40 GHz]
    C --> D[Stability<br/>k, μ at 27 GHz and 0.1–100 GHz]
    D --> E[Process corners<br/>typ / bcs / wcs]
    E --> F[Harmonic-balance drive sweep<br/>Xyce, 27 GHz source]
    F --> G[Fourier-domain power extraction<br/>OP1dB, PAE, Pout]
    G --> H{Acceptance checks}
    H -- pass --> I[Private dataset row]
    H -- fail --> J[Rejected, with reason]
    I --> K[Re-simulation inside Qucs-S<br/>reference subset]
    I --> L[Surrogate models + inverse design]
    L --> B
```

Methodology details: **[docs/METHODOLOGY.md](docs/METHODOLOGY.md)** · Design rules: **[docs/DESIGN_RULES.md](docs/DESIGN_RULES.md)** · Qucs-S verification: **[docs/QUCS_S_VERIFICATION.md](docs/QUCS_S_VERIFICATION.md)** · AI design assistant: **[docs/AI_DESIGN_ASSISTANT.md](docs/AI_DESIGN_ASSISTANT.md)**

## Power-amplifier branches

### Common-Emitter PA

Single-HBT common-emitter architecture with parameterized bias, device multiplier, RF choke, supply and input/output matching networks.

![Common-Emitter PA topology](circuits/ce_pa/figures/Common%20Emitter%20Skeleton.png)

Detailed schematic and analysis views: **[CE PA documentation](circuits/ce_pa/)**

### Cascode PA

Stacked common-emitter/common-base SiGe HBT architecture with independent device sizing and bias for both transistors, together with RF-choke, supply and matching-network variation.

![Cascode PA topology](circuits/cascode_pa/figures/Cascode%20PA%20Skeleton.png)

Detailed schematic and analysis views: **[Cascode PA documentation](circuits/cascode_pa/)**

## LNA branches

### Common-Emitter LNA

Common-emitter LNA with inductive emitter degeneration, collector RF choke and input/output matching.

![Common-Emitter LNA topology](circuits/ce_lna/figures/CE_LNA_Schematic.png)

Detailed schematic and analysis views: **[CE LNA documentation](circuits/ce_lna/)**

### Cascode LNA

Cascode LNA with emitter degeneration on the common-emitter device, separate bias for both HBTs, RF choke and input/output matching.

![Cascode LNA topology](circuits/cascode_lna/figures/Cascode_LNA_Schematic.png)

Detailed schematic and analysis views: **[Cascode LNA documentation](circuits/cascode_lna/)**

## Repository structure

```text
.
├── circuits/
│   ├── ce_pa/          # CE PA documentation and figures
│   ├── cascode_pa/     # Cascode PA documentation and figures
│   ├── ce_lna/         # CE LNA documentation and figures
│   └── cascode_lna/    # Cascode LNA documentation and figures
├── data/
│   └── README.md       # Private-dataset policy and dataset description
├── docs/
│   ├── METHODOLOGY.md          # Sampling, matching, characterization, acceptance
│   ├── DESIGN_RULES.md         # 35 pH / 35 fF minimum-value rules
│   ├── QUCS_S_VERIFICATION.md  # Re-simulation inside Qucs-S, tool notes
│   ├── AI_DESIGN_ASSISTANT.md  # Surrogate models, inverse design, verification loop
│   ├── DATA_SCHEMA.md          # Inputs and outputs of a dataset row
│   └── PROJECT_WORKFLOW.md     # Step-by-step characterization loop
├── scripts/
│   └── README.md       # Code availability
└── README.md
```

## Data availability

The numerical design-space datasets, the trained surrogate models and the generation / verification / AI code are **private research assets** and are not included in this repository. Public material is limited to schematics, analysis setups, methodology descriptions and aggregate information about the size and verification of the work. Access for collaboration or review can be discussed on request.

## Research direction

The work moves from systematic, reproducible RF circuit dataset generation to data-driven design: comparing topologies and passive-component models, quantifying process-corner sensitivity, and using surrogate models to propose designs that are always confirmed by circuit simulation.

This project complements my separate 28 GHz SiGe PA thesis and continuing research, which includes full-chip layout, physical verification, post-layout EM-aware simulation and uncertainty-aware optimization. See the [current thesis research](https://aryanaditta.github.io/academic/research.html#pa28) for the corrected thesis-stage checkpoint and continuing-research results.

## Note

All material shown here is **simulation-based** (schematic level, no layout parasitics or EM models). Nothing in this repository should be interpreted as fabricated- or measured-silicon performance unless explicitly stated otherwise.

## Author

**Arian Rahman Aditta**  
B.Sc. Engineering in Electronics and Communication Engineering, KUET  
Research interests: RF/mmWave IC design, analog/RF IC design, RFIC design automation, SiGe BiCMOS front-end circuits and ML-assisted hardware design

[Academic Website](https://aryanaditta.github.io/academic/) · [CV](https://aryanaditta.github.io/academic/Arian_Rahman_Aditta_CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=Id4ByyUAAAAJ&hl=en)
