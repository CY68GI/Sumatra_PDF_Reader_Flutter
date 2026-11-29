# Spec Delta

## Purpose

Defines the user-visible behavior of opening, viewing, navigating and extracting
information from fixed-page documents in the Flutter reader.

## ADDED Requirements

### Requirement: Open supported documents

The reader SHALL open a user-selected PDF file and display its document metadata
and page count. Other SumatraPDF formats MAY be introduced later but are outside
the first delivery milestone.

#### Scenario: Open a valid PDF

- **WHEN** the user selects a valid PDF through the Flutter file picker
- **THEN** the reader displays the document and reports its page count

#### Scenario: Reject an unreadable file

- **WHEN** the selected file cannot be parsed as a supported document
- **THEN** the reader shows an actionable error without terminating the application

### Requirement: Handle encrypted PDFs

The reader SHALL detect password-protected PDFs, request a password without
blocking the Flutter interface, and allow the user to cancel the load.

#### Scenario: Open with a valid password

- **WHEN** a password-protected PDF is opened and the correct password is entered
- **THEN** the document loads normally

#### Scenario: Cancel password entry

- **WHEN** the password prompt is cancelled
- **THEN** the document is not opened and the reader remains usable

### Requirement: Render pages at the requested view

The reader SHALL render every visible page at the current zoom, rotation and
display scale with correct page proportions and transparent regions.

#### Scenario: Zoom changes

- **WHEN** the user changes the zoom level
- **THEN** the visible pages are eventually rendered at the new zoom without stale
  page images covering the updated view

#### Scenario: High-DPI display

- **WHEN** the application runs on a high-DPI display
- **THEN** page images and hit-test coordinates use the same device-scale mapping

### Requirement: Navigate and lay out pages

The reader SHALL support single-page and continuous vertical viewing, scrolling,
page jumps and rotation while preserving a valid viewport for documents with
different page sizes.

#### Scenario: Scroll through a document

- **WHEN** the user scrolls through a multi-page document
- **THEN** page order, spacing and the reported current page remain consistent

#### Scenario: Resize the window

- **WHEN** the window size changes
- **THEN** the document is relaid out without losing the current reading position

### Requirement: Search document text

The reader SHALL search extracted PDF text, report the number of matches and let
the user move between matches across pages.

#### Scenario: Search finds matches

- **WHEN** the user searches for text present in the document
- **THEN** the reader highlights or navigates to matching locations in page order

#### Scenario: Search has no matches

- **WHEN** the searched text does not occur in the document
- **THEN** the reader reports zero matches without changing the current view

### Requirement: Navigate document structure

The reader SHALL expose the document table of contents and internal page links
when present, and activate them with page-relative navigation.

#### Scenario: Select a table-of-contents item

- **WHEN** the user selects a table-of-contents item with a page destination
- **THEN** the reader navigates to the corresponding page and destination

#### Scenario: Follow an internal link

- **WHEN** the user activates a link whose destination is inside the document
- **THEN** the reader navigates to the linked page location

### Requirement: Select and copy text

The reader SHALL allow text selection across rendered pages and SHALL copy the
selected text through the platform clipboard.

#### Scenario: Copy a text selection

- **WHEN** the user selects readable text and invokes copy
- **THEN** the platform clipboard contains the selected text

#### Scenario: Cancel a selection

- **WHEN** the user presses Escape during an active selection
- **THEN** the selection is cleared and normal navigation remains available
