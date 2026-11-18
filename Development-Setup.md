# Development Setup

## Toolchains

| Tool | Version | For |
|---|---|---|
| Rust | stable, pinned by `rust-toolchain.toml` | compute core |
| `wasm32-unknown-unknown` | — | `umbra-wasm` |
| Node.js | 20+ (22 in CI) | front end |
| `wasm-bindgen-cli` | matches the crate | local wasm bundles |
| Python | 3.10+ | oracle and table generation |

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli
```

## Everyday commands

```bash
cargo test --workspace
cargo run -p umbra-cli
cd web && npm install && npm run dev

# the gates CI runs
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cd web && npm run build
```

## Layout

```text
crates/   Rust compute core
web/      React + TypeScript front end (contract in src/compute/protocol.ts)
docs/     architecture, physics, algorithms, roadmap, ADRs
source/   the design spec and the original CT lab — reference only, never imported
```

## CI

Two jobs on every push and PR:

1. **Rust gates** — `fmt --check` → `clippy -D warnings` → `test --workspace` →
   release build of `umbra-wasm` for `wasm32-unknown-unknown`.
2. **Web build** — Node 22 → `npm install` → `tsc --noEmit && vite build`.

Gates are not advisory. If a gate fails, fix the cause; never the assertion, and
never with an allow attribute.

Full detail: `docs/DEVELOPMENT.md` in the repository.
