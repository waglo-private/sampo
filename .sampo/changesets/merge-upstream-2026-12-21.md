---
cargo/sampo: minor
cargo/sampo-core: minor
cargo/sampo-github-action: minor
cargo/sampo-github-bot: patch
---

Merged upstream bruits/sampo up to 2026-12-21: `mirrored` package groups (the npm platform packages now follow `cargo/sampo` and are published by Sampo itself, after `scripts/assemble-npm-binaries.sh` places their binaries), `sampo distribute` (Homebrew, AUR, S3), and the fixes to grouped dependents, inherited versions and Forgejo releases. The fork's additions are kept, among them the `{package_unscoped_name}` tag placeholder.
