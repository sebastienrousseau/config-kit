<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.12] - 2026-12-13

### Fixed

- Synchronize `CITATION.cff` version and release date metadata with `package.json`.

## [0.0.11] - 2026-12-13

### Changed

- Add `.compliance.yml` L3 compliance declaration and update maintainer email
  references to `@users.noreply.github.com`.
- Update SHA-pinned GitHub Actions across `ci.yml`, `publish.yml`,
  `scorecard.yml`, and `security.yml` (`actions/checkout` v7.0.1,
  `actions/setup-node` v7.2.0, `actions/upload-artifact` v7.0.2, and
  `github/codeql-action` v4.39.5).

## [0.0.10] - 2026-11-26

### Fixed

- The tarball checks read npm 12's `npm pack --json` output, an object keyed
  by package name, instead of finding no files and failing every exports
  target. npm 11 and earlier output is unchanged.

## [0.0.9] - 2026-11-16

### Changed

- Synchronize version to 0.0.9 across the config family and merge dependency updates.

## [0.0.8] - 2026-09-10

### Fixed

- Windows: `npm pack` and the `node_modules/.bin` tools are now spawned through
  the shell. Since the CVE-2024-27980 mitigation Node refuses to `execFile` a
  `.cmd` shim directly, so every Windows job failed with
  `spawnSync npm.cmd EINVAL` and took three tarball assertions down with it.
  Appending `.cmd` was not enough; `shell: true` is the supported form.
- Windows: the ESM entrypoint URL is built with `pathToFileURL` rather than
  string concatenation. `"file://" + "D:\\a\\repo\\index.mjs"` is not a
  valid URL.

## [0.0.7] - 2026-09-10

### Added

- Initial release. Extracted from the per-repository suites it replaces, and
  versioned with the rest of the family.
- `runSuite`: packaging, declared-type, resolvability, tarball, layout, SPDX,
  version-coherence and documentation gates.
- Validators for ESLint, Prettier, Stylelint, commitlint, markdownlint, remark,
  Browserslist, TypeScript, semantic-release, Biome, oxlint and Dockerfiles,
  plus a structural fallback that requires a named CI toolchain.
- End-to-end tests that take a conformant package, break one thing, and assert
  the suite fails naming the problem — one per defect found in the 0.0.7 audit.
