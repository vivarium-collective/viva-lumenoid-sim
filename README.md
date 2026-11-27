# viva-lumenoid-sim

[![CI](https://github.com/vivarium-collective/viva-lumenoid-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/vivarium-collective/viva-lumenoid-sim/actions/workflows/ci.yml)

The **simulator** for [viva-lumenoid](https://github.com/vivarium-collective/viva-lumenoid) —
a coarse-grained collagen IV basement-membrane network (clean-room process-bigraph
port of the AICS-Lumenoids "Basement membrane v1" spec) with Tyssue vertex-model
coupling — extracted into its own repository so studies can pin a specific
simulator version for reproducibility, and so the processes/composites can be
reused independently of the investigation.

It installs as the **`viva_lumenoid`** package (name unchanged on purpose, so
study `composite:` dotted paths resolve without edits).

## What it provides

- **Processes**: `CollagenNetworkProcess`, `StagedStretchController`,
  `BasalAdhesion`, `LammpsTyssueCoupling`, `TissuePrismProcess`,
  `TurnoverShapeProcess`.
- **Composites** (`composites/`): 14 config-driven composites over 3 shared
  spec builders (collagen network / LAMMPS model / Tyssue EPTM) — stage sweeps,
  connectivity/bending/porosity sweeps, actomyosin cortex, coupled lumenoid,
  tissue prism, 2D/3D Tyssue monolayers, turnover-shape.
- **Visualizations**, Simularium export, run drivers, and figure helpers.

## Install

```bash
# compute core (process-bigraph + numpy + plotly/matplotlib + simulariumio)
pip install "viva-lumenoid-sim @ git+https://github.com/vivarium-collective/viva-lumenoid-sim.git@0.1.0"

# with the genuine engines (LAMMPS collagen/actomyosin) and/or Tyssue:
#   pip install "viva-lumenoid-sim[engines,tyssue-serve] @ git+…@0.1.0"
# with the study framework (workbench dashboards + discovery-engine):
#   pip install "viva-lumenoid-sim[workspace] @ git+…@0.1.0"
```

## Core is framework-free

`import viva_lumenoid` imports only `process_bigraph` + numpy (+ plotly/matplotlib/
simulariumio for viz) — no `vivarium-workbench`, `viva-discovery-engine`, or
`viva-superpowers`. `composite_generator` and the `Visualization` base class are
imported from `process_bigraph` directly. The genuine engines (LAMMPS via
`viva-lammps`/`pbg_lammps`, Smoldyn, Tyssue) are imported **lazily** and live in
the `[engines]` / `[tyssue-serve]` extras; the framework lives in `[workspace]`.
CI asserts the core import pulls zero framework.

## Provenance

Extracted from `viva-lumenoid` with `git filter-repo` (package + tests, full
history preserved). The investigation repo depends on this package pinned by git
tag and records the pin in every `study.yaml` (`simulator: {package, ref,
registry}`), so each run is reproducible against the exact simulator version.
