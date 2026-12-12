# Contributing to Arlecchino

Thank you for wanting to help.

## How to propose a change

1. Bugs and ideas: open an issue and describe what you saw and what you expected.
2. Code, documentation or translations: fork the repository, create a branch
   from `main`, keep the change focused, and open a pull request against
   `main`. Say what the change does and why.
3. If your change touches code, run the existing tests (`cargo test`) and format it
   (`cargo fmt --all`; CI checks it) before you open the pull request.

## Running CI locally

Before you push a change to the build, the dependencies (`Cargo.toml`,
`Cargo.lock`, `midp-rt/`, the `setup` downloads) or `.github/workflows/ci.yml`,
run `scripts/ci-local` (needs `podman`). It runs the Linux jobs of `ci.yml`
(Formatting, and Build and test) in a clean Ubuntu container that looks like
the GitHub runner: the `run:` steps verbatim, the JDK the workflow pins, Rust
stable, your working tree read-only. A green `cargo test` on your machine is
not enough: the first CI run failed because the runner's default JDK was newer
than the local one. The Windows and macOS builds are checked on GitHub only.
`scripts/ci-local --help` lists the options; the build cache lives in
`~/build/ci-local-arlecchino` (`CI_LOCAL_DIR`), and `scripts/ci-local --clean`
removes it.

## License

Arlecchino is licensed under the [Apache License 2.0](LICENSE). By sending a
pull request you agree that your contribution is licensed under it as well
(section 5 of the license). You keep the copyright in your work; there is
nothing to sign.
