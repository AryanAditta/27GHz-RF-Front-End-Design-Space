# Dataset Status

Structured RF design-space datasets have been generated for all four circuit families documented in this repository.

Each sample represents one circuit configuration and its validated simulation response:

```text
circuit parameters -> tuned matching -> simulation / post-processing -> acceptance checks -> dataset row
```

## Scale (aggregate only)

- About 1,100 verified designs with the ideal passive model and about 1,100 with the PDK-based passive model, across the four topologies; most design points exist in both versions.
- A curated reference subset of 160 designs (40 per topology, including the hand-designed reference circuits) verified inside Qucs-S, plus several hundred further designs verified in Qucs-S.
- All designs satisfy the minimum-value design rules (L ≥ 35 pH, C ≥ 35 fF).

The schema is described in [docs/DATA_SCHEMA.md](../docs/DATA_SCHEMA.md).

## Availability

The datasets are **private and are not released in this public repository**, nor are the trained models or the generation code. This directory only documents the dataset component of the project. Access for collaboration or review can be discussed on request.
