# Changelog

Every notable change to `@maleus/xlsx`, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

A breaking change names its entry in the migration recipe: the first version of every major ships one under `migrations/`, at the root of the package, written to be applied step by step — by a person or by a coding agent.

## [1.0.1] — 2026-12-10

### Fixed

- The recipe `migrations/1.0.0.md` finds every row object still written `{ sheet, data }`: its Detect rubric of `sheet-row-values` starts from the sources piped into `writeWorkbook` and searches the keys in any order, shorthand and multi-line objects included, where it missed `{ sheet: name, data }`. Its Verify rubric requires the export test that reads two sheets back. The library itself does not change.

## [1.0.0] — 2026-12-09

The first stable release of 1.x, published under the `latest` dist-tag. This section gathers every change since 0.5.1, so that a consumer coming from it reads this one; the release candidates' sections below record them as they shipped.

### Changed

All breaking; recipe: [migrations/1.0.0.md](migrations/1.0.0.md).

- **Breaking** — `listSheets` is `peekSheets` (`peek-sheets`).
- **Breaking** — `xlsxRows` is `readRows`, and `XlsxRowsOptions` is `ReadRowsOptions` (`read-rows`).
- **Breaking** — a row is `{ row, values }`: `row` is its 0-based position in the sheet, so a row after a gap says where it sits (`row-object`).
- **Breaking** — `SheetInfo` is `{ name, sheetId, state }`: `state` tells `hidden` from `veryHidden`, and `sheetId` is the identifier the workbook declares (`sheet-info-state`).
- **Breaking** — a sheet whose state the format does not define, or that declares no numeric `sheetId`, is refused with `CORRUPT` (`unknown-sheet-state-corrupt`).
- **Breaking** — `xlsxWriteStream` is `writeWorkbook`, and `XlsxWriteStreamOptions` is `WriteWorkbookOptions` (`write-workbook`).
- **Breaking** — a row naming its sheet carries `values`, not `data` (`sheet-row-values`).
- **Breaking** — `XlsxErrorCode` is documented as open: a minor version may add a code (`error-code-open-union`).

### Added

- `inspectSheet`: everything a sheet declares besides its cells — merged ranges, data validations and conditional formats (`x14` included), tables, comments, hyperlinks, panes, column definitions, hidden rows, protection, autofilter, picture count. Every part read is charged against the byte budget, and so are the copy of its target each hyperlink receives and the memory every record built from those parts takes beyond its text.
- `inspectWorkbook`: sheets, defined names, document properties, date system, the extensions the workbook declares, the kinds of parts the package carries, and the cell styles — each with its alignment, referring by index (`numFmtRef`, `fontRef`, `fillRef`) to the number formats, fonts and fills held once in their own tables — as ECMA-376 declares them. Reads no sheet.
- `readCells`, a stream of every cell a sheet declares with its type, its formula — shared formulas expanded — and the index of its style, bounded by a new `maxCells` budget and the `CELL_BUDGET_EXCEEDED` code.
- `parseRef` and `toA1`, pure helpers between an A1 reference and 0-based positions.
- The package ships this changelog, and a migration recipe for every breaking version under `migrations/`.
- Release candidates are published under the `next` dist-tag; `latest` only ever names a stable version.

### Fixed

- `writeWorkbook` (`xlsxWriteStream` in 0.5) no longer stalls while the finished file streams out to a consumer slower than the assembly. Once the readable buffer passed its high-water mark the stream waited for the writable side's `drain`, which never fires after `end()`: the output stopped part way with no error, the writing thread stayed blocked and the spill files stayed on disk until the stream was destroyed. It now resumes on the next read, and destroying the stream ends that wait.

### Security

- `readRows` (`xlsxRows` in 0.5) charges the text its cells copy from shared strings against `maxDecompressedBytes`, as `readCells` does. A cell names a shared string by its index, so a workbook of a few kilobytes repeating one long string on every row asked for gigabytes of text, under the budget, and exhausted the memory of the process instead of being refused. The cell that crosses the budget is refused with `DECOMPRESSED_BUDGET_EXCEEDED`, before its text is copied. A workbook read under a tight budget can be refused where it was accepted, when its rows repeat long strings.

## [1.0.0-rc.2] — 2026-11-15

The second release candidate of 1.0.0, published under the `next` dist-tag.

### Added

