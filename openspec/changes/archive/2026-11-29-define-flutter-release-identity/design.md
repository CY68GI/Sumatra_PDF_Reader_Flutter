# Design

## Context

See `proposal.md` for motivation and `specs/release-identity/spec.md` for the
required public identity.

The current shared Windows version is `3.7`, while the existing ng application
uses build-date versions. The Flutter application is a separate UI and release
stream, so neither existing version source should become its public version.

This change is documentation-only. It defines the identity that later packaging,
updater and application-data work must follow, but apply changes only
`readme.md`.

## Goals / Non-Goals

**Goals:**

- Make the Flutter application unambiguous in documentation, installs, update
  checks, support requests and upstream comparisons.
- Establish an independent semantic-version line beginning with `0.1.0`.
- Keep the original SumatraPDF repository, version and commit visible as
  attribution.
- Define identifiers that prevent the Flutter application from sharing mutable
  state with an installed SumatraPDF.

**Non-Goals:**

- Modify `src/shared/Version.h`, `src/ng/Version.h`, build scripts or runtime
  version variables.
- Implement packaging, updater or application-data changes.
- Change file associations in this change.
- Claim feature parity with SumatraPDF `3.7`.
- Rename the original executable or existing applications.

## Decisions

### Separate display name from repository slug

Use `Sumatra PDF Reader Flutter` as the public product name and
`Sumatra_PDF_Reader_Flutter` as the repository slug.

Alternatives considered:

- Use underscores in every context: exact repository spelling, but poor
  readability and unusual in installers, menus and package identifiers.
- Rename the product to generic `Flutter PDF Reader`: avoids upstream
  association, but hides the project's origin and expected behavior.

The display name is readable while the repository keeps the user's chosen name.

### Use independent Semantic Versioning

The Flutter application starts at `0.1.0`. The `0.x` range signals that the
first desktop milestone is not yet feature-complete. After the agreed release
scope is stable, the first stable release can be `1.0.0`.

Alternatives considered:

- Mirror SumatraPDF `3.7`: implies equivalent features and creates false update
  ordering.
- Continue the upstream `3.7.x` sequence: makes bug reports and support history
  ambiguous.
- Use the ng build-date scheme: suitable for automated builds, but less useful
  for a consumer product's compatibility and update policy.

### Keep upstream metadata separate

Record the upstream relationship as separate labeled values:

```text
Application version: 0.1.0
Upstream project: SumatraPDF
Upstream version: 3.7
Upstream commit: 148b5550649ba6c7d92975ca03bc86585ab80424
```

The upstream values may change independently when shared code is synchronized.
They are provenance, not the Flutter application's version.

### Use distinct platform and storage identities

The README SHALL document these target identifiers for later implementation:

```text
Executable:             SumatraPDFFlutter.exe
Windows data directory: %APPDATA%\SumatraPDFFlutter
macOS bundle ID:        io.github.cy68gi.sumatrapdfreaderflutter
Linux application ID:   io.github.cy68gi.SumatraPDFReaderFlutter
```

The exact packaging implementation remains a later change. The documented rule
is that install, uninstall, settings and session storage must be separate from
the original SumatraPDF.

Alternatives considered:

- Reuse SumatraPDF identifiers and directories: enables incidental setting
  reuse, but risks corrupting or overwriting the original application's state.
- Use empty or generic identifiers: avoids collision initially, but creates a
  later migration problem when stable identifiers are required.

### Keep file associations deferred

The identity is documented now, but the Flutter application does not claim or
replace `.pdf` file associations during the first milestone. Adding associations
requires a separate release and installer decision.

### Limit apply to README changes

Apply SHALL update only:

- The project display name.
- Initial Flutter application version and semantic-version policy.
- Separate upstream version and commit attribution.
- Target application identifiers and data-directory separation.
- Update-channel and file-association boundaries.

No source, build or version constant changes are part of this change.

## Risks / Trade-offs

- **Users mistake Upstream `3.7` for the Flutter version** -> Keep the values in
  separate labeled rows and never present them as a combined version number.
- **Flutter and original SumatraPDF share settings accidentally** -> Document
  distinct application-data and install identities before packaging work begins.
- **Updater compares against upstream releases** -> Require a Flutter-specific
  release channel and semantic version.
- **Underscore-based names cause packaging friction** -> Use a readable display
  name and platform-valid identifiers while retaining the repository slug.
- **File associations disrupt an existing SumatraPDF installation** -> Defer
  association changes to a separate change.
- **Upstream attribution is lost during rebranding** -> Preserve the upstream
  repository, version, commit and GPL/AGPL notices in the README.

## Migration Plan

1. Update the README identity sections during apply.
2. Review wording against the `release-identity` scenarios.
3. Run strict OpenSpec validation and verify only the README changed.
4. Roll back by reverting the README commit; no runtime state is affected.

## Open Questions

- When the installer is implemented, should the executable also use the readable
  product name in file properties while retaining the short filename?

This does not change the current documentation scope.
