# kit-rust

Estate CI toolchain image for the `kit-fj-v1` rust quality gates
(ADR-0035). Everything the rust-kit gate needs at run time — a job's only
network dependency is crates.io (the ecosystem; supply chain covered by
cargo-vet).

## Contents

- rustup + stable 1.100.1 (minimal profile) + clippy, rustfmt,
  llvm-tools-preview
- wasm lanes: wasm32-unknown-unknown, wasm32-wasip1
- embedded lane: thumbv7em-none-eabihf
- gate tools (pinned): cargo-nextest 0.9.154, cargo-deny 0.22.3,
  cargo-vet 0.10.5, cargo-machete 0.10.1, cargo-hack 0.6.48,
  cargo-llvm-cov 0.9.4
- python3 + pyyaml (gate scripts), pkg-config + alsa/fontconfig headers
  (the kit's provision step pre-baked)

## Runner wiring

The `hosting01-kit` runner label `kit-rust` points at this image
(`docker://ghcr.io/wyattau/evergreenimageregistry/kit-rust:1.0.0`). Callers
select it via `runs-on: kit-rust` in the kit-fj caller workflow.

## Bump procedure

1. Edit the pinned versions in `Dockerfile` (toolchain, tools, targets).
2. Bump `version` in `manifest.toml`.
3. Rebuild + push via the registry pipeline (or hosting01 for a preview
   build).
4. Verify against the pilot cohort (salting first: full tier-a gate green,
   no external fetches in the job log) before moving the runner label.
