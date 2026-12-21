# kit-docs

Estate CI image for the `kit-fj-v1` docs gates (`doc-lint` + `spec-audit`).
Node 24 + pinned markdownlint-cli@0.50.1 + python3 + pyyaml. No rust toolchain
(the docs gate doesn't compile Rust).

## Runner wiring

The `hosting01-kit` runner label `kit-docs` points at this image. Callers
select it via `runs-on: kit-docs` in the docs caller workflow.
