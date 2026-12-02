# Code Availability

The project is driven by a private Python code base that covers:

- netlist generation from the reference topologies (ngspice and Xyce)
- matching-network tuning under design rules
- design-space sampling and batch simulation with acceptance checks
- harmonic-balance post-processing (Fourier-domain power extraction, OP1dB, PAE) and convergence-gap repair
- automated re-simulation inside Qucs-S
- surrogate modelling, inverse design, active learning and the local design interface

The code is **not published**, as it would allow the private datasets to be regenerated. The methodology is documented in [docs/](../docs/). Access for collaboration or review can be discussed on request.
