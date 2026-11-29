# Proposal

## Why

The Flutter application will evolve independently from the original
SumatraPDF releases and will not have feature parity at first. Reusing the
upstream version number would mislead users and make update, support and
compatibility decisions ambiguous.

## What Changes

- Define `Sumatra PDF Reader Flutter` as the product display name while keeping
  `Sumatra_PDF_Reader_Flutter` as the repository slug.
- Start an independent semantic-version line at `0.1.0`.
- Record the upstream SumatraPDF version and source commit separately from the
  Flutter product version.
- Document distinct application identifiers, install paths and data directories
  so the Flutter application can coexist with the original SumatraPDF.
- Update `readme.md` during apply with the product name, version policy, upstream
  attribution and migration guidance.
- Do not modify source code, build configuration, version constants or runtime
  behavior in this change.

## Capabilities

### New Capabilities

- `release-identity`: defines the product name, independent version policy,
  upstream attribution and application identity separation required for a
  Flutter release.

### Modified Capabilities

None.

## Impact

Only `readme.md` changes during apply. The documented identity and version rules
constrain later Flutter packaging, updater, application-data and release work,
but this change does not implement those runtime or build changes.
