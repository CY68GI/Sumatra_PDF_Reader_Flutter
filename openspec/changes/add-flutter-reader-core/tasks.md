# Tasks

## 1. Flutter and Native Targets

- [ ] 1.1 Add a Flutter desktop application skeleton with a Windows runner, and verify it launches an empty reader window.
- [ ] 1.2 Add a native reader library target that links the existing base and engine libraries, and verify it exports a placeholder ABI version function.
- [ ] 1.3 Add a Bun TypeScript Flutter build entry point that builds the native library and Flutter Windows application, and verify its help and build commands run.
- [ ] 1.4 Add CMake or equivalent Flutter-native integration for the new library without changing the existing `cmd/build.ts` or `cmd/ng-build.ts` behavior, and verify both existing build entry points still parse their arguments.
- [ ] 1.5 Add CI jobs for Windows Flutter packaging plus macOS and Linux compile smoke checks, and verify they can build the shared native target.
- [ ] 1.6 Document target layout, prerequisites, build and launch commands, and verify the documented commands create the expected artifacts.

## 2. Native Contract and Lifetime

- [ ] 2.1 Define a C ABI header with opaque handles, fixed-width values, UTF-8 strings, result structures and ABI versioning, and verify it compiles as both C and C++.
- [ ] 2.2 Generate Dart FFI bindings from the C ABI header and verify regeneration is repeatable without manual edits.
- [ ] 2.3 Implement initialization, version negotiation and structured error reporting, and verify compatible and incompatible-version tests.
- [ ] 2.4 Implement document handle creation and close with invalid-handle rejection, and verify open/close lifecycle tests.
- [ ] 2.5 Implement request identifiers, document generations, asynchronous event delivery and cancellation, and verify stale-result and close-with-pending-work tests.
- [ ] 2.6 Implement explicit release functions for native strings and image buffers, and verify ownership tests under ASan or leak checking.
- [ ] 2.7 Catch native exceptions at the boundary and return internal-error results, and verify an injected-failure test cannot terminate the Dart test process.
- [ ] 2.8 Add C ABI contract tests and document ownership, threading and versioning rules, and verify the documented rules match the tests.

## 3. Headless Reader Core

- [ ] 3.1 Add a UI-independent reader facade around document opening, page count and page dimensions, and verify it works in a non-window harness.
- [ ] 3.2 Expose document metadata, page boxes, page labels and the table of contents, and verify fixture documents return expected values.
- [ ] 3.3 Implement password and cancellation callbacks without blocking the calling thread, and verify encrypted-document accept and cancel cases.
- [ ] 3.4 Implement text extraction and cross-page search with match counts and ordered results, and verify matching and zero-match fixtures.
- [ ] 3.5 Implement text selection by page coordinates and selected-text extraction, and verify single-page and cross-page selections.
- [ ] 3.6 Implement link discovery, destination resolution and hit testing, and verify internal link navigation and external-link classification.
- [ ] 3.7 Normalize invalid, corrupt and unsupported document failures into ABI errors, and verify none of the failure fixtures crash or hang.
- [ ] 3.8 Document core session boundaries and verify no public facade header references Win32, GPUI or `MainWindow` types.

## 4. Render Pipeline

- [ ] 4.1 Decouple render-cache painting from GPUI through a UI-neutral tile output boundary, and verify the existing GPUI application still renders.
- [ ] 4.2 Implement viewport-driven tile requests with cache reuse and cancellation, and verify repeated scrolling does not duplicate cached tiles.
- [ ] 4.3 Add raw pixel-buffer FFI transport with dimensions, stride and pixel format, and verify each supported format against a known page image.
- [ ] 4.4 Convert received BGRA or RGBA buffers into Flutter `ui.Image` objects and release native buffers after decoding, and verify no use-after-free under stress.
- [ ] 4.5 Implement the Flutter document canvas with page placement, shadows, tile painting and hit-test coordinate conversion, and verify a multi-page golden layout.
- [ ] 4.6 Implement zoom, rotation, resize and high-DPI scaling through the reader facade, and verify anchor-point and coordinate-conversion tests.
- [ ] 4.7 Add fast page switching, window resize and close-during-render stress tests, and verify sanitizer builds report no native lifetime errors.
- [ ] 4.8 Compare rendered pages with the existing engine at identical page, zoom, rotation and DPI, and document accepted differences and performance results.

## 5. Flutter Reader Experience

- [ ] 5.1 Implement PDF selection from the Flutter file picker with loading and actionable error states, and verify valid and unreadable files.
- [ ] 5.2 Add page navigation, current-page reporting and single/continuous display modes, and verify widget and integration tests.
- [ ] 5.3 Add search input, result counts and previous/next match navigation, and verify matches and zero-result behavior.
- [ ] 5.4 Add a table-of-contents surface and internal-link activation, and verify navigation to nested destinations.
- [ ] 5.5 Add text selection, copy and Escape-to-cancel behavior, and verify clipboard and selection-clearing tests.
- [ ] 5.6 Add the password dialog flow connected to asynchronous core events, and verify correct-password and cancel scenarios.
- [ ] 5.7 Add focused Flutter widget/integration tests and first-milestone reader documentation, and verify the documented supported behavior matches the passing tests.

## 6. Desktop Compatibility Layer

- [ ] 6.1 Classify commands into core, Flutter UI and platform-host groups while preserving existing command identifiers, and verify routing tests for each group.
- [ ] 6.2 Bridge the existing settings parser and serializer to Flutter without changing on-disk compatibility, and verify an existing settings file loads and round-trips.
- [ ] 6.3 Add recent-file history and session restoration through native settings state, and verify restart recovery for a sample session.
- [ ] 6.4 Add keyboard shortcut mapping through the existing shortcut definitions, and verify representative shortcuts do not bypass command routing.
- [ ] 6.5 Add document tabs after the single-document flow is stable, and verify tab switching, close and pending-render isolation.
- [ ] 6.6 Add platform adapters for clipboard, file dialogs, drag-and-drop and external launching, and verify no platform handle enters the shared reader ABI.
- [ ] 6.7 Add tests for settings compatibility, command routing, session restoration and platform adapters, and document known parity differences.

## 7. Packaging and Platform Validation

- [ ] 7.1 Package the Windows native library and all runtime dependencies with the Flutter application, and verify a clean machine can open and render a PDF.
- [ ] 7.2 Add Windows high-DPI, multi-monitor and window-resize checks, and verify page geometry and hit testing on at least two display scales.
- [ ] 7.3 Build and smoke-test the shared native core on macOS and Linux, and fix any platform-specific type or path leak found in the shared boundary.
- [ ] 7.4 Run large-document, low-memory and rapid-navigation benchmarks and record frame latency, render latency and peak memory.
- [ ] 7.5 Verify the GPUI application still builds and its focused reader tests still pass after shared-core refactoring.
- [ ] 7.6 Document the platform support matrix, known limitations, licensing notices and upstream sync procedure, and verify no Android, iOS or Web support is claimed for this milestone.

## Deferred Follow-up

- Plan Android support as a separate change after desktop validation, including cross-compilation, document access, fonts and touch behavior.
- Plan iOS support as a separate change after the iOS native packaging and UIKit adapters are understood.
- Plan Web support separately around a Wasm/JavaScript bridge because browser builds cannot use `dart:ffi`.

## Workflow Follow-up

- Review the proposal, capability specs, design and tasks before starting implementation.
- Archive this change only after the implemented first milestone has passed its required checks.
