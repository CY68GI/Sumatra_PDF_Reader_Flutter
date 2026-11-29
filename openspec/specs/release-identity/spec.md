# release-identity Specification

## Purpose

Defines the public name, versioning, upstream attribution and platform identity
of the Flutter application so releases remain distinguishable from SumatraPDF.

## Requirements

### Requirement: Distinct product name

The Flutter application SHALL use the display name `Sumatra PDF Reader
Flutter` and SHALL retain `Sumatra_PDF_Reader_Flutter` as the repository slug.

#### Scenario: Present the product name

- **WHEN** project documentation identifies the Flutter application
- **THEN** it uses `Sumatra PDF Reader Flutter` as the product name

#### Scenario: Identify the repository

- **WHEN** project documentation identifies the source repository
- **THEN** it preserves `Sumatra_PDF_Reader_Flutter` as the repository slug

### Requirement: Independent application version

The Flutter application SHALL use an independent semantic-version line beginning
at `0.1.0` and SHALL NOT present the upstream SumatraPDF version as its own
application version.

#### Scenario: Identify a pre-release build

- **WHEN** an early Flutter build is described
- **THEN** its version is in the `0.x.y` range and identifies the product as a
  pre-1.0 Flutter application

#### Scenario: Compare application versions

- **WHEN** two Flutter releases are compared
- **THEN** their Flutter semantic versions determine ordering independently of
  the upstream SumatraPDF release number

### Requirement: Separate upstream attribution

The release documentation SHALL identify the upstream SumatraPDF version and
source commit separately from the Flutter application version.

#### Scenario: Record the upstream baseline

- **WHEN** release identity documentation is updated
- **THEN** it states SumatraPDF `3.7` and upstream commit
  `148b5550649ba6c7d92975ca03bc86585ab80424`

#### Scenario: Display version information

- **WHEN** the application version and upstream baseline are shown together
- **THEN** they appear as separate labeled values that cannot be mistaken for one
  version number

### Requirement: Isolated application identity

The Flutter application SHALL use platform identifiers, install locations and
application-data directories distinct from the original SumatraPDF application.

#### Scenario: Install beside SumatraPDF

- **WHEN** Sumatra PDF Reader Flutter is installed on a machine with SumatraPDF
- **THEN** both applications retain separate installation and uninstall records

#### Scenario: Store settings

- **WHEN** the Flutter application stores settings or session data
- **THEN** it uses a Flutter-specific application-data directory rather than
  sharing SumatraPDF's mutable data files

### Requirement: Independent update identity

The Flutter application SHALL identify its update channel and product version
separately from SumatraPDF so upstream releases cannot be mistaken for Flutter
updates.

#### Scenario: Check for updates

- **WHEN** the Flutter application checks for a newer release
- **THEN** it compares Flutter application versions from its own release channel

#### Scenario: Upstream changes

- **WHEN** the upstream SumatraPDF project publishes a new version
- **THEN** that event does not by itself make the installed Flutter application
  report an update or compatibility claim

### Requirement: Document release identity

Project documentation SHALL state the product name, independent version policy,
upstream baseline and separated application identity before the first Flutter
release.

#### Scenario: Read the release policy

- **WHEN** a contributor opens the project README
- **THEN** they can find the product name, initial `0.1.0` version policy,
  upstream repository and application identity separation
