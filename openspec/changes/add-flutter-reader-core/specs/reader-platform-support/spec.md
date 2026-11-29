# Spec Delta

## Purpose

Defines which platforms the Flutter reader supports in each migration phase and
the portability evidence required before additional platforms are claimed.

## ADDED Requirements

### Requirement: Windows desktop delivery

The first implementation milestone SHALL produce a runnable 64-bit Windows
desktop application that reads PDF files through the Flutter interface.

#### Scenario: Launch the first milestone

- **WHEN** a user runs the Windows Flutter application
- **THEN** the application launches, opens a PDF and renders its first page

#### Scenario: Windows library packaging

- **WHEN** the Windows application is distributed
- **THEN** all required native reading libraries and runtime assets are included

### Requirement: Portable desktop boundary

The shared Flutter application contract and native bridge SHALL not require
Win32 window handles, GPUI objects or Windows-only paths in their public
interfaces.

#### Scenario: Compile shared reader code off Windows

- **WHEN** the shared reader contract is built on macOS or Linux
- **THEN** it compiles without Win32 or GPUI dependencies

#### Scenario: Platform host services

- **WHEN** a feature needs a file picker, clipboard or external launcher
- **THEN** it uses a platform adapter instead of adding a platform-specific type
  to the shared reader contract

### Requirement: Desktop validation targets

macOS and Linux SHALL be continuously compiled and smoke-tested against the
shared native core during the first milestone, while full UI parity remains a
later acceptance target.

#### Scenario: Desktop portability regression

- **WHEN** a shared-core change breaks the macOS or Linux build
- **THEN** the portability check fails before the change is considered complete

#### Scenario: Platform parity claim

- **WHEN** macOS or Linux is described as release-supported
- **THEN** that platform has passed its own launch, document-open and rendering
  acceptance checks

### Requirement: Deferred platform scope

Android, iOS and Web SHALL remain outside the first milestone and SHALL require a
separate change because their native packaging, file access and rendering
integration differ from desktop Flutter.

#### Scenario: Measure first-milestone completion

- **WHEN** Windows, macOS and Linux validation results are reviewed
- **THEN** missing Android, iOS or Web support does not classify the first
  milestone as incomplete

#### Scenario: Claim support for a deferred platform

- **WHEN** a mobile or Web release is proposed
- **THEN** it is planned through a separate capability change with its own
  acceptance criteria
