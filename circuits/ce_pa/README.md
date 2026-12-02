# Common-Emitter Power Amplifier (CE PA)

27 GHz single-HBT common-emitter power-amplifier branch implemented with the **IHP SG13G2 SiGe BiCMOS Open PDK**.

This branch is used for systematic circuit-level design-space generation rather than presentation of one optimized operating point. The public repository shows the topology and simulation workflow; the numerical dataset remains private.

## Design variables

The design space varies the HBT bias condition, device multiplier, collector RF choke and supply voltage; the input/output matching-network values are tuned for each design point while retaining the common-emitter topology (all inductors ≥ 35 pH, matching capacitors ≥ 35 fF).

## Characterization workflow

1. Verify the DC operating point and active-device bias condition.
2. Run small-signal analysis for S-parameters, forward gain, input/output matching, noise quantities where required and stability.
3. Verify the matching networks around the 27 GHz design frequency.
4. Run large-signal harmonic-balance simulation over the RF drive sweep.
5. Post-process the fundamental voltage/current quantities in Python to determine RF input/output power and compression behavior.
6. Retain only validated parameter-response pairs in the private topology dataset.

## Circuit topology

The schematic below shows the common-emitter PA skeleton used as the basis for parameterized designs.

![Common-Emitter PA skeleton](figures/Common%20Emitter%20Skeleton.png)

## Small-signal analysis setup

The small-signal environment is used for RF gain, S-parameter, matching, noise and stability characterization around the design frequency.

![Common-Emitter PA small-signal analysis](figures/Common%20Emitter%20Small%20Signal%20Analysis.png)

## Large-signal analysis setup

The large-signal testbench is shared by all four amplifiers: a Norton RF source at 27 GHz (current source with 50 Ω), current/voltage probes at the input, output and supply, the amplifier as a subcircuit and a 50 Ω load, driven by a harmonic-balance simulation with a parameter sweep of the drive level. The [Cascode PA page](../cascode_pa/) shows this testbench. For the CE PA the subcircuit is the common-emitter skeleton above. Fundamental and DC voltage/current quantities are processed in Python for input/output power, PAE and output P1dB.

## Current status

The CE PA design space has been generated with both the ideal and the PDK-based passive models, and a reference subset has been re-simulated inside Qucs-S. See [docs/METHODOLOGY.md](../../docs/METHODOLOGY.md).

## Data policy

The corresponding design-space table contains circuit parameters and validated RF responses, but the numerical dataset is **not publicly released** in this repository.

> All material shown here is simulation-based and should not be interpreted as fabricated- or measured-silicon performance.
