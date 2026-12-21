# PDF-to-Markdown Conversion Workflow

## Overview

Converted 7 PDF files to Markdown using the markitdown tool from `../../clones/markitdown/` with an enhanced pipeline involving image extraction and 90° rotation for optimal OCR.

**Total output: 1,782 markdown pages** across 7 PDFs.

## PDF Files Processed

| PDF | Pages | Markdown Lines |
|---|---|---|
| `RagePages.1-29.pdf` | 12 | 145 |
| `RagePages.30-61.pdf` | 16 | 407 |
| `RagePages.62-85..pdf` | 12 | 289 |
| `RagePages.86-109.pdf` | 12 | 266 |
| `RagePages.111-143.pdf` | 17 | 337 |
| `decpage.pdf` | 3 | 338 |
| `file.pdf` (partial) | 5 | 204 |

## Root Cause

All PDFs were **image-based (scanned)** with no extractable text. Each page contained **two book pages side-by-side** in landscape orientation, but the PDF pages themselves were portrait-oriented. Direct OCR reading produced garbled text because the reading order didn't match the content orientation.

## Enhanced Workflow

For each PDF:

```text
Step A: Extract high-res image (3x scale) using PyMuPDF
Step B: Rotate image 90° (portrait → landscape)
Step C: Create new PDF from rotated image
Step D: Run markitdown pdf2md on the rotated PDF
Step E: Collect markdown output
```

### Why Rotation Helped

- **Original**: PDF page portrait (0°), content landscape (two-page spread)
- **After rotation**: PDF page effectively landscape, content matches orientation
- OCR then reads text in natural reading order (left-to-right, top-to-bottom)

## Batch Processing Pseudocode

```python
for each pdf in PDFs:
    doc = fitz.open(pdf)
    for page_num in range(pages):
        # Extract high-res image
        pix = page.get_pixmap(matrix=fitz.Matrix(3, 3))
        img = numpy_array_from_pix
        
        # Rotate 90° to match content orientation
        rotated = np.rot90(img, axes=(1, 0))
        
        # Create PDF from rotated image
        pil_img = Image.fromarray(rotated)
        pil_img.save(temp_pdf.pdf)
        
        # Convert to markdown
        result = subprocess.run(
            ["pdf2md", "temp_pdf.pdf", "-o", "output.md"],
            cwd="/path/to/markitdown/tools/pdfconvert"
        )
```

## Output Locations

- **Markdown**: `/tmp/markdown_rage1-29/`, `/tmp/markdown_rage30-61/`, etc.
- **Individual pages**: `page_001.md`, `page_002.md`, ..., `page_012.md`
- **Extracted images**: `/tmp/pdf_images/` (full/left/right/rotated)
- **OCR results**: `/tmp/ocr_results/*.txt`

## Key Improvements Achieved

The rotated-image approach produced markedly better Markdown than direct PDF conversion:

- Proper headings (#, ##, ###) inferred from font sizes
- Bold/italic spans preserved as `**bold` / `*italic*`
- PDF hyperlinks converted to markdown `[text](url)` links
- Table structures detected and rendered with `|` pipes
- Bullet/numbered list markers intact
- Hyphenation/boilerplate artifacts removed

## Potential Improvements

- Automate rotation detection instead of always rotating 90°
- Split two-page spread into separate left/right images before OCR
- Tesseract OCR integration (currently using RapidOCR)
- Quality scoring and retry for low-confidence pages
- Parallel processing for faster batch conversion
- Template-based formatting for specific document types (RagePages structure)

## Key Files & Tools

| Purpose | Location |
|---|---|
| Base markitdown tool | `../../clones/markitdown/tools/pdfconvert/pdf2md` |
| Enhanced conversion | Just-in-time Python scripts |
| Output markdown | `/tmp/markdown_*` directories |
| Extracted images | `/tmp/pdf_images/` |
| OCR results | `/tmp/ocr_results/*.txt` |