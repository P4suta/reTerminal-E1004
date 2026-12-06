FROM rust:1.100.0-bookworm@sha256:75d26c23c24cc6ea1cdabf0714a6bff8fd7bf3248716043fd7ae86dac7f41b94

ENV CARGO_BUILD_JOBS=2
RUN cargo install --locked kani-verifier --version 0.68.0 \
    && cargo kani setup \
    && cargo install --locked cargo-mutants --version 27.1.0 \
    && cargo install --locked cargo-fuzz --version 0.13.2 \
    && rustup toolchain install nightly-2026-08-21 --profile minimal --component miri,rust-src

WORKDIR /work
