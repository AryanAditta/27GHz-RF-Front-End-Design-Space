# AI Design Assistant

A local, interactive design tool built on the verified design space. It turns a specification into amplifier designs that are **confirmed by circuit simulation** before they are reported. (The tool, its code and its trained models are private.)

## Architecture

```mermaid
flowchart LR
    S[Specification<br/>e.g. gain ≥ x, NF ≤ y, OP1dB ≥ z,<br/>worst-corner limits, bandwidth] --> P[Surrogate models<br/>instant predictions + uncertainty]
    P --> Q[Inverse design<br/>search of up to 400,000 candidates,<br/>probability of meeting every constraint]
    Q --> T[Matching tuned exactly<br/>fixed topology, design rules]
    T --> V[Full verification<br/>ngspice + corners + stability + Xyce HB]
    V --> R[Verified designs, report,<br/>Qucs-S project export, datasheet]
    V --> D[(Verified data)]
    D --> P
```

## Components

- **Surrogate models.** For each topology and each output (gain, NF, NFmin, OP1dB, PAE, output power, DC current, match, stability, bandwidth, in-band and worst-corner metrics), several model families are compared with repeated k-fold cross-validation (Gaussian processes, gradient-boosted trees, extra-trees, neural networks, polynomial regression). The best family is kept as an ensemble whose spread gives an uncertainty. A separate classifier predicts whether a design will pass the acceptance checks. Inputs are the device-level design variables only; matching values are recomputed exactly for every design.
- **Inverse design.** A dense grid of candidate designs is scored by the probability of meeting every constraint of the specification and ranked by the chosen objective; a diverse top set is selected. If a specification is out of reach, the tool explains which constraint limits it.
- **Simulation-in-the-loop verification.** Every proposed design is re-tuned and simulated with the full flow (small signal, process corners, wide-band stability, harmonic balance) before it is shown. Verified designs are added back to the training data.
- **Active learning.** Unattended rounds simulate the designs the models are least certain about and designs on the predicted Pareto fronts, measure the out-of-sample prediction error, and retrain.
- **Two passive models.** The tool offers both the ideal and the PDK-based passive model.

## Interface

A local web interface provides: the live circuit schematic of each design; design from specification; interactive exploration with sliders (instant prediction plus optional live re-tuning and small-signal simulation); trade-off plots with Pareto fronts; parameter-sensitivity analysis; model-accuracy views; and export of any design as a ready-to-open Qucs-S project or a PDF datasheet.

## Accuracy (aggregate)

Cross-validated prediction accuracy on held-out designs is R² ≈ 0.99–1.00 for gain, 0.95–1.00 for noise figure and 0.96–0.99 for OP1dB, depending on topology and passive model. The reported cross-validated R² reaches 0.999 (the ranges above are rounded). Across the 24 evaluated specification proposals, 24/24 met their specifications in full circuit simulation, with prediction errors typically below 0.1 dB for gain and NF. These are evaluated cases, not a guarantee of feasibility for arbitrary specifications.
