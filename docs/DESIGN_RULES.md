# Design Rules

Two minimum-value rules keep every design manufacturable as a practical mmWave layout:

| Element | Minimum |
|---|---|
| Any inductor (input/output matching L, emitter degeneration Lg, RF choke) | **35 pH** |
| Matching capacitors (input/output shunt C) | **35 fF** |

## How the rules are enforced

- The matching tuner searches only within these bounds, and the design-space ranges for Lg and the RF choke start at 35 pH, so every newly generated or AI-proposed design satisfies the rules by construction.
- The rules were introduced after an initial generation pass in which the tuner allowed smaller values. All earlier designs were therefore re-checked and corrected retroactively:
  - parameters below the limit were raised to the limit (e.g. Lg → 35 pH);
  - generated designs had both matching networks re-tuned within the new bounds;
  - for the hand-designed reference circuits only the network that broke a rule was re-tuned, and the other network was kept as designed;
  - every corrected design was fully re-simulated (small signal, corners, stability, harmonic balance) and re-judged; designs previously verified in Qucs-S were verified again in Qucs-S with their corrected values.
- A slightly worse match caused purely by a rule is accepted and flagged; designs that became unstable or lost a clean 1 dB point were removed.

## Effect

The rules mainly affect the output matching inductor of the common-emitter stages and the input shunt capacitor and degeneration inductor of the LNAs, which naturally favour very small values at 27 GHz. After correction, almost all designs still meet the −10 dB matching target.
