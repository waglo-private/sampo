---
cargo/sampo: minor
cargo/sampo-core: minor
cargo/sampo-github-action: minor
---

`tag_format` and `short_tags_format` take a new placeholder, `{package_unscoped_name}`: the package's name without its npm scope, so `@scope/foo` is tagged `foo-v1.2.3`.
