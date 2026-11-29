# Design

## Context

See `proposal.md` for motivation and the capability specs for required behavior.

The current repository already separates several reusable layers:

- `base` contains portable primitives, strings, containers, files and `Pixmap`.
- `engines` contains the document engines and their model dependencies without a
  UI framework.
- `app` contains document layout, commands, settings and other application logic.
- `src/ng` contains the GPUI desktop application and still owns substantial UI
  state in `MainWindow`, `AppShell` and `DocCanvas`.

`DisplayModel` already provides page layout, zoom, scrolling, navigation and
coordinate conversion. `RenderCache` already provides tile caching and background
render requests. The main GPUI leak into the otherwise reusable render path is
that cached tiles are ultimately painted through a GPUI paint context.

The existing GPUI application is healthy enough to remain the behavioral
reference during migration. The Flutter application must be added alongside it,
not created by destabilizing or deleting the reference implementation.

## Goals / Non-Goals

**Goals:**

- Reuse the mature C++ document engines instead of implementing PDF parsing and
  rendering in Dart.
- Provide a UI-independent reader facade that Flutter can drive on Windows,
  macOS and Linux.
- Preserve asynchronous loading and tiled rendering so the Flutter UI remains
  responsive.
- Keep the native boundary explicit, versioned and testable.
- Preserve existing settings and command identifiers where they remain part of
  the user-facing contract.
- Keep the original Win32 and GPUI applications available for comparison.

**Non-Goals:**

- Reimplement the complete SumatraPDF desktop shell in the first milestone.
- Migrate annotations, forms, printing, signatures, AI features, Web sync,
  installers or update infrastructure before the reading core is stable.
- Support Android, iOS or Web in the first milestone.
- Expose C++ implementation classes directly to Dart.
- Remove the existing GPUI application during this change.

## Decisions

### Use a hybrid Flutter UI and native reader core

Flutter SHALL own presentation, responsive layout, navigation surfaces and
platform UI interactions. The native core SHALL own document parsing, page
layout, rendering, text extraction and search.

Alternatives considered:

- Pure Dart PDF implementation: simpler tooling, but would discard the existing
  engine and multi-format compatibility work.
- Embed the existing native window through a platform view: faster initially,
  but the result would not be a true Flutter UI migration.

The hybrid approach preserves reader behavior while making the UI independently
replaceable.

### Add a UI-independent `ReaderCore` facade

A new facade SHALL expose domain operations and state changes without requiring
`MainWindow`, `HWND`, `gpui::*` or GPUI event types. Flutter SHALL interact with
this facade rather than with `DisplayModel` or `EngineBase` directly.

Alternatives considered:

- Expose `DisplayModel` directly: fewer wrapper methods, but leaks ownership,
  threading and internal types into Flutter.
- Reuse `MainWindow` as the bridge object: minimal initial code, but permanently
  couples Flutter to GPUI-era window state and command dispatch.

The facade becomes the single place where document lifetime, thread handoff,
request generations and Flutter-facing errors are managed.

### Use a versioned C ABI with opaque handles

The Flutter boundary SHALL contain only C-compatible values: opaque handles,
fixed-width integers, UTF-8 pointer-length strings, arrays and result structs.
The ABI SHALL expose its version before document operations.

Alternatives considered:

- A C++ ABI: fewer conversion functions, but fragile across compiler and runtime
  boundaries.
- JSON for every operation: easy to evolve, but unnecessary overhead for render
  and page queries. Structured JSON remains acceptable for complex low-frequency
  payloads if needed.

Every transferred allocation SHALL have an explicit release operation. Native
exceptions SHALL be caught before returning to Dart.

### Use asynchronous requests and correlated events

Potentially slow operations SHALL run outside the Flutter UI isolate. Each
request SHALL carry a request ID, and document work SHALL carry a document
generation. Dart SHALL ignore late results whose generation is obsolete.

Rendering SHALL use native background workers. Completion events SHALL be
delivered through a native-callable listener or an equivalent event queue that
does not require blocking Dart polling.

Alternatives considered:

- Synchronous FFI calls: simpler control flow, but unacceptable for large files,
  zoom changes and search.
- Timer-based polling: portable and simple, but adds latency and unnecessary
  wakeups.

### Transfer rendered tiles as pixel buffers initially

The first renderer SHALL transfer tile dimensions, stride, pixel format and a
contiguous byte buffer to Dart. Flutter SHALL convert the buffer to a `ui.Image`
and paint it through a custom canvas. Tiles SHALL retain stable keys so cached
results can be reused.

