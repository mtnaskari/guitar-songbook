# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-14

### Added
- «📄 دانلود PDF» button on every song: a clean A4 PDF (300 dpi, 10 mm margins) with the title, the score and the notes; a system is never split across pages, and long songs get page numbers.
- «📄 PDF همه» button in the toolbar for one PDF with every song.

### Changed
- The Guitar Pro download button is now labelled «⬇ Guitar Pro».

### Fixed
- Printing cut off the score when the browser window was wider than the paper. «🖨 چاپ» now prints the same A4 pages as the PDF, whatever the window size.

## [0.2.0] - 2026-12-14

### Removed
- Sheet-music recognition from photos, images and PDFs (the camera button, the scan dialog and the API-key settings). Image and PDF files are no longer accepted by «باز کردن فایل».

### Security
- An API key saved by 0.1.0 is deleted from the browser's storage when the page loads.

### Changed
- «بازگشت دو آهنگ نمونه» moved from the settings dialog into the help section.

## [0.1.0] - 2026-12-14

### Added
- Songbook page that shows standard notation and guitar tablature together (alphaTab), with repeats, voltas, Fine and D.C. al Fine.
- Editing songs as alphaTex text with live preview and readable parse errors.
- Sheet-music recognition from camera photos, images or PDF pages using the Claude API with the user's own key, with automatic repair of invalid output.
- Import of Guitar Pro, MusicXML, capella and alphaTex files, including drag and drop; multi-track files get a track selector.
- Download of any song as a Guitar Pro (`.gp`) file.
- Playback with a cursor, print / save as PDF with one song per A4 page.
- Glossary of notation and tablature symbols at the bottom of the page.
- Two sample songs: «سگ لنگ» and «ولگا».

[Unreleased]: https://github.com/mtnaskari/guitar-songbook/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/mtnaskari/guitar-songbook/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/mtnaskari/guitar-songbook/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mtnaskari/guitar-songbook/releases/tag/v0.1.0
