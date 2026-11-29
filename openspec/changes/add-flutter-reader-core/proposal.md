# Proposal

## Why

SumatraPDF already has a mature multi-format document engine and a large body of
reader behavior tests, but its current UI is tied to Win32 or GPUI. A Flutter UI
can improve UI reuse across platforms without discarding the proven C++ reading
core or reimplementing PDF parsing and rendering in Dart.

## What Changes

- Add a Flutter desktop application target while retaining the existing C++
  document engines and document model.
- Introduce a UI-independent reader facade and a stable C ABI for Flutter.
- Define asynchronous document loading, rendering, search, password, error and
  cancellation events across the native boundary.
- Render pages from native `Pixmap` tiles in Flutter, preserving the existing
  tile cache and background rendering model.
- Reuse the current settings format and command identifiers where practical,
  separating core commands from Flutter UI and platform-host actions.
- Keep the existing GPUI application as a behavioral reference until the
  Flutter reader reaches the agreed desktop parity level.
- Deliver Windows single-document PDF reading first, while keeping the interface
  and build structure portable to macOS and Linux.
- Treat Android, iOS and Web as later adoption phases with separate core and
  bridge work.
- Preserve the upstream SumatraPDF source history and licensing notices.

## Capabilities

### New Capabilities

- `document-reading`: open and render documents, lay out pages, navigate, zoom,
  rotate, search text, follow links and expose the table of contents.
- `native-reader-bridge`: provide a versioned, asynchronous native interface with
  deterministic ownership, cancellation, errors and document lifecycle.
- `reader-platform-support`: define supported desktop targets and the explicit
  support boundaries for mobile and Web.

### Modified Capabilities

None.

## Impact

- Adds a Flutter application, Flutter-side controllers and native binding
  generation.
- Adds a UI-independent C++ reader facade and C ABI under new Flutter-specific
  source and build targets.
- Requires limited refactoring of `DisplayModel`, `RenderCache`, settings and
  command integration so they no longer require GPUI types.
- Adds focused C++ core, ABI, Dart and Flutter integration tests.
- Adds platform-specific native library packaging for Windows first, followed by
  macOS and Linux validation.
- Keeps the existing GPUI and original Win32 applications available as behavioral
  references during the migration.

The first implementation milestone assumes a Windows single-document PDF reader.
This assumption can be revised before implementation if the first platform or
feature set changes.
