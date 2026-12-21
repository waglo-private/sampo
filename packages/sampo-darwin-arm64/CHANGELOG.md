# @bruits/sampo-darwin-arm64

## 0.29.0 — 2026-12-21

### Minor changes

- Merged upstream bruits/sampo up to 2026-12-21: `mirrored` package groups (the npm platform packages now follow `cargo/sampo` and are published by Sampo itself, after `scripts/assemble-npm-binaries.sh` places their binaries), `sampo distribute` (Homebrew, AUR, S3), and the fixes to grouped dependents, inherited versions and Forgejo releases. The fork's additions are kept, among them the `{package_unscoped_name}` tag placeholder.

### Patch changes

- [b854501](https://github.com/waglo-private/sampo/commit/b8545014004325e319e47b50e857a76ea47fbaca) In Python (PyPI) projects, fixed `sampo publish` skipping a package with a `Private :: Do Not Upload` classifier, and `ignore_unpublished` dropping it, when its `pyproject.toml` sets a uv `publish-url`. The package now goes to that index, and Sampo no longer checks public PyPI for its versions. — Thanks @jrandolf!

## 0.23.0 ... 0.28.0 — 2026-11-29

Version bump only, to follow other packages.

## 0.22.0 — 2026-10-09

### Minor changes

- Bumped due to fixed dependency group policy

