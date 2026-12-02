# Methodology

How a design point becomes a verified dataset row. Numerical ranges, thresholds that are specific to the private dataset and all code are intentionally not published.

## 1. Reference designs

The work starts from a set of hand-designed reference circuits for each topology, created and validated in Qucs-S. Their schematics (shown under `circuits/`) define the fixed topology of every later design: transistor arrangement, bias network, RF choke and decoupling, and an L-section matching network at the input and output (series DC block → shunt C → series L).

## 2. Design-space sampling

Each topology has a small set of physically meaningful design variables:

| Topology | Varied parameters |
|---|---|
| CE PA | base bias, HBT multiplier, RF choke, supply voltage |
| Cascode PA | CE and CB bias, two HBT multipliers, RF choke, supply voltage |
| CE LNA | base bias, HBT multiplier, emitter degeneration (Lg), RF choke, supply voltage |
| Cascode LNA | CE and CB bias, two HBT multipliers, Lg, RF choke, supply voltage |

Design points are drawn with Latin-hypercube sampling on a manufacturable grid, first around the reference designs and then over a wider region (larger device sizes, wider bias and inductance ranges, supply varied by ±10 %).

## 3. Matching-network tuning (fixed topology)

The matching topology is never changed. For each design point the bare amplifier stage is characterized, and the four matching values (input L/C, output L/C) are tuned to minimize the combined input and output reflection at 27 GHz using a multi-start bounded optimizer on the cascaded ABCD description, subject to the design rules in [DESIGN_RULES.md](DESIGN_RULES.md). The tuned values are then simulated in the full circuit; the optimizer's prediction is never used as a result.

## 4. Two passive-component models

| | Ideal model | PDK-based model |
|---|---|---|
| Matching / choke / Lg inductors | ideal | lossy (finite Q at 27 GHz; the PDK provides no compact spiral-inductor model, so the Q is an explicit assumption) |
| Matching capacitors | ideal | IHP MIM capacitor model incl. series resistance and process variation |
| Stability requirement | k > 1 and μ > 1 at 27 GHz | unconditional stability (μ > 1) from 0.1 to 100 GHz |

The same device design points are simulated with both models, which allows a direct comparison of ideal versus realistic passives (gain, noise figure, stability) on identical circuits.

## 5. Characterization of every design

- **Small-signal and noise (ngspice):** S-parameters, gain, NF, NFmin, input/output match from 0.5 to 40 GHz; values at 27 GHz plus bandwidth (3 dB gain bandwidth, |S11| < −10 dB bandwidth) and in-band metrics over 24.25–27.5 GHz (minimum gain, flatness, maximum NF).
- **Stability:** Rollet k and Edwards–Sinsky μ at 27 GHz and over a wide band (0.1–100 GHz), to catch out-of-band oscillation.
- **Process corners:** typical, best-case and worst-case HBT corners (and MIM capacitance corners for the PDK model); worst-corner gain and NF are recorded.
- **Large signal (Xyce harmonic balance):** a 51-step drive sweep with a 27 GHz source and 5 harmonics through the same Norton-source testbench as the Qucs-S schematics.

## 6. Power extraction

Input, output and DC powers are computed from the complex fundamental and DC Fourier coefficients of the probe voltages and currents at each drive level. OP1dB is the output power at which gain has dropped by 1 dB relative to the lowest-drive gain (interpolated between drive steps); PAE uses the simulated DC supply power at every drive level rather than a fixed bias estimate.

Harmonic balance can fail to converge at some drive levels. Missing steps are filled by additional independent single-point runs with different harmonic orders; if a gap of more than 2 dB in input power remains around the 1 dB point, the design is **rejected rather than extrapolated**. (Curve-fitting the compression with a Rapp model and a transient-simulation fallback were both evaluated and rejected as not accurate enough.)

## 7. Acceptance checks

A design becomes a dataset row only if it is stable (per the model's stability rule), matched at 27 GHz (|S11| and |S22| below −10 dB, except where a design rule forces a compromise, which is flagged), reaches a clean 1 dB compression point, and respects the design rules. Designs that are stable at the typical corner but oscillate in a process corner are excluded from model training. Every rejected candidate is logged with its reason.

## 8. Verification layers

1. Scripted ngspice/Xyce netlists reproduce the original Qucs-S results exactly for the hand-designed references.
2. A curated reference subset (160 designs, 40 per topology) and several hundred additional designs were re-simulated **inside Qucs-S** from the original schematics; see [QUCS_S_VERIFICATION.md](QUCS_S_VERIFICATION.md).
3. Every design proposed by the AI assistant is verified by the full simulation flow before it is reported; see [AI_DESIGN_ASSISTANT.md](AI_DESIGN_ASSISTANT.md).

## Limitations

Schematic-level simulation only: no layout parasitics, EM models of passives, pads or bond wires. The inductor quality factor in the PDK-based model is an assumption. Results are valid inside the explored parameter ranges only.
