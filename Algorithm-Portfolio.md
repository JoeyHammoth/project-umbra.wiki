# Algorithm Portfolio

The point is not one solver. It is a family, compared on identical data, with each
method's failure mode visible. ★ marks the distinctive ones.

| ID | Method | Crate | Status |
|---|---|---|---|
| A1 | Transmission EM family (Lange–Carson, OSTR, SPS) | `umbra-recon` | ticket #10 |
| A2 | Nonlinear Poisson MAP, Huber TV, L-BFGS-B | `umbra-recon` | ticket #11 |
| A3 | Opacity inversion + Chambolle–Pock PDHG | `umbra-recon` | ticket #12 |
| A4 ★ | Reference-anchored one-sided sparse deviation (FISTA) | `umbra-recon` | ticket #13 |
| A5 | Plug-and-play with a learned denoiser | `umbra-recon` | stretch |
| A6 ★ | Profile-likelihood scan, Asimov, Euler-characteristic LEE | `umbra-stats` | `asimov_significance` landed; ticket #14 |
| A7 ★ | Analytic-chord MCMC + nested sampling | `umbra-infer` | parameters landed; ticket #18 |
| A8 ★ | Sequential GLR / SPRT, `t_5σ ≈ 25/r` | `umbra-stats` | `time_to_five_sigma` landed; ticket #17 |
| A9 ★ | Asimov utility, greedy submodular placement | `umbra-design` | utility + greedy landed; ticket #19 |
| A10 ★ | Fisher maps, local PSF, Lanczos modes, coverage roses | `umbra-vis` | Fisher diagonal landed; ticket #20 |
| A11 | Laplace covariance, parametric bootstrap, SBC | `umbra-stats` | ticket #17 |
| A12 | Event-level muon Monte Carlo | `umbra-physics` | ticket #23 |
| A13 ★ | Amortised SBI via ONNX | offline | stretch |

## Three families, and why

1. **Classical Poisson reconstruction (A1)** — the lineage baseline. Note the
   terminology: MLEM/OSEM solve *emission* models; muon counts are *transmission*-type,
   decreasing with opacity, so the matching family is ML-transmission.
2. **Regularised nonlinear inversion (A2–A5)** — TV, one-sided sparsity, learned
   priors. A4's constraint "voids only remove material" is the single biggest win for
   anomaly recovery.
3. **Inference and decision (A6–A11)** — is it real (A6, A8), what is it (A7), where
   to look next (A9), what can never be known (A10), how sure are we (A11).

## Shared kernels

Everything reduces to `Lx`, `Lᵀy`, the template-correlated back projection, the
Asimov statistic and the angular blur. That is why the workspace is ten small crates
rather than ten research codes.

## Novelty, stated carefully

Each method exists in the literature. The contribution is one browser-native
platform exposing the chain from physics to calibrated decision to experiment
design, the one-sided prior plus Euler-characteristic trial factors plus
Asimov-utility placement applied to muography, and a transparent comparison.
Verify the literature before publishing the word "first".

Full detail: `docs/ALGORITHMS.md` in the repository.
