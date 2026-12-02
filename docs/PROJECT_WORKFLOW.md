# Project Workflow

The repository is organized around a common characterization loop for each 27 GHz RF amplifier topology.

1. Start from the hand-designed reference schematic of the topology (fixed topology).
2. Sample a design point: bias voltages, device sizing, emitter degeneration inductance, RF choke and supply.
3. Tune the input and output matching values for that point within the design rules (L ≥ 35 pH, C ≥ 35 fF).
4. Verify the DC operating point.
5. Run small-signal and noise characterization (S-parameters, gain, NF, NFmin, match, bandwidth).
6. Check stability at 27 GHz and across a wide band; repeat the small-signal analysis in the process corners.
7. Run the harmonic-balance drive sweep (27 GHz source) and fill convergence gaps where needed.
8. Post-process the Fourier-domain quantities for Pin, Pout, PAE and output P1dB.
9. Apply the acceptance checks; record the validated design-response pair in the private dataset (or log the rejection reason).
10. Repeat systematically across the design space, for both the ideal and the PDK-based passive model.
11. Re-simulate a reference subset inside Qucs-S and compare.
12. Train surrogate models on the verified data and use them for specification-driven design, with every proposed design verified by simulation.

Details: [METHODOLOGY.md](METHODOLOGY.md), [DESIGN_RULES.md](DESIGN_RULES.md), [QUCS_S_VERIFICATION.md](QUCS_S_VERIFICATION.md), [AI_DESIGN_ASSISTANT.md](AI_DESIGN_ASSISTANT.md).
