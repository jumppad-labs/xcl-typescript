---
created_date: "2026-11-20"
document_status: draft
project: xclconfig
spec: 20261110084722-9e301981-typescript-sdk-reference
plan: 20261110084722-9e301981-typescript-sdk-reference
---

# Every public name documented, and the API published with each release

Every name `xcl-lang` exports now has a complete doc comment, with its parameters, return value and the errors it throws. A pull request that adds an undocumented public name fails its checks, naming it. Each release attaches the package's API as reference data to its GitHub release and tells xcl.dev, so the TypeScript reference on the site follows releases. The README links the reference and the new guide.

> Derived from project xcl (jumppad-labs/xcl), spec/plan 20261110084722-9e301981-typescript-sdk-reference. See the project-level record for the full feature.

## What changed in this repo

- **`.github/scripts/api-reference.mjs`** (new) and its `node:test` suite. The script reads the package through TypeDoc 0.28.20 and markdown-it 14.3.3, both exact-pinned dev dependencies and neither a runtime dependency. It has two modes:
  - `--check` lists every public name or member with no doc comment.
  - `--out` writes the reference data: signatures from the compiler, rendered descriptions, parameters, returns, `@throws {@link}` errors, members (inherited included), overloads, and merged value-and-type names.
- **Doc comments.** `@param`, `@returns` and `@throws {@link X}` tags were added across `src/`. Comment lines only: the emitted JavaScript is unchanged.
- **`test.yml`** gained a `check-docs` job, required by `test / result`. `make check-docs` runs the same check locally.
- **`release.yml`**
  - A `reference` job generates the data for the tag, and `publish` waits on it.
  - `github-release` attaches `xcl-lang-<version>-reference.json`.
  - `dispatch-website` sends `xcl-typescript-release` to xcl-website.
- **`README.md`** links the guide and reference on xcl.dev, and says the reference follows releases. This README change was not in v0.1.2 or v0.2.0 and ships with the next release.

## Why

The site's TypeScript reference is generated from the package, so its accuracy depends on complete doc comments and on each release publishing its API. The check keeps the documentation complete, and the release asset keeps the site in step with no hand edits.
