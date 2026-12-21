# =============================================================================
# kit-rust: estate CI toolchain image for kit-fj rust quality gates.
# Everything the rust-kit gate needs at run time. A job's only network
# dependency is crates.io (the ecosystem; supply-chain covered by cargo-vet).
# Base digest-pinned; tool versions pinned to crates.io latest at bake time.
# Bump = deliberate: edit the pins, rebuild, verify against the pilot cohort.
# =============================================================================
FROM catthehacker/ubuntu:act-latest@sha256:a885eaefeb10d9db35910b6932bdb3d9d03137956d24460974df78d753a9c5f8
USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH

# Rust: pinned stable (matches the workstation toolchain) + gate components
# + the wasm and embedded lanes (kit inputs: wasm, wasm-targets, embedded)
RUN curl --retry 5 --retry-all-errors -sSf https://sh.rustup.rs \
      | sh -s -- -y --no-modify-path --default-toolchain 1.100.1 --profile minimal \
 && rustup component add clippy rustfmt llvm-tools-preview \
 && rustup target add wasm32-unknown-unknown wasm32-wasip1 thumbv7em-none-eabihf

# Gate tools, pinned (crates.io latest at bake time 2026-12-19)
RUN cargo install --locked --version 0.22.3 cargo-deny \
 && cargo install --locked --version 0.10.5 cargo-vet \
 && cargo install --locked --version 0.10.1 cargo-machete \
 && cargo install --locked --version 0.6.48 cargo-hack \
 && cargo install --locked --version 0.9.4 cargo-llvm-cov \
 && cargo install --locked --version 0.9.154 cargo-nextest

# Link speed: mold for the GNU linux target (target-scoped; wasm/embedded unaffected)
RUN apt-get update && apt-get install -y --no-install-recommends mold \
    && rm -rf /var/lib/apt/lists/* \
 && ln -sf /usr/bin/mold /usr/bin/ld.mold \
 && mkdir -p "$CARGO_HOME" \
 && printf '[target.x86_64-unknown-linux-gnu]\nrustflags = ["-C", "link-arg=-fuse-ld=mold"]\n' > "$CARGO_HOME/config.toml"

# sccache client (INERT by default: no RUSTC_WRAPPER default — enable per-wave via
# env RUSTC_WRAPPER=sccache SCCACHE_SERVER_ADDR=tcp://192.168.0.120:4226 when the
# shared server is trusted for the wave)
RUN cargo install --locked --version 0.22.0 sccache

# System deps the gate scripts and provision step expect
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3-yaml pkg-config libasound2-dev libfontconfig1-dev \
    && rm -rf /var/lib/apt/lists/*
