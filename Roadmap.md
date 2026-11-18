# Roadmap

Milestones are ordered so each one leaves something demonstrable. Every ticket is
an issue; every issue sits on the project board and names the tickets that block it.

| Milestone | Deliverable | Exit criterion |
|---|---|---|
| **M0 — Foundation** ✔ | Workspace, gates, docs, wiki | CI green on `main`; ten crates compile natively and for `wasm32` |
| **M1 — Physics core** | Flux/range tables, 2-D DDA builder, L0/L1 forward model, Poisson simulator, oracle parity | Traversal opacity matches analytic chords; MC counts agree with λ by χ² |
| **M2 — Reconstruction** | A1–A4 plus Fisher/Laplace error bars | All four reconstruct the default scene with convergence tests and benchmarks |
| **M3 — Detection** | A6 scan, exact LRT, Asimov, LEE, nuisance profiling, A8, A11 | Global false-positive rate at 3σ within ±20% of nominal over 10⁴ toys |
| **M4 — Inference & design** | A7 MCMC + evidence, A9 placement, A10 visibility | Posterior coverage at stated rate; greedy beats manual placement on time-to-5σ |
| **M5 — Web experience** | ComputeBus, Observatory 2D, Detect/Design tabs, URL codec, PWA | Slider updates within budget; a URL reproduces its universe exactly |
| **M6 — Hardening** | A11y, payload budgets in CI, calibration report, Pages deploy | Published site within every §1.5 budget at £0/month |

## Dependencies, in words

M1 must land before any solver: every later milestone consumes `L` and `λ`. With
`L` and `λ` in place, M2 and M3 proceed in parallel; M4 needs M3's templates; M5
depends on a stable façade, not on M4.

## What is deliberately not planned yet

The design spec's §6–§14 (offline tooling, front end, assets, CI, testing,
roadmap, risks, layout, appendices) are listed in its table of contents but not yet
written. This roadmap derives from §1–§5 and will be revised when the spec is
completed — notably the exact contents of the asset and hosting sections.

Full detail: `docs/ROADMAP.md` and the [project board](https://github.com/users/JoeyHammoth/projects).

> **Status update (18 November 2026).** The design specification is complete: v0.2 writes §6–§14, so every section in its contents list now has a body — offline tooling and the Python oracle, front-end design, assets and scenarios, build and hosting, testing and calibration, the roadmap, the risk register, repository conventions and the appendices. Read it at [`source/UMBRA_DESIGN_SPEC.md`](https://github.com/JoeyHammoth/project-umbra/blob/main/source/UMBRA_DESIGN_SPEC.md).
>
> Milestone **M0 (Foundation)** is finished: the ten-crate workspace, the CI gates, the documentation and the project board all exist, and CI is green on `main`.
