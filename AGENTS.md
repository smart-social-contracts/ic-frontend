# Agent rules

- **Size:** max 53 files and 10,419 lines of code in the whole repo. Files are all files in git. Lines are code and tests, without blank lines, comments, lockfiles and generated files.
- **Tests:** `cargo test --all-targets --no-fail-fast`, `cargo test --doc`, `cargo fmt --all -- --check` and `cargo clippy --tests --benches --keep-going -- -D warnings`.
