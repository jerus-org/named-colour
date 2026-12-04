# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**named-colour** is a small Rust library of named colours and their hex codes:
enums that return a hex code string for a colour, and helpers to show an RGB
colour as decimal or hex. It ships one crate, `named-colour`, to crates.io.

## Architecture

```
crates/named-colour/
├── src/
│   ├── lib.rs        # crate docs and public interface
│   ├── basic.rs      # the `Basic` enum of 16 basic colours
│   ├── to_hex.rs     # the `ToHex` trait
│   └── ext/          # extended shades, one enum per main colour, and the macros
│                     #   that build them (feature `extended`, on by default)
└── release.toml, release-hook.sh
```

- `deny.toml` (workspace root) is the single source of truth for advisory
  ignores and license policy.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and the crate's `CHANGELOG.md` are generated from the Conventional
  Commit titles: do not edit them.

## Development commands

```bash
cargo fmt --all -- --check                              # rustfmt.toml: max_width 100
cargo clippy --all --tests --all-features -- -D warnings
cargo test --workspace --all-features
cargo test --doc
cargo test --doc --no-default-features
cargo audit -D warnings
cargo msrv verify    # workstation tool
```

## Repository-specific rules

- Edition 2021. `rust-version` is 1.75: keep it in step with `min_rust_version`
  in `.circleci/config.yml`.
- The crate-level doc examples in `lib.rs` differ with the `extended` feature, so
  run the doc tests with the default features and with `--no-default-features`.
  `#![warn(missing_docs)]` is on: document every public item.
- Tag prefix: crate `named-colour-v<VERSION>`. `release.toml` consolidates the
  release commits and signs the commit and tag.
- A release rewrites the `named-colour = "x.y.z"` and
  `named-colour = { version = "x.y.z", ...}` version text in
  `crates/named-colour/README.md` and `crates/named-colour/src/lib.rs`: do not
  edit those version strings by hand.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate). Release calculates versions before an approval gate, then
`toolkit/release_crate` and `toolkit/release_prlog`. A pull request runs
`verify_commit_signatures`, which reads `pcu.toml` from `main`.
