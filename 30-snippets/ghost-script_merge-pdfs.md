---
type: snippet
language: bash
date: 2026-12-23
tags:
  - linux
---
# Merge Multiple PDFs into One

## What it does
Combine several PDF files sequentially into a single document
## Snippet
```bash
gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=merged.pdf file1.pdf file2.pdf file3.pdf
```

## Notes
- **`-dBATCH` & `-dNOPAUSE`**. Processes all pages automatically and exits without prompting you to press Enter between pages.
- **`-sDEVICE=...`**. Sets the output format (e.g., `pdfwrite`, `png16m`, `jpeg`, `pnggray`).
- **`-o merged.pdf`**. Shorthand flag you can use in place of `-dBATCH -dNOPAUSE -sOutputFile=output.pdf`.