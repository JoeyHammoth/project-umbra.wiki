# UMBRA — An Interactive Muon-Tomography Observatory

Cosmic-ray muons image the inside of large structures: stone absorbs them far more
than air, so a hidden chamber shows up as an excess of muons from that direction.
UMBRA makes that an instrument you can drive — build a pyramid, hide a chamber,
place detectors, reconstruct the density, and decide with real statistics whether
the void is there and where the next detector belongs.

Everything runs in the browser. Static hosting, no accounts, no backend, £0/month.

**Status:** scaffold. Workspace, gates, docs and the compute contract exist; the
physics and algorithms are filed as tickets on the [roadmap](Roadmap).

## Start here

| Page | What you get |
|---|---|
| [Architecture](Architecture) | Layers, crate graph, task graph, Rust ↔ TypeScript contract, budgets |
| [Physics Model](Physics-Model) | The forward model, constants, fidelity levels and approximations |
| [Algorithm Portfolio](Algorithm-Portfolio) | A1–A13: what each method buys, and its status |
| [Roadmap](Roadmap) | Milestones M0–M6 with exit criteria |
| [Development Setup](Development-Setup) | Toolchains, commands, CI |
| [Contributing](Contributing) | Branch/commit/PR conventions and gates |
| [Glossary](Glossary) | The vocabulary used in code, issues and the UI |
| [Decision Log](Decision-Log) | ADRs and why the rejected options were rejected |

## The one-paragraph physics

A detector counts muons per direction. A muon survives a path only if its energy
exceeds the minimum needed for the opacity it crosses, `X = ∫ρ dl`. A cavity lowers
`X`, lowers that threshold, and raises the count. So the measurement is a *ratio*
of void length to total path length — which is why small cavities are effectively
invisible, why exposure is measured in weeks, and why the interesting question is
always "is this excess real?" rather than "what does the picture look like?".

## Sources

The design specification is `source/UMBRA_DESIGN_SPEC.md` (v0.1 draft: §1–§5 are
written, §6–§14 are listed but not yet authored). The original CT lab that seeded
the ray-integral picture is preserved in `source/ctlab`.
