[![Build](https://github.com/sumatrapdfreader/sumatrapdf/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/sumatrapdfreader/sumatrapdf/actions/workflows/build.yml)
## Sumatra PDF Reader Flutter

Repository slug: `Sumatra_PDF_Reader_Flutter`.

This project is a Flutter port of SumatraPDF, the multi-format (PDF, EPUB, MOBI,
CBZ, CBR, FB2, CHM, XPS, DjVu) reader for Windows under (A)GPLv3 license, with
some code under BSD license (see AUTHORS).

## Versioning

The Flutter application starts an independent Semantic Versioning line at
`0.1.0`. Builds in the `0.x` series are pre-1.0 Flutter releases and do not use
the upstream SumatraPDF version as their application version.

## Upstream attribution

- Application version: `0.1.0`
- Upstream project: SumatraPDF
- Upstream version: `3.7`
- Upstream commit: `148b5550649ba6c7d92975ca03bc86585ab80424`
- Original repository: `git@github.com:sumatrapdfreader/sumatrapdf.git`
- Flutter repository: `git@github.com:CY68GI/Sumatra_PDF_Reader_Flutter.git`

## Application identity

The Flutter application uses identities separate from the original SumatraPDF
so both applications can coexist without sharing install records, settings or
session data.

- Executable: `SumatraPDFFlutter.exe`
- Windows data directory: `%APPDATA%\SumatraPDFFlutter`
- macOS bundle ID: `io.github.cy68gi.sumatrapdfreaderflutter`
- Linux application ID: `io.github.cy68gi.SumatraPDFReaderFlutter`

## Release boundaries

The Flutter application uses its own release and update channel. Upstream
SumatraPDF releases are not treated as Flutter application updates.

The first milestone does not claim or replace `.pdf` file associations. File
association support requires a separate release and installer decision.

## Licensing and source

This project preserves the original SumatraPDF source attribution. Distribution
must continue to comply with the (A)GPLv3 terms, the BSD-licensed portions and
the source-availability obligations described in `COPYING`, `COPYING.BSD` and
`AUTHORS`.

More Information:
* [Website](https://www.sumatrapdfreader.org/free-pdf-reader)
* [Manual](https://www.sumatrapdfreader.org/manual)
* [Developer Information](https://www.sumatrapdfreader.org/docs/Contribute-to-SumatraPDF)
