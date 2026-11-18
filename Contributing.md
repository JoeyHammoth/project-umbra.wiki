# Contributing

## The shape of the work

Issues are **tracer-bullet slices**: a narrow path through every layer it touches,
demonstrable on its own, sized to one session. Each issue names what blocks it, so
the frontier is whatever has no open blockers.

Branches: `<type>/<issue>-<slug>` — `feat/12-2d-dda-traversal`.
Commits: conventional and imperative — `feat(forward): build CSR path lengths with 2-D DDA`.

## Before opening a PR

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cd web && npm run build
```

Numeric work also needs: a kernel test with boundary cases, an oracle parity test
when a reference value exists, the adjoint identity for any new linear operator, and
a `criterion` benchmark if the kernel is on an interactive path.

## House rules

1. No science in the façade. `umbra-wasm` marshals; algorithms live where they can
   be tested natively.
2. Respect `core ← physics ← forward ← {recon, stats, infer, design, vis} ← wasm`.
3. Determinism: every draw comes from `H(sceneKey, taskKind, index)`. Run-to-run
   variation is a bug; a URL that does not reproduce its universe is a bug.
4. No panics across the boundary: return `Result`, map to the discriminated union.
5. Budget the bytes. Check the gzip budgets before adding an eager dependency.

## PR description

State acceptance criteria copied from the ticket, evidence that the claim is true
(test output, benchmark delta, screenshot), and whether the merge is a one-way or
two-way door. `CONTRIBUTING.md` has the full checklist.
