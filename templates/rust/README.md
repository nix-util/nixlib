# Rust template

My preferred starter template for a new Rust project.

## Toolchain

Auto-configured Rust toolchain off the latest stable relase using [oxalica/rust-overlay]. Run
`nix develop` to get started.

## CI

[`cargo clippy`] and [`cargo test`] run on each pull request. [`cargo doc`] runs and deploys to
Github pages on each push to `main`.

## Sandboxing

Provides an [opencode sandbox], pre-configured for local development using [unsloth desktop].

[oxalica/rust-overlay]: https://github.com/oxalica/rust-overlay

[`cargo clippy`]: ./.github/workflows/clippy.yml
[`cargo test`]: ./.github/workflows/tests.yml
[`cargo doc`]: ./.github/workflows/doc.yml

[opencode sandbox]: https://github.com/OpencodeSandbox/opencode-sandbox
[unsloth desktop]: https://github.com/unslothai/unsloth
