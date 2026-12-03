# Changelog

All notable changes to Arlecchino. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- GUI: a dependency classpath field in the Decompile tab (#14, thanks @haseemajaz).
- Release archives for Linux, Windows and macOS (arm64, x86_64), built by CI (#16, #18).
- CI builds and tests every push and pull request (#15) and checks formatting (#29).
- Arch Linux PKGBUILD (#7).
- README screenshots, and Russian and German translations of the README (#9).

### Changed
- Compiles against midp-rt before trying FreeJ2ME (#5).
- midp-rt and the test fixtures are marked as vendored (#8).
- The whole tree is formatted with `cargo fmt` (#29).
- Contributions are licensed under Apache-2.0 (section 5 of the license);
  the Contributor License Agreement is gone (#31).

### Fixed
- `semdiff` treats a class's static initializer as its own method (#6).
- `java -cp` uses the platform's classpath separator, so Windows works (#17).

## [2.0.0] — 2026-11-24

The Rust rewrite: the Python version is replaced by a single binary.

### Added
- `port-rust` translates a decompiled Java ME game into a Rust crate on the
  `jrt` runtime; translated frames match the midp-rt reference.
- Readable names from Sporeflower-format `.map` files; Sporeflower as a
  decompiler engine.
- Optional model-assisted `ai-fix`, `ai-rename` and `ai-annotate`
  (off by default).
- A Linux x86_64 release archive.

### Changed
- midp-rt: deterministic input by tick number; the canvas follows
  `--resizableDevice`.
- English sources and documentation; test corpora come from
  `ARLECCHINO_CORPUS` and `ARLECCHINO_SMOKE_JAR`.

## [python-v1.0] — 2026-07-19

The first version, in Python: a meta-decompiler that runs several Java
decompilers on one `.jar`, merges the best compilable result and checks it
by behaviour, plus a toolkit for porting Java ME games to the desktop.

[Unreleased]: https://github.com/wehrwolfmann/arlecchino/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/wehrwolfmann/arlecchino/releases/tag/v2.0.0
[python-v1.0]: https://github.com/wehrwolfmann/arlecchino/tree/python-v1.0
