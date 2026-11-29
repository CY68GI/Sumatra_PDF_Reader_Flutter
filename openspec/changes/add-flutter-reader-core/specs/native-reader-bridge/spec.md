# Spec Delta

## Purpose

Defines the externally observable contract between the Flutter application and
the native reading core, including versions, asynchronous events, errors and data
ownership.

## ADDED Requirements

### Requirement: Versioned native contract

The bridge SHALL expose a stable version and report an incompatibility before
processing document operations when the Flutter and native versions do not match.

#### Scenario: Compatible versions

- **WHEN** the Flutter side initializes against a compatible native library
- **THEN** initialization succeeds and reports the negotiated interface version

#### Scenario: Incompatible versions

- **WHEN** the Flutter side initializes against an incompatible native library
- **THEN** initialization fails with a diagnostic and no document is opened

### Requirement: Deterministic document lifecycle

The bridge SHALL assign an opaque identity to every open document and SHALL reject
operations or events that refer to a closed or replaced document.

#### Scenario: Close a document with pending work

- **WHEN** a document is closed while rendering or searching is pending
- **THEN** pending work is cancelled and its results cannot target another document

#### Scenario: Use an invalid document

- **WHEN** an operation uses a closed or unknown document identity
- **THEN** the bridge returns a structured error without terminating the host

### Requirement: Non-blocking operations

Document opening, rendering, search and other potentially slow work SHALL NOT
require the Flutter UI isolate to wait synchronously for completion.

#### Scenario: Render a large page

- **WHEN** a large page render is requested
- **THEN** the Flutter interface remains responsive while the native core renders
  on a worker thread

#### Scenario: Immediate cancellation

- **WHEN** the user changes view or closes the document before rendering finishes
- **THEN** cancellation is requested without waiting for the current render to
  complete on the UI isolate

### Requirement: Correlated asynchronous results

Every asynchronous operation SHALL carry a request identity and generation so
late results can be matched, replaced or discarded without affecting newer state.

#### Scenario: Rapid zoom changes

- **WHEN** several zoom renders overlap
- **THEN** only results for the current request generation are presented

#### Scenario: Document replaced

- **WHEN** a new document replaces the current document before old events arrive
- **THEN** the late events are discarded

### Requirement: Explicit data ownership

The bridge SHALL define ownership for strings and rendered pixel buffers, and the
receiving side SHALL be able to release each transferred allocation exactly once.

#### Scenario: Consume a rendered image

- **WHEN** Flutter receives a rendered image
- **THEN** the image reports dimensions, stride and pixel format, and the buffer
  remains valid until Flutter releases it

#### Scenario: Drop an unconsumed image

- **WHEN** an image result is no longer needed
- **THEN** releasing it does not invalidate other image results or the document

### Requirement: Structured errors

The bridge SHALL translate native failures into stable error codes with
human-readable context, and no native exception SHALL cross the bridge boundary.

#### Scenario: Corrupt document

- **WHEN** the document engine reports a parse or rendering failure
- **THEN** Flutter receives a structured error and the application remains usable

#### Scenario: Internal exception

- **WHEN** a native operation encounters an unexpected exception
- **THEN** the bridge returns an internal-error result instead of propagating it
