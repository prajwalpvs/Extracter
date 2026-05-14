# PDF Extractor

A fast, privacy-first PDF data extraction tool that runs entirely in the browser — no uploads, no servers, no data leaves your machine.

## Features

- **Text extraction** — full text pulled page by page with page markers
- **Table detection** — heuristic detection of multi-column tabular data
- **Metadata viewer** — title, author, creator, dates, page count, PDF version
- **In-page search** — highlight matches, navigate with ↑ ↓ or Enter
- **Export** — download as TXT, CSV, or JSON
- **Copy to clipboard** — one click

## Usage

1. Open `index.html` in any modern browser
2. Drop a PDF onto the upload zone or click **Choose File**
3. Wait for extraction to complete
4. Browse tabs: **Text**, **Tables**, **Metadata**
5. Export or copy as needed

No install. No dependencies to manage. No internet required after page load.

## Tech

| Dependency | Purpose |
|---|---|
| [PDF.js 3.11](https://mozilla.github.io/pdf.js/) | PDF parsing (loaded from CDN) |
| [Inter](https://fonts.google.com/specimen/Inter) | Font (loaded from Google Fonts) |

Everything else is vanilla HTML, CSS, and JavaScript.

## Limitations

- Password-protected PDFs are not supported
- Table detection is heuristic — works best on PDFs with clear column spacing
- Scanned/image-only PDFs produce no text (no OCR)
- Very large PDFs (100MB+) may be slow depending on browser memory

## Privacy

All processing happens client-side via the [PDF.js](https://mozilla.github.io/pdf.js/) library. No file content is ever transmitted to any server.
