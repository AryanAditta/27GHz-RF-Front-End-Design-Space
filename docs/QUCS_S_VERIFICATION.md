# Verification Inside Qucs-S

The dataset is produced by an automated ngspice/Xyce flow. To make sure it reflects what a designer would see in the actual design environment, designs were also re-simulated inside **Qucs-S 25.2** itself.

## Procedure

For each design:

1. The original Qucs-S schematics (small-signal testbench, amplifier skeleton, large-signal testbench) are copied and only the design values are filled in: bias voltages, supply, multipliers, Lg, RF choke and the four matching values. Topology, sources, probes and analyses are unchanged.
2. The small-signal schematic is opened in the Qucs-S window and simulated with **ngspice** (S-parameters and noise).
3. The large-signal testbench is opened in Qucs-S and simulated with **Xyce** harmonic balance (27 GHz source, drive sweep).
4. The datasets written by Qucs-S are parsed and compared with the scripted results.

Runs are automated: several Qucs-S windows run in parallel, each with its own working directory, and the simulate command is sent directly to each window so the procedure does not depend on desktop focus.

## Scope and agreement

- A curated reference subset of **160 designs (40 per topology)**, including the hand-designed references, plus several hundred additional designs (over 500 ideal-model designs in total).
- Gain, NF, NFmin, S11, S22 and DC current agree with the scripted flow to numerical precision in every design.
- OP1dB agrees within 0.1 dB whenever the plain Qucs-S drive sweep converges around the 1 dB point. Where Xyce leaves a convergence gap in the plain sweep, OP1dB is reported from the gap-filled scripted run and marked as not confirmed by Qucs-S alone.

## Practical notes for Qucs-S 25.2 users

Issues found along the way, with workarounds:

- **Library paths containing `\n`:** a Windows path such as `...\libs.tech\ngspice\models\...` in an include-script block is read with `\n` as a line break, which breaks the netlist. Writing the path with forward slashes avoids it.
- **Saved outputs of ngspice S-parameter runs:** only the variables defined in the NutmegEq block are saved to the dataset; quantities that are only plotted (e.g. NF, NFmin, raw S-parameters) must be added to the NutmegEq block to be saved.
- **Command-line simulation:** `qucs-s --run` uses a short fixed timeout and was not usable for long harmonic-balance sweeps; simulation from the Qucs-S window was used instead.
- **Simulator choice:** the selected simulator (ngspice / Xyce) is a global setting remembered between sessions; small-signal testbenches must be run with ngspice and harmonic-balance testbenches with Xyce.
- **Stability equations:** when writing Rollet's k in a NutmegEq block, check the determinant term Δ = S11·S22 − S12·S21; a typo such as S12·S22 silently changes k and μ.
