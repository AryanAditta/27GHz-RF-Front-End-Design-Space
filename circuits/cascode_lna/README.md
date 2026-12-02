# Cascode Low-Noise Amplifier (Cascode LNA)

27 GHz SiGe HBT cascode LNA implemented in Qucs-S using the **IHP SG13G2 Open PDK**. A common-emitter device with inductive emitter degeneration is stacked with a common-base device, combining low-noise input matching with the gain and reverse isolation of the cascode.

## Baseline topology

![Cascode LNA schematic](figures/Cascode_LNA_Schematic.png)

The topology includes:

- an input L-section matching network (series DC block, shunt C, series L) at the base of the common-emitter HBT;
- inductive emitter degeneration (Lg) for the noise / input-match trade-off;
- separate bias for the common-emitter and common-base devices through resistive feeds with RF bypass;
- a collector RF choke with supply decoupling; and
- an output L-section matching network referenced to 50 Ω.

## Small-signal characterization

![Cascode LNA small-signal analysis](figures/Cascode_LNA_Small_Signal_Analysis.png)

S-parameters, noise figure, minimum noise figure, optimum source reflection and stability factors are evaluated from 0.5 to 40 GHz and read at 27 GHz.

## Large-signal characterization

![Cascode LNA large-signal analysis](figures/Cascode_LNA_Large_Signal_Analysis.png)

Harmonic-balance simulation with a drive sweep (shared large-signal testbench) gives the spectral content at the input, output and supply; output power, PAE and output P1dB are extracted in Python from the Fourier coefficients.

## Design variables

Common-emitter and common-base bias, the two HBT multipliers, emitter degeneration inductance, RF choke and supply voltage; the input/output matching values are tuned for each design point (all inductors ≥ 35 pH, matching capacitors ≥ 35 fF).

## Current status

The cascode-LNA design space has been generated with both the ideal and the PDK-based passive models, including process corners and wide-band stability, and a reference subset has been re-simulated inside Qucs-S. The figures above show an early hand-designed baseline (created before the 35 pH / 35 fF design rules were introduced).

## Data policy

The corresponding parameter-performance table is **private research data** and is not publicly released in this repository.

> All material shown here is simulation-based and should not be interpreted as fabricated- or measured-silicon performance.
