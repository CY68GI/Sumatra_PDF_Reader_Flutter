# Tasks

## 1. Product Identity in README

- [x] 1.1 Update the README title or introduction to identify the product as `Sumatra PDF Reader Flutter` while retaining `Sumatra_PDF_Reader_Flutter` as the repository slug, and verify both exact names appear.
- [x] 1.2 Add a release-identity section stating that the Flutter application starts an independent Semantic Versioning line at `0.1.0` and does not use the upstream SumatraPDF version, and verify the section contains those facts.
- [x] 1.3 Add separately labeled upstream attribution for SumatraPDF `3.7`, commit `148b5550649ba6c7d92975ca03bc86585ab80424`, and the original repository, and verify no combined application version is implied.
- [x] 1.4 Document the target executable name, Windows data directory, macOS bundle ID and Linux application ID as separate from the original SumatraPDF, and verify all four identifiers appear.
- [x] 1.5 Document that the Flutter application has its own update channel and that `.pdf` file associations remain deferred for the first milestone, and verify both constraints are stated.
- [x] 1.6 Preserve the existing GPL/AGPL and upstream-source attribution while applying the identity changes, and verify the README still points to the original project and licensing obligations.

## 2. Verification

- [x] 2.1 Review the README against every `release-identity` scenario and verify it makes no feature-parity claim for SumatraPDF `3.7`.
- [x] 2.2 Run `openspec validate "define-flutter-release-identity" --strict` and verify the change validates.
- [x] 2.3 Check the apply diff and verify only `readme.md` and OpenSpec task progress changed; no source, build, packaging, updater or version-constant files were modified.

## Workflow Follow-up

- Review the README identity wording before committing the apply result.
- Archive this change after the README update passes strict OpenSpec validation.
