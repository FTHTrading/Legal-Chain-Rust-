# Contributing to Legal-Chain

Thank you for contributing to Legal-Chain. All contributions are governed by
the [MIT License](LICENSE) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## Architectural Invariants

1. **Non-Custodial Infrastructure ("Rails, Not Vaults"):**
   Legal-Chain provides sovereign record, evidence, approval, and audit rails.
   Do not introduce omnibus custody, pooled fund-holding, or unlicensed
   broker-dealer execution logic.
2. **Integer-Only Financial Math:**
   All fee, balance, weight, and settlement calculations in Rust (u128 / i128
   and Substrate Balance / Permill integer types) must use checked,
   integer-only arithmetic with explicit rounding and zero floating-point math.
3. **Secret Hygiene & Zero-Emoji Standard:**
   Never commit private keys, seeds, .env files, API tokens, or local
   workstation paths (see [SECURITY.md](SECURITY.md)). Keep README.md, docs,
   commit messages, and PR descriptions strictly free of emojis.

## Pull Request Workflow

1. Fork or branch from main using a descriptive branch name (eat/...,
   ix/..., chore/...). Never push directly to main.
2. Sign all commits with an SSH signing key:
   `ash
   git commit -S -m "type: concise summary"
   `
3. Verify compilation, tests, and workspace formatting locally before opening a
   pull request:
   `ash
   SKIP_WASM_BUILD=1 cargo test --workspace --locked
   `
4. Open a pull request against main, complete the PR checklist, and wait for
   all CI checks (Secret Hygiene Gate, Docs & Governance Hygiene, and
   Rust Workspace Check & Tests) to pass.