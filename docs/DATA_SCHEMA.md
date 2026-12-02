# Dataset Schema

Each dataset row is one circuit configuration and its validated simulated response. The schema is described here; the data itself is private.

## Inputs (design variables)

- supply voltage
- bias voltage(s) of the common-emitter (and common-base) device
- HBT multiplier(s) / device sizing
- emitter degeneration inductance (LNAs)
- RF choke inductance
- input matching inductance and capacitance
- output matching inductance and capacitance
- passive-component model (ideal or PDK-based)

## Outputs (simulated responses)

- **At 27 GHz, typical corner:** forward gain, NF, NFmin, input/output return loss, Rollet k and μ, DC collector current
- **Bandwidth and in-band (24.25–27.5 GHz):** 3 dB gain bandwidth, return-loss bandwidth, minimum in-band gain, gain flatness, maximum in-band NF
- **Stability:** minimum k and μ over a wide band
- **Process corners:** gain and NF in the best- and worst-case corners, worst-corner gain and NF
- **Large signal (27 GHz source):** output and input P1dB, maximum output power, maximum PAE, small-signal DC power, number of converged drive steps
- **Provenance:** reference design or generated, design-rule corrections applied, whether the design was verified inside Qucs-S

Column names, units and extraction definitions are fixed per dataset version.
