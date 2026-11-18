# Architecture

Static, serverless web app: Rust compute core → WebAssembly, TypeScript front end,
no backend.

## Layers

| Layer | Owns | Must not |
|---|---|---|
| Presentation (React 19) | Layout, controls, narrative, accessibility | Perform numerics |
| Rendering (Three.js, uPlot) | Scene, volume rendering, plots | Own state |
| State (Zustand, URL codec) | Scene, detectors, exposure, UI | Call WASM directly |
| Orchestration (`ComputeBus`) | Scheduling, caching, cancellation | Contain science |
| Compute (Rust → WASM) | Physics, solvers, statistics, design | Touch the DOM |
| Offline tooling (Python, CLI) | Tables, oracle, datasets, benchmarks | Ship to the browser except as assets |

## Crates and the dependency rule

```text
crates/
  umbra-core      grids, CSR operator + adjoint, primitives, RNG
  umbra-physics   flux, CSDA range-energy, scattering, detector, event MC
  umbra-forward   DDA system builder, forward/adjoint, analytic chords
  umbra-recon     A1-A5 solvers
  umbra-stats     A6/A8/A11 scans, Asimov, LEE, SPRT, SBC
  umbra-infer     A7 MCMC and nested sampling
  umbra-design    A9 utilities, greedy placement
  umbra-vis       A10 Fisher, PSF, Lanczos modes, roses
  umbra-wasm      wasm-bindgen facade (marshalling only)
  umbra-cli       native tooling
```

```text
core ← physics ← forward ← {recon, stats, infer, design, vis} ← {wasm, cli}
```

A cycle is a build error, not a design discussion. A helper two siblings need goes
one level lower; there is no `utils` crate.

## Why the browser can do this

The problem is data-starved, not compute-starved. Default 3-D: 64³ voxels, 1–6
detectors, 4–16 k ray cells, 5×10⁵–2×10⁶ non-zeros in `L`. A matvec of that size
is a few milliseconds in WASM. Parallelism is **task-parallel** — MCMC chains,
bootstrap replicates, null toys — so no `SharedArrayBuffer` and no cross-origin
isolation are needed.

## Task graph

`LOAD_TABLES → BUILD_SYSTEM → EXPECTED → SIMULATE → {RECON, SCAN, MCMC, EVENT_MC}`,
with `DESIGN` and `PSF` hanging off the system. Every task has a content key; a
changed node invalidates its descendants; cancellation is checked every ≤5 ms so
the UI stays responsive.

## Budgets (targets, not results)

| Budget | Target |
|---|---|
| Landing JS | ≤ 250 KB gzip (measured now: 70.7 KB) |
| WASM core | ≤ 700 KB gzip |
| Slider → redraw | ≤ 100 ms (2-D), ≤ 400 ms (3-D) |
| Lighthouse a11y | ≥ 95 |

Full detail: `docs/ARCHITECTURE.md` in the repository.