Alternatives considered:

- Native texture/plugin views: can reduce copies, but adds separate implementations
  for every platform and makes the first milestone harder to validate.
- PNG encoding for every tile: easy transport, but wastes CPU and memory.

Texture transport MAY be added after measurement shows pixel copying is the
bottleneck.

### Keep native settings and command identities authoritative

Desktop settings SHALL continue to be parsed and serialized in the native
application layer to preserve `SumatraPDF-settings.txt` compatibility. Flutter
SHALL present generated or bridged models rather than maintain an unrelated
settings schema.

Existing command identifiers and shortcut definitions SHALL be retained. Commands
SHALL be separated into:

- Core commands handled by `ReaderCore`.
- Flutter UI commands handled by the Flutter application.
- Platform-host commands delegated to adapters for dialogs, printing, external
  applications and similar services.

Alternatives considered:

- Let Flutter own settings immediately: cleaner Dart model, but risks migration
  loss and divergence from existing semantics.
- Recreate all commands in Dart: straightforward UI wiring, but duplicates a
  large, tested behavior surface.

### Keep the process boundary in-process for the first milestone

The initial implementation SHALL load the native library in-process for lower
latency and simpler packaging. The bridge SHALL preserve a process-neutral event
model so a helper process can be introduced later if crash isolation becomes a
requirement.

Alternatives considered:

- Helper process from day one: stronger failure isolation, but adds IPC,
  lifecycle, packaging and performance complexity.

### Keep platform-specific services outside the shared contract

File dialogs, clipboard, menus, drag-and-drop and external launching SHALL be
host adapters. The shared reader contract SHALL not contain Win32 handles, Apple
framework objects or Linux display types.

### Add the Flutter target alongside existing applications

New Flutter and bridge code SHALL be introduced as separate build targets. Existing
`cmd/build.ts` and `cmd/ng-build.ts` entry points remain intact. A separate Flutter
build entry point SHALL orchestrate native libraries and Flutter packaging.

## Risks / Trade-offs

- **FFI lifetime and threading bugs** -> Use opaque handles, generation checks,
  explicit ownership, close-with-pending-work tests, ASan/UBSan and stress tests.
- **Page pixel copies reduce performance** -> Measure image conversion and memory
  first; add native texture transport only when justified by profiling.
- **`MainWindow` coupling delays the facade** -> Extract behavior by domain
  capability and keep the GPUI application working throughout.
- **Settings and command drift** -> Keep native settings authoritative and generate
  Flutter-facing models from the existing definitions.
- **Existing UI tests cannot drive Flutter** -> Preserve core tests, add ABI and
  Dart tests, and build a separate Flutter integration/golden test layer.
- **Render differences between GPUI and Flutter** -> Compare the same page, zoom,
  rotation and DPI against existing renderer output before changing shared code.
- **Native crash terminates the entire application** -> Fuzz malformed documents,
  run sanitizers, and retain the option of a helper process later.
- **Upstream divergence** -> Keep shared-core edits minimal and Flutter-specific
  code in new directories; sync regularly from `upstream`.
- **Mobile/Web scope is underestimated** -> Treat them as separate changes and do
  not claim support until their platform acceptance checks pass.
- **Licensing obligations are forgotten** -> Preserve GPL/AGPL notices, source
  availability and upstream attribution in distributions.

## Migration Plan

1. Add the Flutter application and native bridge skeleton without changing the
   existing applications.
2. Introduce the UI-independent reader facade and prove document open, page-count
   and one-page rendering through a minimal Flutter screen.
3. Integrate viewport-driven layout and tiled rendering with cancellation and
   stale-result rejection.
4. Add text search, selection, links, table of contents and password handling.
5. Add desktop shell behavior in dependency order: file opening, tabs, settings,
   session restoration, shortcuts and platform adapters.
6. Add Windows packaging and release checks, then complete macOS and Linux
   portability and smoke validation.
7. Keep the GPUI application available until the Flutter reader meets the approved
   desktop acceptance matrix; rollback consists of removing the Flutter target
   from release builds without changing the reference applications.

## Open Questions

- Which desktop platform should become the first release-supported target after
  Windows passes the reader MVP?
- At what measured copy cost should native texture transport replace pixel-buffer
  transport?

These questions do not change the first milestone or the desktop architecture.
