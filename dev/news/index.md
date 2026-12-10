# Changelog

## blob 1.3.0.9022 (2026-12-08)

### Features

#### ci

- Delete a PR’s head branch once the PR is closed
  (<https://github.com/cynkra/cynkratemplate/issues/169>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/70dc358d85e0353c36d4b9c1eb74d76a9bb1622f>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/37d2545ac3d2d69e969fad0adef8b1fb8091fc20>

#### ci

- Build the source tarball once per check run, check that file, and
  upload it (<https://github.com/cynkra/cynkratemplate/issues/162>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/68604c08be50ce55d9323a04535c58e20ce48e2f>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/ee5718efe69e314135d41a132bfaeead3170a426>

#### ci

- Render the README by default, with `false` to opt out
  (<https://github.com/cynkra/cynkratemplate/issues/153>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/c2f5a4897aefe3c549aa0339dd8f2e6eb264c164>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/e6b4366b39e58f4d93e270c77733a358796c5cec>

### Chore

- Tidy DESCRIPTION with usethis::use_tidy_description().

  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X>

  Staged-in: <https://github.com/krlmlr/blob/pull/19>

### Continuous integration

- Accept snapshots even when the package masks base functions
  (<https://github.com/cynkra/cynkratemplate/issues/174>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/20697980d741596fe7d02d1baf9563dc96f85130>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/6f41455a12653246563cac9ed70ebb4af0d56339>

- Remove reverse dependencies recursively before checking
  (<https://github.com/cynkra/cynkratemplate/issues/173>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/a97b3a52619ab1f64149ec33eb4b11ec282526e5>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/9a992ab0df4508af377cdca09cfcc68a553226a7>

- Move the common actions to their latest major versions
  (<https://github.com/cynkra/cynkratemplate/issues/171>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/57432b7ee34e2950bae656e165b26b96236a200d>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/ebbe30b5593b66aa63c0b244ebefe572ae0aebd6>

- Call the shared tarball actions at `@main`
  (<https://github.com/cynkra/cynkratemplate/issues/167>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/c476eb732f3b9d2dc386cacff76aecd055c6ecef>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/60669d6f56babe0b050514abd572ff02139d4fbf>

- Skip checks for documentation-only pull requests
  (<https://github.com/cynkra/cynkratemplate/issues/101>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/f9a6eea8eda08c44621cd2df1ebd90f5a69cd1c8>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/554b154f98fb379b64524577a341d64efaa9476c>

- Check pull requests against release branches
  (<https://github.com/cynkra/cynkratemplate/issues/163>).

  From
  <https://github.com/cynkra/cynkratemplate/commit/f158c527768fd1218518def0d550c926d924eff4>.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session:
  <https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq> Staged-in:
  <https://github.com/krlmlr/blob/commit/7d906ac6fbcccf1cd6560efef0329d0672f0686d>

## blob 1.3.0.9021 (2026-12-03)

### Chore

- Auto-update from GitHub Actions.

  Run: <https://github.com/tidyverse/blob/actions/runs/46987130164>

## blob 1.3.0.9020 (2026-10-11)

### Chore

- Auto-update from GitHub Actions.

  Run: <https://github.com/tidyverse/blob/actions/runs/38032882405>

## blob 1.3.0.9019 (2026-09-29)

### Chore

- Auto-update from GitHub Actions.

  Run: <https://github.com/tidyverse/blob/actions/runs/36388192031>

## blob 1.3.0.9018 (2026-09-28)

### Continuous integration

- Run coverage checks after pkgdown push.

### Uncategorized

- Feat(ci): Render `README.md` and `index.md` in CI
  (cynkra/cynkratemplate#118).

## blob 1.3.0.9017 (2026-09-26)

### Documentation

- Adopt the shared README rendering configuration
  ([@krlmlr](https://github.com/krlmlr),
  [\#74](https://github.com/tidyverse/blob/issues/74)).

### Uncategorized

- Refactor(ci): Serve the revdep scripts with the actions instead of
  copying them (cynkra/cynkratemplate#149).

- Feat(ci): Run R-hub checks on every `cran-*` push, through
  `rhub-setup` and `rhub-check` actions (cynkra/cynkratemplate#145).

- Feat(ci): Report coverage on pull requests from this repository
  (cynkra/cynkratemplate#146).

- Ci: Bound every job with `timeout-minutes`
  (cynkra/cynkratemplate#144).

- Fix(revdep2): Let a slice with no packages check nothing instead of
  failing (cynkra/cynkratemplate#150).

- Feat: Build a binary package in every check job and share it as an
  artifact (cynkra/cynkratemplate#141).

- Fix(ci): Collect the fleet’s workflow fixes after the move to central
  actions (cynkra/cynkratemplate#139).

## blob 1.3.0.9016 (2026-09-13)

### Chore

- Remove Copilot setup steps.

### Uncategorized

- Refactor(ci): Serve the actions from this repository instead of
  copying them (cynkra/cynkratemplate#121).

- Refactor(ci): Move every script out of the workflows and into a named
  action (cynkra/cynkratemplate#120).

- Refactor(ci): Make an action of what the workflows say more than once.

- Refactor(ci): Move every script that could change out of the
  workflows.

- Refactor(ci): Extract the last three scripts, which only a named
  action can hold.

- Fix(ci): Keep the raw name expression out of the running job’s step
  list (cynkra/cynkratemplate#119).

- Fix(fledge): Push the bump to the default branch wherever that is
  allowed (cynkra/cynkratemplate#117).

- Fix(ci): Make a failing `rcc` run say what failed, and link to it
  (cynkra/cynkratemplate#115).

- Fix(ci): Exempt deprecation warnings from the roxygenize warning gate
  (cynkra/cynkratemplate#114).

## blob 1.3.0.9015 (2026-09-13)

### Features

#### ci

- Align the `revdep2`, `revdep4` and `revdepx` subsystems with
  `rigraph`.

### Continuous integration

- Survive an archived CRAN package, cache revdep compiles
  ([@krlmlr](https://github.com/krlmlr),
  [\#72](https://github.com/tidyverse/blob/issues/72)).

### Uncategorized

- Ci: Fail the roxygenize step on roxygen2 warnings
  ([\#111](https://github.com/tidyverse/blob/issues/111)).

## blob 1.3.0.9014 (2026-09-05)

### Bug fixes

#### ci

- Backport kit fixes from `rigraph`, `duckdb-r` and `dm`.

## blob 1.3.0.9013 (2026-08-08)

### Continuous integration

- Wrap the commit status update into an action.

- Route ccache through one-word compiler wrappers on Unix.

- Name every step and restore the log entry `setup-pandoc` swallows.

## blob 1.3.0.9012 (2026-08-06)

### Continuous integration

- Add sharded `revdep2` workflow.

### Uncategorized

- Ci: Harden `workflow_run` workflows against untrusted pull requests
  ([\#106](https://github.com/tidyverse/blob/issues/106)).

- Ci: Pin third-party actions to commits and let Renovate keep them
  pinned ([\#105](https://github.com/tidyverse/blob/issues/105)).

## blob 1.3.0.9011 (2026-08-05)

### Chore

- Auto-update from GitHub Actions.

  Run: <https://github.com/tidyverse/blob/actions/runs/30975085837>

### Continuous integration

- Remove unused pr-commands workflow.

### Uncategorized

- Ci: Give every workflow and job an explicit `permissions` block
  ([\#103](https://github.com/tidyverse/blob/issues/103)).

- Ci: Pass workflow context through the environment, not into script
  text ([\#102](https://github.com/tidyverse/blob/issues/102)).

- Ci: Add a Windows arm64 (`windows-11-arm`) check on R-release
  ([\#99](https://github.com/tidyverse/blob/issues/99)).

## blob 1.3.0.9010 (2026-07-28)

- Ci: Run all smoke-test checks even when one fails
  ([\#97](https://github.com/tidyverse/blob/issues/97)).

- Ci: Apply matrix `env` vars in the workflow, not in custom actions
  ([\#95](https://github.com/tidyverse/blob/issues/95)).

- Ci: Link the responsible workflow run in snapshot update PRs
  ([\#96](https://github.com/tidyverse/blob/issues/96)).

## blob 1.3.0.9009 (2026-07-25)

### Continuous integration

- Lock down `format-suggest` egress (audit → block).

## blob 1.3.0.9008 (2026-07-24)

### Bug fixes

#### ci

- Emit empty package matrix when there are no (rev)deps.

### Uncategorized

- Ci: Harden `format-suggest` against `pull_request_target` pwn requests
  ([\#93](https://github.com/tidyverse/blob/issues/93)).

## blob 1.3.0.9007 (2026-07-22)

### Continuous integration

- Run on Ubuntu 26.04.

- Align workflows with template.

## blob 1.3.0.9006 (2026-05-24)

### Continuous integration

- Update ccache-action reference.

- Bump action version.

## blob 1.3.0.9005 (2026-05-16)

- Ci: Unify fledge.yaml across cynkratemplate and fledge
  ([\#86](https://github.com/tidyverse/blob/issues/86)).

## blob 1.3.0.9004 (2026-05-13)

### Chore

- Add ccache to `.gitignore` and `.Rbuildignore`.

### Continuous integration

- Create snapshot update PR against correct branch.

- Add reference to `/apply-patch` workflow in commit message.

- Clarify rationale for not deploying on schedule.

## blob 1.3.0.9003 (2026-05-10)

### Continuous integration

- Only run fledge on pushes to main.

## blob 1.3.0.9002 (2026-05-10)

### Continuous integration

- Tweak fledge workflow and ccache action.

## blob 1.3.0.9001 (2026-05-06)

### Chore

- Auto-update from GitHub Actions.

  Run: <https://github.com/tidyverse/blob/actions/runs/25394358417>

### Continuous integration

- Cosmetics.

- Bump action versions.

- Install clang-format-21.

- Align fledge workflow.

- Harmonize.

### Documentation

- Update Plausible analytics snippet
  ([@jeroenjanssens](https://github.com/jeroenjanssens),
  [\#71](https://github.com/tidyverse/blob/issues/71)).

## blob 1.3.0.9000 (2026-01-16)

### fledge

- CRAN release v1.3.0
  ([\#70](https://github.com/tidyverse/blob/issues/70)).

## blob 1.3.0 (2026-01-13)

CRAN release: 2026-01-14

### Testing

- The upcoming vctrs update changes details on how subset assignment
  with `NULL` works. This motivated the minor version bump
  ([@DavisVaughan](https://github.com/DavisVaughan),
  [\#65](https://github.com/tidyverse/blob/issues/65)).

### Bug fixes

- Fix argument consistency between S3 generics and methods.

### Chore

- Upkeep ([@MikeJohnPage](https://github.com/MikeJohnPage),
  [\#55](https://github.com/tidyverse/blob/issues/55)).

## blob 1.2.4 (2023-03-17)

CRAN release: 2023-03-17

### Bug fixes

- Fix argument consistency between S3 generics and methods.

## blob 1.2.3 (2022-04-10)

CRAN release: 2022-04-10

- `as_blob(NA_character_)` returns a missing `blob` instead of
  `as_blob("NA")` ([\#26](https://github.com/tidyverse/blob/issues/26),
  [@michaelchirico](https://github.com/michaelchirico)).

## blob 1.2.2 (2021-07-23)

CRAN release: 2021-07-23

- Moved to “stable” lifecycle stage.
- Remove `is_vector_s3()`
  ([\#19](https://github.com/tidyverse/blob/issues/19)).

## blob 1.2.1

CRAN release: 2020-01-20

- Inline prettyunits.
- `vec_ptype2.hms.default()` forwards to `vec_default_ptype2()` for
  compatibility with vctrs 0.2.1.

## blob 1.2.0

CRAN release: 2019-07-09

### Breaking changes

- The `blob` class is now based on `list_of(raw())` from the vctrs
  package ([\#11](https://github.com/tidyverse/blob/issues/11)). This
  adds support for `vec_cast()` and `vec_ptype2()`. Some operations
  (such as subset assignment) are now stricter. The
  [`new_blob()`](https://blob.tidyverse.org/dev/reference/blob.md)
  constructor permits safe and fast construction of `blob` objects from
  a list, and
  [`validate_blob()`](https://blob.tidyverse.org/dev/reference/blob.md)
  checks an existing object for conformity with the rules.

- The new
  [`is_blob()`](https://blob.tidyverse.org/dev/reference/blob.md)
  deprecates the existing `is.blob()`.
  [`as.blob()`](https://blob.tidyverse.org/dev/reference/as.blob.md) is
  deprecated in favor of `vec_cast()` or the new
  [`as_blob()`](https://blob.tidyverse.org/dev/reference/blob.md) (which
  is just a thin wrapper around `vec_cast()`).

- Indexing a vector of blobs out of bounds now raises an error. Use `NA`
  as index to create a `NULL` blob.

## blob 1.1.1 (2018-03-24)

CRAN release: 2018-03-25

- Now suggesting *pillar* instead of importing *tibble*, and using
  colored formatting with the *prettyunits* package with `B` instead of
  `b` as units ([\#7](https://github.com/tidyverse/blob/issues/7),
  [\#9](https://github.com/tidyverse/blob/issues/9)).

- The blob class can now be used for S4 dispatch.

- Calling [`c()`](https://rdrr.io/r/base/c.html) on blob objects returns
  a blob.

## blob 1.1.0 (2017-06-17)

CRAN release: 2017-06-17

- New maintainer: Kirill Müller.

- Added `as.blob.blob()`and `as.data.frame.blob()` methods
  ([\#3](https://github.com/tidyverse/blob/issues/3)).

- Size of very large blobs is displayed correctly.

## blob 1.0.0

CRAN release: 2016-12-28

- Initial release.