- `inspectWorkbook` restores `extensions`: the `uri` of each extension the workbook declares in its own extension list, such as `GoogleSheetsCustomDataVersion2` for a Google Sheets export.

### Fixed

- `inspectWorkbook` reads `date1904` from the workbook's own `workbookPr` only. A workbook in the 1904 date system that also declares the Excel 2013+ extension carrying an `x15:workbookPr` was reported with `date1904: false`, which shifted every serial date read from it by four years.

## [1.0.0-rc.1] — 2026-11-12

The first release candidate of 1.0.0, published under the `next` dist-tag.

### Changed

All breaking; recipe: [migrations/1.0.0.md](migrations/1.0.0.md).

- **Breaking** — `listSheets` is `peekSheets` (`peek-sheets`).
- **Breaking** — `xlsxRows` is `readRows`, and `XlsxRowsOptions` is `ReadRowsOptions` (`read-rows`).
- **Breaking** — a row is `{ row, values }`: `row` is its 0-based position in the sheet, so a row after a gap says where it sits (`row-object`).
- **Breaking** — `SheetInfo` is `{ name, sheetId, state }`: `state` tells `hidden` from `veryHidden`, and `sheetId` is the identifier the workbook declares (`sheet-info-state`).
- **Breaking** — a sheet whose state the format does not define, or that declares no numeric `sheetId`, is refused with `CORRUPT` (`unknown-sheet-state-corrupt`).
- **Breaking** — `xlsxWriteStream` is `writeWorkbook`, and `XlsxWriteStreamOptions` is `WriteWorkbookOptions` (`write-workbook`).
- **Breaking** — a row naming its sheet carries `values`, not `data` (`sheet-row-values`).
- **Breaking** — `XlsxErrorCode` is documented as open: a minor version may add a code (`error-code-open-union`).

### Added

- `inspectSheet`: everything a sheet declares besides its cells — merged ranges, data validations and conditional formats (`x14` included), tables, comments, hyperlinks, panes, column definitions, hidden rows, protection, autofilter, picture count. Every part read is charged against the byte budget, and so are the copy of its target each hyperlink receives and the memory every record built from those parts takes beyond its text.
- `inspectWorkbook`: sheets, defined names, document properties, date system, the kinds of parts the package carries, and the cell styles — each with its alignment, referring by index (`numFmtRef`, `fontRef`, `fillRef`) to the number formats, fonts and fills held once in their own tables — as ECMA-376 declares them. Reads no sheet.
- `readCells`, a stream of every cell a sheet declares with its type, its formula — shared formulas expanded — and the index of its style, bounded by a new `maxCells` budget and the `CELL_BUDGET_EXCEEDED` code.
- `parseRef` and `toA1`, pure helpers between an A1 reference and 0-based positions.
- The package ships this changelog, and from 1.0.0 on a migration recipe for every breaking version under `migrations/`.
- Release candidates are published under the `next` dist-tag; `latest` only ever names a stable version.

## [0.5.1] — 2026-11-11

### Security

- `zip` is updated to 9.5.0, which fixes [GHSA-m665-v7pm-7grj](https://github.com/advisories/GHSA-m665-v7pm-7grj), [GHSA-9hj8-73fh-9963](https://github.com/advisories/GHSA-9hj8-73fh-9963), [GHSA-hjqx-j4rw-g7xv](https://github.com/advisories/GHSA-hjqx-j4rw-g7xv), [GHSA-8hxf-qr8p-62x4](https://github.com/advisories/GHSA-8hxf-qr8p-62x4) and [GHSA-q7v9-x93c-xqv3](https://github.com/advisories/GHSA-q7v9-x93c-xqv3). None of them is reachable through this package, which reads archives through their central directory, never extracts them, and builds `zip` with `deflate` as its only codec. Every 8.x release of `zip` has been yanked upstream.
- `calamine` is updated to 0.38.0 and `rust_xlsxwriter` to 0.102.0, the first releases built on `zip` 9.

### Changed

- An archive with an entry that inflates past its declared size is refused with `CORRUPT` as soon as the output passes the declared size, instead of with `DECOMPRESSED_BUDGET_EXCEEDED` once `maxDecompressedBytes` is reached.

### Fixed

- Writing reports `IO` when the temporary file for a new worksheet cannot be created, instead of panicking.

## [0.5.0] — 2026-11-05

The first version this changelog records.
