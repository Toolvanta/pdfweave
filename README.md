# PDF Studio (pdfweave.netlify.app)

PDF Studio is a set of 42 PDF tools for converting, organising, editing, printing, signing and protecting PDF files, all running inside the visitor's browser so the file never leaves the device. It is for students, office staff, freelancers and small businesses who handle PDFs every day and do not want to upload a bank statement or a CNIC scan to an unknown server. This README is the build prompt: an AI agent given only this file should be able to finish the site to a high standard.

## 1. Project at a glance

| Item | Value |
|---|---|
| Folder | `.` (repo root) |
| Live URL | https://pdfweave.netlify.app |
| Category | B. PDF & Documents |
| Sister projects | Docs Kit (`apps/fileconvertly`, fileconvertlab.netlify.app), Business Document Maker (`apps/dockit`, toolvanta-dockit.netlify.app), Office Letter Generator (`apps/letterkit`, letterkit.netlify.app), Printables (`apps/printkit`, toolvanta-printkit.netlify.app) |
| Local dev port | 4012 (`npm run dev`, then http://localhost:4012) |
| Tools ready | 0 of 42. Every page is a placeholder `ToolPage` with a "Coming soon" line, so the live site shows only the coming-soon page |
| Audience 1: students and applicants | Merging transcripts, degree scans and a CNIC copy into one file for a university or HEC portal, shrinking it under the portal's size limit, and turning phone photos of notes into a PDF |
| Audience 2: office and admin staff | Splitting a 120 page scanned file into one PDF per employee, adding page numbers and a "CONFIDENTIAL" watermark, stamping and signing approvals, removing blank pages from a duplex scan |
| Audience 3: freelancers and small businesses | Signing a contract sent as PDF, filling a vendor registration form, password protecting an invoice batch, redacting a bank account number before sharing a statement |
| Audience 4: people who print at home or at a print shop | Making a booklet from an A4 PDF, printing two or four pages per sheet to save paper, tiling a poster over several A4 sheets, doing manual double-sided printing on a single-sided printer |
| One-line promise | Every common PDF job, done in your browser, with your file never uploaded. |

## 2. Prompt for the AI agent

You are building PDF Studio, a free PDF toolkit at pdfweave.netlify.app, inside a Next.js monorepo (`.` (repo root)). The goal is a site people bookmark because it does the PDF job they came for in one or two clicks, shows them exactly what will change before it changes, and never uploads their file.

The users are students applying to universities and jobs, office and admin staff, freelancers and small shops, and people printing at home. They arrive with a concrete task: merge five scans into one file under a size limit, sign a contract, split a long scan, remove a password they know, print a booklet. Many are on mid-range Android phones on 4G, many are in Pakistan, India and the Gulf, and many do not read English as a first language.

The standard to beat is the big upload-based online PDF suites: polished, fast, but they upload every file, cap free use, and push sign-ups. Match their breadth and polish, then win on privacy, on previews (thumbnails of every page before export), on honest limits, and on print tools those suites treat as an afterthought.

Hard constraints:

- Browser only. No server, no upload, no database, no paid API. PDF work runs in Web Workers with pdf-lib for writing and pdf.js (`pdfjs-dist`) for rendering and text; OCR uses tesseract.js loaded on demand.
- Next.js static export (`output: "export"`). Page shells, intros, steps and FAQs are server-rendered at build time; tools are client islands.
- English at the root plus 10 locales: es, pt, fr, de, ru, ar, ur, hi, id, zh, with RTL for Arabic and Urdu (section 6).
- The visual identity in section 5: Fraunces and Source Sans 3, brand red `#D53838` on warm cream, the sidebar layout and the ribbon bookmark detail. Replace the scaffold's Inter, Poppins and `#ff8a65`.
- Technical SEO in section 7 and on-page SEO in section 8, word for word where titles and descriptions are given.
- The quality bar in section 9: no stock phrases, no em or en dashes, typed code, tested pure functions in `lib/`.

Order of work:

1. Apply the identity: fonts, tokens, sidebar shell, logo files.
2. Build the shared PDF core in `lib/`: file loading, page thumbnails, page-range parser, worker pool, download and ZIP helpers, with unit tests.
3. Build tools in the order given at the end of section 3, marking each `ready: true` only when it meets its spec, has tests, and passes the bundle check.
4. Add English content (section 8), then locales in the rollout order in section 6.
5. Finish technical SEO, legal pages, sponsor list, Lighthouse and link checks, then deploy.

Never invent features in copy, never claim a result the code does not produce, and never send file names or contents to analytics.

## 3. Tools and features

Every tool is Coming soon today. Priority: P1 is high search demand and core to the promise, P2 is strong demand, P3 is niche but cheap once the core exists.

| Tool | Route | Status | Priority |
|---|---|---|---|
| PDF to Images | `/` | Coming soon | P1 |
| Images to PDF | `/images-to-pdf/` | Coming soon | P1 |
| Markdown to PDF | `/markdown-to-pdf/` | Coming soon | P3 |
| HTML to PDF | `/html-to-pdf/` | Coming soon | P3 |
| Text to PDF | `/text-to-pdf/` | Coming soon | P3 |
| PDF to Text | `/pdf-to-text/` | Coming soon | P1 |
| OCR | `/ocr/` | Coming soon | P2 |
| Scan to PDF | `/scan-to-pdf/` | Coming soon | P2 |
| Extract Images | `/extract-images/` | Coming soon | P2 |
| Search Many PDFs | `/search-many-pdfs/` | Coming soon | P3 |
| Compare Two PDFs | `/compare-two-pdfs/` | Coming soon | P2 |
| Offline Viewer | `/offline-viewer/` | Coming soon | P3 |
| Merge | `/merge-pdf/` | Coming soon | P1 |
| Split | `/split/` | Coming soon | P1 |
| Extract Pages | `/extract-pages/` | Coming soon | P1 |
| Page Organizer | `/page-organizer/` | Coming soon | P1 |
| Blank Page Remover | `/blank-page-remover/` | Coming soon | P2 |
| Annotator | `/pdf-annotator/` | Coming soon | P2 |
| Watermark | `/watermark/` | Coming soon | P2 |
| Page Numbers, Header & Footer | `/page-numbers-header-and-footer/` | Coming soon | P2 |
| Bookmarks Editor | `/bookmarks-editor/` | Coming soon | P3 |
| Night Mode | `/night-mode/` | Coming soon | P3 |
| N-up Pages | `/n-up-pages/` | Coming soon | P2 |
| Booklet Maker | `/booklet-maker/` | Coming soon | P2 |
| Poster Tiling | `/poster-tiling/` | Coming soon | P3 |
| Bleed & Margins | `/bleed-and-margins/` | Coming soon | P3 |
| Manual Duplex Reorder | `/manual-duplex-reorder/` | Coming soon | P3 |
| Compress | `/compress-pdf/` | Coming soon | P1 |
| Grayscale | `/grayscale/` | Coming soon | P2 |
| Resize Pages | `/resize-pages/` | Coming soon | P2 |
| Flatten | `/flatten/` | Coming soon | P2 |
| Crop & Margins | `/crop-and-margins/` | Coming soon | P2 |
| Sign PDF | `/sign-pdf/` | Coming soon | P1 |
| Form Filler | `/form-filler/` | Coming soon | P2 |
| Signature Maker | `/signature-maker/` | Coming soon | P2 |
| Stamp Maker | `/stamp-maker/` | Coming soon | P3 |
| Initials on Every Page | `/initials-on-every-page/` | Coming soon | P3 |
| Password Protect | `/password-protect/` | Coming soon | P1 |
| Unlock | `/unlock/` | Coming soon | P1 |
| Redactor | `/redactor/` | Coming soon | P2 |
| Metadata Editor | `/metadata-editor/` | Coming soon | P3 |
| Attachment Extractor | `/attachment-extractor/` | Coming soon | P3 |

### Shared rules for every tool

These apply to all 42 specs below, so each spec lists only what is specific to it.

- **File intake:** drop zone, file picker and paste. Accepts `.pdf` by MIME type and by the `%PDF-` header, not by extension alone. Size soft limit 200 MB per file with a warning ("Large files may be slow on phones") rather than a hard block; page soft limit 1,000.
- **Encrypted input:** if pdf.js reports a password, show an inline password field ("This PDF is locked. Enter the password to open it here; it is never stored."). A wrong password shows "That password did not open the file."
- **Damaged input:** pdf-lib loads with `ignoreEncryption: false` and `throwOnInvalidObject: false`; if loading still fails, say "This file looks damaged. Try opening and re-saving it in another PDF reader first."
- **Page ranges:** one shared parser in `lib/pageRange.ts` accepts `1-3, 5, 8-`, `odd`, `even`, `last`, `last-2` and rejects out-of-range pages with the page count in the message. Unit tested.
- **Output names:** `<original-name>-<action>.pdf` (for example `transcript-merged.pdf`), ZIP for multiple outputs.
- **Workers:** pdf-lib and pdf.js run in a worker; the UI shows per-page progress and a Cancel button.
- **Privacy:** files stay in memory and are released after download. Only settings are saved in `localStorage` under `pdfweave:<tool>:settings`. Each tool has "Clear saved settings".

### PDF to Images (`/`)

The home tool. Turns each PDF page into an image.

- **Default flow:** drop a PDF, every page renders as a thumbnail, press "Download all as JPG" to get a ZIP at 150 DPI, quality 85.
- **Inputs and controls:** format (JPG, PNG, WebP); resolution 72, 150, 200, 300 DPI or custom 36 to 600; JPG/WebP quality 40 to 100 (default 85); page range; background for transparent PNG (white or transparent).
- **Outputs:** thumbnail grid with per-page download, "Download all" ZIP, file size estimate per page, copy a single page image to the clipboard.
- **Advanced options:** render annotations on or off; render form field values; long-edge pixel cap (default 6,000 px) so phones do not run out of memory.
- **Validation and edge cases:** 300 DPI on an A0 drawing exceeds canvas limits, so clamp and say "Lowered to 180 DPI for page 4 to fit your browser's limit"; pages with different sizes; rotated pages keep their visible orientation.
- **Presets and examples:** "For WhatsApp" (JPG 150 DPI), "For print" (PNG 300 DPI), "For slides" (PNG 200 DPI).
- **Formula or method:** pixel width = page width in points / 72 x DPI. pdf.js `page.render` to `OffscreenCanvas`, then `convertToBlob`.
- **Privacy note:** rendering happens in a worker in memory; nothing is uploaded and only the chosen format and DPI are saved.

### Images to PDF (`/images-to-pdf/`)

- **Default flow:** drop photos or scans, they appear in order of file name, press "Make PDF": A4 portrait, each image fitted with 10 mm margins.
- **Inputs and controls:** page size (A4, Letter, Legal, A5, "Same as image"); orientation (auto per image, portrait, landscape); margin 0 to 30 mm (default 10); fit (fit, fill and crop, actual size at 300 DPI); drag to reorder; rotate per image in 90 degree steps.
- **Outputs:** live page preview, final PDF, size shown before download.
- **Advanced options:** downscale images to a max long edge (default 2,480 px, A4 at 300 DPI) and JPEG quality 60 to 95 so a 12 MB phone photo does not become a 12 MB page; read EXIF orientation; HEIC input where the browser can decode it, with a clear message where it cannot.
- **Validation and edge cases:** unsupported formats (TIFF in most browsers) get "This browser cannot read TIFF; convert it to PNG first"; 200+ images processed in batches; transparent PNG composited on white.
- **Presets and examples:** "CNIC front and back on one A4 page" (two images stacked, actual ID card size 85.6 x 54 mm per ISO/IEC 7810 ID-1, verify before launch), "Assignment pages", "Receipts for a claim".
- **Formula or method:** pdf-lib `embedJpg`/`embedPng` after canvas re-encode; scale = min((page width - 2 x margin) / image width, (page height - 2 x margin) / image height).
- **Privacy note:** images never leave the browser; page size and margin preferences are saved.

### Markdown to PDF (`/markdown-to-pdf/`)

- **Default flow:** paste or open a `.md` file; a styled A4 preview appears; press "Save as PDF" which opens the browser print dialog with a print stylesheet so text stays selectable.
- **Inputs and controls:** editor with syntax highlighting; theme (Plain, Report, Notes); base font size 10 to 14 pt; page size A4 or Letter; margins 15 to 30 mm; table of contents on or off; page break before each H1.
- **Outputs:** print-ready preview, PDF through the print dialog, HTML export.
- **Advanced options:** GitHub Flavoured Markdown tables and task lists, code highlighting, header and footer text with page numbers via CSS paged media where supported.
- **Validation and edge cases:** raw HTML in Markdown is sanitised (DOMPurify); remote images are blocked by default with a note, because fetching them would leak the visitor's IP to that host; very long tables wrap.
- **Presets and examples:** a sample README, meeting minutes, a one-page CV.
- **Formula or method:** markdown-it to HTML, rendered in a sandboxed iframe, `window.print()` with `@page` rules. Say clearly that direct download without the print dialog is not offered because it would rasterise the text.
- **Privacy note:** text stays in the tab; the draft autosaves to `pdfweave:markdown-to-pdf:draft` with a "Clear draft" button.

### HTML to PDF (`/html-to-pdf/`)

- **Default flow:** paste HTML or open a `.html` file; preview renders; "Save as PDF" uses the print dialog.
- **Inputs and controls:** paste box or file; page size; margins; scale 50 to 150 percent; print backgrounds on or off.
- **Outputs:** preview and PDF via print dialog; optional "Image PDF" download that rasterises each page with a warning that text will not be selectable.
- **Advanced options:** inject a custom print CSS block; hide elements by CSS selector before printing.
- **Validation and edge cases:** scripts never run (sandbox without `allow-scripts`); external CSS and images are not fetched unless the visitor ticks "Load remote files" with a privacy warning; the tool does not fetch a URL, and the page says why (CORS and privacy).
- **Presets and examples:** an email receipt saved as HTML, an exported web page.
- **Formula or method:** sandboxed iframe plus print; image mode renders with html-to-image into canvas then pdf-lib.
- **Privacy note:** nothing is fetched or uploaded by default; settings saved.

### Text to PDF (`/text-to-pdf/`)

- **Default flow:** paste text or open `.txt`; A4 PDF with 11 pt font and 20 mm margins downloads directly with selectable text.
- **Inputs and controls:** font (Source Sans 3, a monospace font, Noto Naskh Arabic, Noto Nastaliq Urdu, Noto Sans Devanagari), size 8 to 16 pt, line spacing 1.0 to 2.0, page size, margins, page numbers on or off.
- **Outputs:** direct PDF download (pdf-lib with fontkit and embedded subset font).
- **Advanced options:** keep tabs as spaces (2, 4, 8); wrap long lines or truncate (for logs); title line on page 1.
- **Validation and edge cases:** Urdu and Arabic need shaping: use a shaping-capable path (harfbuzzjs) or fall back to the print route with a message; mixed scripts; text files in Windows-1256 or UTF-16 detected and decoded.
- **Presets and examples:** server log, poem, Urdu notice.
- **Formula or method:** greedy line breaking using `font.widthOfTextAtSize`; lines per page = floor((page height - margins) / (size x spacing)).
- **Privacy note:** text stays in the tab; font and size are saved.

### PDF to Text (`/pdf-to-text/`)

- **Default flow:** drop a PDF; the text of all pages shows in a reading pane; "Copy all" and "Download .txt".
- **Inputs and controls:** page range; layout mode (reading order, keep line breaks, one paragraph per block); add page separators `--- Page 3 ---`.
- **Outputs:** text pane, `.txt`, `.md` with page headings, word and character counts.
- **Advanced options:** remove hyphenation at line ends; join lines inside paragraphs; strip repeated headers and footers found on more than 60 percent of pages.
- **Validation and edge cases:** scanned PDFs return no text: detect pages with fewer than 10 characters and offer "Run OCR on these 6 pages" linking to `/ocr/` with the file kept in memory; right-to-left text order for Arabic and Urdu PDFs; ligatures.
- **Presets and examples:** a research paper, a bank statement.
- **Formula or method:** pdf.js `getTextContent`, items sorted by y then x with a line tolerance of half the font height.
- **Privacy note:** text is never sent anywhere; only layout options are saved.

### OCR (`/ocr/`)

- **Default flow:** drop a scanned PDF or image; English OCR runs page by page; result is a searchable PDF (image plus invisible text layer) and a `.txt`.
- **Inputs and controls:** languages (English, Urdu, Arabic, Hindi, Spanish, French, German, Portuguese, Russian, Indonesian, Chinese Simplified), up to 3 at once; page range; deskew on or off; DPI for rendering 200 or 300.
- **Outputs:** searchable PDF, text, per-page confidence score, highlighted low-confidence words.
- **Advanced options:** page segmentation mode (auto, single column, single block); keep the original image quality or recompress.
- **Validation and edge cases:** language data is 10 to 20 MB per language, so download it only after the visitor picks it, show the size first, and cache it in the Cache Storage API; Urdu Nastaliq accuracy is lower than Naskh and the page must say so honestly; handwriting is not supported.
- **Presets and examples:** a scanned NADRA form, a printed university notice in Urdu, an old typed letter.
- **Formula or method:** tesseract.js in a worker; text layer drawn with pdf-lib at the word boxes with rendering mode invisible.
- **Privacy note:** OCR runs in the browser; language data comes from the site's own static files, not a third-party CDN; selected languages are saved.

### Scan to PDF (`/scan-to-pdf/`)

- **Default flow:** allow the camera, point at a page, tap capture; the tool finds the page edges, straightens it, and adds it to a stack; "Make PDF" exports.
- **Inputs and controls:** camera choice; auto capture when steady on or off; filter (Original, Document black and white, Greyscale, Photo); crop handles on four corners; page size A4 or Letter or "Fit to scan".
- **Outputs:** page stack with reorder and retake, PDF, optional "Run OCR" hand-off.
- **Advanced options:** flash or torch toggle where supported; scan resolution cap; file upload fallback for desktops without a camera.
- **Validation and edge cases:** camera permission denied ("Camera access is off. You can still add photos from your gallery."); low light warning; pages detected skewed beyond 30 degrees ask for manual corners; iOS Safari needs a user tap to start the stream.
- **Presets and examples:** receipts for an expense claim, a signed form, handwritten class notes.
- **Formula or method:** edge detection and four-point perspective transform (a small OpenCV.js build loaded on demand, or a hand-written Canny plus contour step); adaptive threshold for black and white.
- **Privacy note:** the camera stream is never recorded or sent; captured pages live in memory until export; only the filter choice is saved.

### Extract Images (`/extract-images/`)

- **Default flow:** drop a PDF; every embedded image is listed with size and page; "Download all" gives a ZIP of originals.
- **Inputs and controls:** minimum size filter (ignore images under 50 x 50 px by default, to skip icons); page range; output as original or convert to PNG.
- **Outputs:** grid with dimensions, format (JPEG, JPX, Flate) and page number; single or ZIP download.
- **Advanced options:** de-duplicate identical images by hash; include image masks (soft masks applied for PNG output).
- **Validation and edge cases:** CMYK JPEGs convert to sRGB for preview; JBIG2 and CCITT images may not decode in the browser and are listed as "Cannot export this image type" rather than failing; vector drawings are not images and the FAQ says so.
- **Presets and examples:** product photos from a supplier catalogue, figures from a thesis.
- **Formula or method:** walk page resources with pdf-lib for `/XObject` of `/Subtype /Image`; DCTDecode streams are copied as `.jpg` byte for byte.
- **Privacy note:** in-memory only; filter settings saved.

### Search Many PDFs (`/search-many-pdfs/`)

- **Default flow:** drop a folder or many PDFs; text is indexed in a worker; type a word to see matches grouped by file and page with context.
- **Inputs and controls:** search box with whole word and match case toggles; phrase search in quotes; file filter.
- **Outputs:** result list with 80 characters of context, click to open the page preview with the match highlighted, export results as CSV (file, page, snippet).
- **Advanced options:** regular expressions; accent-insensitive search; Urdu and Arabic normalisation (alef and yeh variants).
- **Validation and edge cases:** scanned files without text are flagged "No text layer, run OCR first"; 500 files of 50 pages: index lazily and show progress; folder drop uses `webkitGetAsEntry`.
- **Presets and examples:** find an invoice number across a year of supplier bills; find every mention of a clause in contract drafts.
- **Formula or method:** pdf.js text per page into an in-memory inverted index (MiniSearch or a small custom index).
- **Privacy note:** the index is held in memory and discarded on close; not stored.

### Compare Two PDFs (`/compare-two-pdfs/`)

- **Default flow:** drop the old and new versions; a side-by-side view shows text changes highlighted, with a list of changed pages.
- **Inputs and controls:** mode (text diff, visual overlay); sync scroll; ignore whitespace and case.
- **Outputs:** change list (added, removed, changed words per page), a PDF report with highlights, a `.txt` unified diff.
- **Advanced options:** visual mode renders both pages and shows pixel differences in red and blue at a threshold of 0 to 64; page alignment when pages were inserted.
- **Validation and edge cases:** different page counts; a scanned version against a digital one (suggest OCR); very long documents diff in a worker per page.
- **Presets and examples:** contract draft v3 against v4; a tender document re-issued with changes.
- **Formula or method:** word-level Myers diff (`diff` package) on extracted text; visual mode uses per-pixel difference of rendered canvases.
- **Privacy note:** both files stay local; display preferences saved.

### Offline Viewer (`/offline-viewer/`)

- **Default flow:** open a PDF and read it with thumbnails, search, zoom and page jump; works with no connection after the first visit.
- **Inputs and controls:** zoom (fit width, fit page, 50 to 400 percent), single or two-page view, rotate view, search, thumbnails sidebar, outline panel.
- **Outputs:** viewing, print, download a copy.
- **Advanced options:** a service worker caches the viewer shell only (never documents); "Remember last page" per file hash.
- **Validation and edge cases:** huge files render pages lazily; password-protected files use the shared password field.
- **Presets and examples:** reading a textbook chapter on a train with no signal.
- **Formula or method:** pdf.js viewer components with a custom shell in this project's style.
- **Privacy note:** the file is never cached; last page per file hash is stored in `pdfweave:offline-viewer:positions` with a clear button.

### Merge (`/merge-pdf/`)

- **Default flow:** drop two or more PDFs; they appear as cards in drop order; drag to reorder; "Merge" downloads one PDF.
- **Inputs and controls:** reorder by drag or by "Sort by name" and "Reverse"; per file page range; rotate a file; insert a blank page between files on or off.
- **Outputs:** merged PDF, page count and final size shown before download.
- **Advanced options:** keep bookmarks and add one bookmark per source file named after it; keep form fields (rename clashing field names); mix in images (JPG, PNG) as pages.
- **Validation and edge cases:** one locked file stops the merge with the password field on that card only; mixed page sizes are kept as is unless "Fit all to A4" is ticked; 2 GB total memory warning.
- **Presets and examples:** "Application pack": CV, degree, transcript, CNIC; "Monthly bills".
- **Formula or method:** pdf-lib `copyPages` into a new document.
- **Privacy note:** in-memory only; sort and bookmark options saved.

### Split (`/split/`)

- **Default flow:** drop a PDF; default split is "every page"; download a ZIP.
- **Inputs and controls:** mode (every N pages, by ranges `1-3, 4-9`, at bookmarks, by size under X MB, odd and even); file name pattern `{name}-{n}`.
- **Outputs:** list of parts with page counts and sizes, ZIP or single downloads.
- **Advanced options:** split by text found on a page (for example every page containing "Employee ID:") for batch payslip scans.
- **Validation and edge cases:** ranges that overlap are allowed but flagged; size mode cannot split a single page bigger than the limit and says which page.
- **Presets and examples:** a 120 page scan into 40 three-page employee files; a combined bank statement into months.
- **Formula or method:** pdf-lib `copyPages` per part; size mode adds pages until the serialised size passes the limit, then backs off one.
- **Privacy note:** local only; mode and pattern saved.

### Extract Pages (`/extract-pages/`)

- **Default flow:** drop a PDF, click thumbnails to select, "Extract" downloads a PDF of just those pages.
- **Inputs and controls:** click, shift-click and range box; "Select odd", "Select even", "Invert".
- **Outputs:** new PDF in selection order or original order (toggle).
- **Advanced options:** extract each selected page as its own PDF in a ZIP.
- **Validation and edge cases:** no selection disables the button with "Pick at least one page"; selection over 1,000 thumbnails uses virtual scrolling.
- **Presets and examples:** pull the signature page out of a contract; take chapter 3 of a book.
- **Formula or method:** pdf-lib `copyPages`.
- **Privacy note:** local only.

### Page Organizer (`/page-organizer/`)

- **Default flow:** drop one or more PDFs; all pages appear as a single grid; drag to reorder, rotate, delete, duplicate; "Save PDF".
- **Inputs and controls:** drag and drop, keyboard move (select then Alt+Arrow), rotate left and right, delete, duplicate, insert blank page (same size as neighbour), zoom slider for thumbnails.
- **Outputs:** reorganised PDF.
- **Advanced options:** undo and redo for every action (Ctrl+Z, Ctrl+Shift+Z); colour bar on each thumbnail showing which source file it came from.
- **Validation and edge cases:** deleting all pages blocks save; rotation is stored as `/Rotate` without re-rendering.
- **Presets and examples:** fix a scan where pages came out of the feeder in the wrong order.
- **Formula or method:** operations list applied with pdf-lib on save.
- **Privacy note:** local only; thumbnail size saved.

### Blank Page Remover (`/blank-page-remover/`)

- **Default flow:** drop a duplex scan; pages judged blank are pre-selected in red; "Remove 7 pages" saves.
- **Inputs and controls:** sensitivity slider 90 to 99.9 percent white (default 99.2); ignore margins 0 to 20 mm (to skip punch holes and scanner edges); manual override per page.
- **Outputs:** cleaned PDF and the count removed.
- **Advanced options:** treat pages with only a page number as blank; keep blank pages that are needed for double-sided layout (keep page count even).
- **Validation and edge cases:** near-blank pages with a faint "This page intentionally left blank" stay unless the slider is pushed; digital PDFs check text and drawing operators before pixels.
- **Presets and examples:** an office scanner duplex run where half the backs are empty.
- **Formula or method:** render at 50 DPI, ratio of pixels with luminance over 245 inside the margin box; for digital pages, no text items and no image XObjects counts as blank.
- **Privacy note:** local only; sensitivity saved.

### Annotator (`/pdf-annotator/`)

- **Default flow:** open a PDF; choose highlight, comment, pen or text; mark up pages; "Save" writes real PDF annotations readable in other viewers.
- **Inputs and controls:** highlight (4 colours), underline, strikeout, sticky note, free text (size 8 to 24 pt), freehand pen (1 to 6 pt), rectangle, arrow, eraser.
- **Outputs:** PDF with standard annotations, or a flattened copy; list of comments exportable as `.txt`.
- **Advanced options:** author name for comments; opacity; snap highlights to text lines.
- **Validation and edge cases:** existing annotations load and stay editable; text selection on scanned pages is not possible, so highlight falls back to a rectangle.
- **Presets and examples:** a teacher marking an assignment; reviewing a draft lease.
- **Formula or method:** pdf.js for rendering and text positions, pdf-lib low-level API to add `/Annot` dictionaries with appearance streams.
- **Privacy note:** local only; author name and colours saved.

### Watermark (`/watermark/`)

- **Default flow:** drop a PDF, type "CONFIDENTIAL", see a diagonal grey watermark on every page preview, download.
- **Inputs and controls:** text or image watermark; font size 12 to 120 pt; colour; opacity 5 to 80 percent (default 20); rotation -90 to 90 degrees (default 45); position (centre, tiled, top, bottom); page range; layer above or below content.
- **Outputs:** watermarked PDF.
- **Advanced options:** tiled spacing; add the date or recipient name as a variable (`{date}`, `{name}`) and batch export one copy per name from a pasted list.
- **Validation and edge cases:** say plainly that a watermark can be removed by a determined person and is a deterrent, not protection; Urdu text needs a shaped font path.
- **Presets and examples:** "DRAFT", "COPY", "For HEC attestation only" (example text, the visitor edits it).
- **Formula or method:** pdf-lib `drawText` or `drawImage` with `opacity` and `rotate`.
- **Privacy note:** local only; last watermark settings saved.

### Page Numbers, Header & Footer (`/page-numbers-header-and-footer/`)

- **Default flow:** drop a PDF; "Page 1 of 12" appears bottom centre on every page; download.
- **Inputs and controls:** format (`1`, `Page 1`, `Page 1 of N`, `1/N`, Roman); position (six spots); start number; skip first N pages; font size 8 to 14 pt; margin 5 to 25 mm; header text and footer text with `{page}`, `{total}`, `{date}`, `{filename}`.
- **Outputs:** numbered PDF.
- **Advanced options:** mirror left and right on facing pages; Bates numbering with prefix and zero padding (`ABC-000123`); numerals in Arabic-Indic or Devanagari digits for those locales.
- **Validation and edge cases:** rotated pages get numbers on their visible bottom edge; landscape pages; existing footers may overlap, so a preview is required.
- **Presets and examples:** thesis numbering starting after the title page; legal bundle with Bates numbers.
- **Formula or method:** pdf-lib `drawText` with position computed from the page's visible box after rotation.
- **Privacy note:** local only; format and position saved.

### Bookmarks Editor (`/bookmarks-editor/`)

- **Default flow:** open a PDF; the outline tree shows; add, rename, nest and point bookmarks at pages; save.
- **Inputs and controls:** tree with drag to nest, title field, target page, "Add from current page", "Generate from headings" (large text detection).
- **Outputs:** PDF with a new `/Outlines` tree; export outline as `.txt` indented list; import from the same format.
- **Advanced options:** open-state per node; bold and italic flags.
- **Validation and edge cases:** broken existing outline entries are listed and can be fixed; target page beyond the end is rejected.
- **Presets and examples:** add chapter bookmarks to a scanned textbook.
- **Formula or method:** pdf-lib low-level object creation of outline dictionaries with `/First`, `/Last`, `/Next`, `/Prev`, `/Parent`, `/Count`.
- **Privacy note:** local only.

### Night Mode (`/night-mode/`)

- **Default flow:** drop a PDF; pages render with dark background and light text; download for reading at night.
- **Inputs and controls:** scheme (dark grey, sepia, true black); keep images in original colours on or off; output DPI 100 to 200.
- **Outputs:** an image-based PDF, clearly labelled as such, plus a "read in the browser" mode that applies the filter without making a file.
- **Advanced options:** contrast boost; skip pages with photos.
- **Validation and edge cases:** output files are larger and text is not selectable; the page states both before export.
- **Presets and examples:** reading lecture slides in bed on a phone.
- **Formula or method:** render to canvas, invert luminance and preserve hue (convert to HSL, set L = 1 - L), detect image regions from pdf.js operator list to exclude.
- **Privacy note:** local only; scheme saved.

### N-up Pages (`/n-up-pages/`)

- **Default flow:** drop a PDF; 2 pages per A4 landscape sheet; download.
- **Inputs and controls:** pages per sheet 2, 4, 6, 8, 9, 16; sheet size A4, A3, Letter; order (left to right then down, down then right); gutter 0 to 15 mm; borders on or off.
- **Outputs:** N-up PDF with preview of the first sheet.
- **Advanced options:** add page numbers of the source under each cell; scale to fill or keep aspect.
- **Validation and edge cases:** mixed orientation sources are rotated to fit the cell; small text below about 6 pt after scaling gets a readability warning.
- **Presets and examples:** "Handouts: 4 slides per page", "Save paper: 2 per page".
- **Formula or method:** pdf-lib `embedPage` and `drawPage` with scale = min(cell width / page width, cell height / page height).
- **Privacy note:** local only.

### Booklet Maker (`/booklet-maker/`)

- **Default flow:** drop an A4 or A5 PDF; output is an A4 landscape PDF with 2 pages per side in saddle-stitch order; print double-sided, flip on short edge, fold.
- **Inputs and controls:** sheet size; binding (left, right for Urdu and Arabic books); signatures (one booklet or groups of 4, 8, 12 sheets); creep 0 to 1 mm per sheet.
- **Outputs:** imposed PDF and a printed instruction card ("Print on both sides, flip on short edge").
- **Advanced options:** add blank pages to reach a multiple of 4 at the end or before the back cover.
- **Validation and edge cases:** page counts not divisible by 4 padded with a note of how many were added; right-to-left binding reverses order.
- **Presets and examples:** a 16 page wedding programme; a school newsletter; an Urdu poetry booklet bound on the right.
- **Formula or method:** for n pages padded to a multiple of 4, sheet side k pairs page (n - k) with page (k + 1), alternating left and right per side. Unit test against a 8 and 12 page example.
- **Privacy note:** local only; binding preference saved.

### Poster Tiling (`/poster-tiling/`)

- **Default flow:** drop a one-page PDF; choose final width 60 cm; the tool splits it across A4 sheets with 10 mm overlap and crop marks.
- **Inputs and controls:** target size (width or height in cm or inches, or scale percent); tile paper A4 or Letter; overlap 0 to 20 mm; crop marks and tile labels (A1, A2, B1) on or off.
- **Outputs:** tiled PDF and an assembly map page.
- **Advanced options:** pick a page from a multi-page PDF; landscape tiles.
- **Validation and edge cases:** raster images will look blocky when enlarged, so show effective DPI and warn under 100; printer non-printable margins default to 5 mm.
- **Presets and examples:** a science fair poster from an A4 design; a shop banner for a window.
- **Formula or method:** tiles across = ceil(target width / (tile printable width - overlap)); each tile draws the embedded page with an offset and a clipping rectangle.
- **Privacy note:** local only.

### Bleed & Margins (`/bleed-and-margins/`)

- **Default flow:** drop a PDF; add 3 mm bleed on all sides by mirroring edge content; add crop marks; download a print-shop ready file.
- **Inputs and controls:** bleed 0 to 10 mm (default 3); method (mirror edge, stretch edge, plain colour); crop marks; extra white margin 0 to 30 mm.
- **Outputs:** PDF with correct `/TrimBox` and `/BleedBox`.
- **Advanced options:** safe area overlay in preview (default 5 mm inside trim).
- **Validation and edge cases:** say that mirrored bleed is an approximation and a designer's own bleed is better; vector content near edges.
- **Presets and examples:** business cards for a print shop in Lahore asking for 3 mm bleed (check the shop's spec).
- **Formula or method:** enlarge MediaBox by bleed, draw the page plus mirrored strips, set TrimBox to the original size.
- **Privacy note:** local only.

### Manual Duplex Reorder (`/manual-duplex-reorder/`)

- **Default flow:** for printing double-sided on a one-sided printer: download "Pass 1" (odd pages), put the stack back, download "Pass 2" (even pages, reversed as needed).
- **Inputs and controls:** printer output (face up or face down); stack feed orientation; blank page if the total is odd.
- **Outputs:** two PDFs and a step-by-step card with a diagram.
- **Advanced options:** test sheet with an arrow to find out how the printer flips paper.
- **Validation and edge cases:** odd page counts; mixed orientation.
- **Presets and examples:** a home inkjet with face-down output.
- **Formula or method:** pass 1 = odd pages; pass 2 = even pages, reversed when output is face up. Unit tested for 1, 2, 7 and 10 page inputs.
- **Privacy note:** local only; printer profile saved.

### Compress (`/compress-pdf/`)

- **Default flow:** drop a PDF; "Balanced" compression runs; the result shows "4.8 MB to 1.1 MB" and downloads.
- **Inputs and controls:** level (Light, Balanced, Strong); or a target size in KB or MB; image max DPI 72 to 300; JPEG quality 40 to 90; grayscale on or off.
- **Outputs:** compressed PDF with before and after size and a page preview at 100 percent for checking quality.
- **Advanced options:** remove metadata, embedded thumbnails and unused objects; subset check of fonts (report only).
- **Validation and edge cases:** text-only PDFs barely shrink and the page says why; if the result is larger, keep the original and say so; target size not reachable shows the smallest achieved.
- **Presets and examples:** "Under 300 KB for a job portal", "Under 2 MB for email" (portal limits vary, so the page tells people to check theirs).
- **Formula or method:** find image XObjects, decode, downscale to the target DPI based on drawn size, re-encode JPEG, replace stream; target size uses binary search over quality. Do not bundle Ghostscript WASM unless the AGPL licence has been reviewed.
- **Privacy note:** local only; level saved.

### Grayscale (`/grayscale/`)

- **Default flow:** drop a PDF; colour images and text become grey; download.
- **Inputs and controls:** method (keep vector, convert images only; full raster at 150 or 300 DPI); contrast boost.
- **Outputs:** grayscale PDF with preview.
- **Advanced options:** pure black text (threshold text colour to black).
- **Validation and edge cases:** vector colour conversion needs content stream rewriting; where that fails, fall back to raster with a notice.
- **Presets and examples:** print a colourful slide deck on a black and white office printer.
- **Formula or method:** luminance = 0.2126 R + 0.7152 G + 0.0722 B (Rec. 709); content stream colour operators (`rg`, `RG`, `k`, `K`) rewritten to `g`/`G`.
- **Privacy note:** local only.

### Resize Pages (`/resize-pages/`)

- **Default flow:** drop a PDF; convert every page to A4, scaled to fit and centred; download.
- **Inputs and controls:** target size (A3, A4, A5, Letter, Legal, custom mm); fit (fit, fill, no scaling, only change canvas); orientation (keep, portrait, landscape).
- **Outputs:** resized PDF.
- **Advanced options:** apply to a page range; align top or centre.
- **Validation and edge cases:** Letter to A4 changes the margins slightly and the preview shows it; very small custom sizes.
- **Presets and examples:** a US Letter form to A4 for printing in Pakistan.
- **Formula or method:** embed each page and draw it into a new page of the target size with uniform scale.
- **Privacy note:** local only.

### Flatten (`/flatten/`)

- **Default flow:** drop a filled form or annotated PDF; fields and annotations become part of the page; download.
- **Inputs and controls:** flatten forms, annotations, or both; page range.
- **Outputs:** flattened PDF that cannot be edited in ordinary viewers.
- **Advanced options:** full raster flatten at 200 DPI for the strongest result.
- **Validation and edge cases:** fields without appearance streams need them generated before flattening (`form.updateFieldAppearances()`); XFA forms are not supported and are detected with a clear message.
- **Presets and examples:** a filled government form before emailing it.
- **Formula or method:** pdf-lib `form.flatten()`; annotations drawn from their appearance streams then removed.
- **Privacy note:** local only.

### Crop & Margins (`/crop-and-margins/`)

- **Default flow:** drop a PDF; drag a crop box on the first page; apply to all pages; download.
- **Inputs and controls:** crop box by drag or by mm from each edge; apply to all, odd, even or a range; "Auto trim white margins".
- **Outputs:** cropped PDF (CropBox set) or "Hard crop" that rebuilds pages.
- **Advanced options:** add margin instead of removing it (negative crop).
- **Validation and edge cases:** CropBox crops can be undone by other tools; hard crop is offered for real removal; auto trim uses the union of content on all pages to keep pages consistent.
- **Presets and examples:** trim scanner shadows; crop a two-column paper for reading. Readers wanting e-reader cropping are linked to the sister tool on fileconvertlab.netlify.app.
- **Formula or method:** set `/CropBox`; auto trim from rendered bounding box of non-white pixels at 72 DPI.
- **Privacy note:** local only.

### Sign PDF (`/sign-pdf/`)

- **Default flow:** open a PDF; draw, type or load a signature; click where it goes; resize; "Save signed PDF".
- **Inputs and controls:** signature source (draw with pen width 1 to 4 px, type in 3 handwriting-style fonts, upload PNG); colour (black, blue); date stamp; place on several pages.
- **Outputs:** signed PDF with the signature embedded as an image.
- **Advanced options:** saved signatures (up to 3) in `localStorage`; "Sign all pages at the same place".
- **Validation and edge cases:** the page must say this is an electronic signature image, not a certificate-based digital signature, and whether it is accepted depends on the receiver and on law (for Pakistan, the Electronic Transactions Ordinance 2002; verify wording before launch); signed or certified PDFs warn that saving breaks the existing signature.
- **Presets and examples:** a rental agreement; an offer letter.
- **Formula or method:** pdf-lib `embedPng` and `drawImage` at the clicked position, coordinates converted from screen to PDF space with page rotation.
- **Privacy note:** saved signatures live only in `pdfweave:signatures` with a visible "Delete saved signatures" button.

### Form Filler (`/form-filler/`)

- **Default flow:** open a fillable PDF; fields become inputs over the page; type, tick, choose; "Save filled PDF".
- **Inputs and controls:** text, checkbox, radio, dropdown, list; field list panel with tab order; "Add text anywhere" for non-fillable forms.
- **Outputs:** filled PDF, keep editable or flatten.
- **Advanced options:** save and load field values as JSON to refill the same form next month; fill from a CSV row for many copies.
- **Validation and edge cases:** XFA-only forms cannot be filled in the browser, say so and suggest printing; fields with formatting scripts (dates, numbers) are not run, so show the expected format from the field name if possible; Urdu typed into a field needs an embedded font.
- **Presets and examples:** a bank account opening form; a visa application PDF.
- **Formula or method:** pdf-lib `getForm()` and field setters; overlay positions from widget rectangles.
- **Privacy note:** values stay in the tab; saved value sets go in `pdfweave:form-filler:sets` only when the visitor presses "Save these answers".

### Signature Maker (`/signature-maker/`)

- **Default flow:** draw a signature on a smooth canvas; download a transparent PNG trimmed to the ink.
- **Inputs and controls:** pen width, colour (black, dark blue), smoothing; type mode with font choice; upload a photo of a paper signature and remove the background.
- **Outputs:** PNG (transparent), SVG, sizes 300, 600, 1200 px wide.
- **Advanced options:** threshold slider for photo clean-up; straighten.
- **Validation and edge cases:** a photo with shadows needs the threshold; very faint ink warns.
- **Presets and examples:** "Signature for an email footer", "Signature for Sign PDF".
- **Formula or method:** pointer events with pressure where available, quadratic smoothing; photo clean-up via adaptive threshold then alpha from luminance.
- **Privacy note:** stays local; saving to the signature list is opt-in.

### Stamp Maker (`/stamp-maker/`)

- **Default flow:** choose a round company stamp; type the company name and city; download a transparent PNG and use it in Sign PDF.
- **Inputs and controls:** shape (round, oval, rectangle); outer and inner text; centre text or date; colour (blue, red, purple); border style (single, double); size 30 to 60 mm.
- **Outputs:** PNG, SVG, place directly on a PDF.
- **Advanced options:** "inked" texture for a realistic look, off by default; Urdu text on the ring.
- **Validation and edge cases:** long names reduce font size along the arc; the page warns not to make stamps that imitate government or bank seals.
- **Presets and examples:** "RECEIVED" with date, "PAID", a shop stamp for "Rehman Traders, Faisalabad".
- **Formula or method:** SVG text on a circular path; characters spaced by arc length.
- **Privacy note:** local only; designs saved under `pdfweave:stamp-maker:designs`.

### Initials on Every Page (`/initials-on-every-page/`)

- **Default flow:** draw or type initials; they are placed bottom right on every page; download.
- **Inputs and controls:** initials source; position (corners, custom drag on page 1 then repeat); size; skip pages; add date.
- **Outputs:** initialled PDF.
- **Advanced options:** two parties' initials side by side.
- **Validation and edge cases:** landscape and rotated pages keep the corner relative to the visible page.
- **Presets and examples:** a 14 page tenancy agreement that both parties must initial.
- **Formula or method:** same placement code as Sign PDF, looped over pages.
- **Privacy note:** local only.

### Password Protect (`/password-protect/`)

- **Default flow:** drop a PDF, type a password twice, download a file that needs the password to open, encrypted with AES-256.
- **Inputs and controls:** open password; optional owner password with permissions (printing, copying, editing); password strength meter.
- **Outputs:** encrypted PDF.
- **Advanced options:** batch protect many files with the same password.
- **Validation and edge cases:** passwords are never saved; the page tells people to share the password through a different channel than the file; already encrypted files must be unlocked first.
- **Presets and examples:** salary slips for HR; a client's tax documents.
- **Formula or method:** pdf-lib cannot encrypt, so use a maintained encryption-capable library (for example a pdf-lib fork with encryption support, or qpdf compiled to WebAssembly). Check the licence and verify output in at least three readers before launch.
- **Privacy note:** the password and file stay in memory and are cleared after download.

### Unlock (`/unlock/`)

- **Default flow:** drop a locked PDF, type the password you know, download an unlocked copy.
- **Inputs and controls:** password field; remove owner restrictions on or off.
- **Outputs:** decrypted PDF.
- **Advanced options:** batch unlock with one password.
- **Validation and edge cases:** the tool does not guess or crack passwords and says so; wrong password message; certificate-encrypted files are not supported.
- **Presets and examples:** a bank e-statement protected with a date-of-birth style password (the bank tells you the format).
- **Formula or method:** pdf.js or qpdf WASM decrypts; pdf-lib re-saves without `/Encrypt`.
- **Privacy note:** the password is never stored or logged.

### Redactor (`/redactor/`)

- **Default flow:** open a PDF; search for "account number" or drag boxes; marked areas show as red outlines; "Apply redaction" removes them for real.
- **Inputs and controls:** draw box, search and redact all matches, pattern presets; fill colour black or white; label text (for example "REDACTED").
- **Outputs:** redacted PDF and a summary of how many areas were removed per page.
- **Advanced options:** pattern presets for CNIC (`#####-#######-#`), IBAN (PK plus 22 characters), phone numbers, email addresses.
- **Validation and edge cases:** a black box on top is not redaction: the safe default rasterises each affected page at 200 DPI so the hidden text is gone, and says text on those pages will no longer be selectable; metadata and hidden layers are cleared too; a final check searches the output for the redacted strings.
- **Presets and examples:** share a bank statement with a landlord without showing the balance; send a CNIC copy with the number partly hidden.
- **Formula or method:** render page, paint boxes, re-embed as image page; the post-check uses pdf.js text extraction on the output.
- **Privacy note:** local only; patterns saved, never the matched text.

### Metadata Editor (`/metadata-editor/`)

- **Default flow:** open a PDF; title, author, subject, keywords, creator, producer and dates show as fields; edit or clear; save.
- **Inputs and controls:** each Info dictionary field; "Remove all metadata"; XMP view.
- **Outputs:** PDF with new metadata; a `.txt` report of what was there before.
- **Advanced options:** batch apply author and title pattern to many files.
- **Validation and edge cases:** XMP and Info disagree, show both; dates in PDF date format parsed and shown in local time.
- **Presets and examples:** remove the "Author: old laptop user" before sending a CV.
- **Formula or method:** pdf-lib `setTitle`, `setAuthor` and so on; XMP stream removed or rewritten.
- **Privacy note:** local only.

### Attachment Extractor (`/attachment-extractor/`)

- **Default flow:** drop a PDF; any embedded files (from the EmbeddedFiles name tree and file attachment annotations) are listed; download one or all as ZIP.
- **Inputs and controls:** list with name, size and type; download buttons.
- **Outputs:** files or ZIP.
- **Advanced options:** add an attachment to a PDF; remove attachments.
- **Validation and edge cases:** executable attachments (`.exe`, `.js`, `.bat`) are shown with a warning and not opened; portfolio PDFs.
- **Presets and examples:** a ZUGFeRD or Factur-X e-invoice with embedded XML.
- **Formula or method:** walk `/Names /EmbeddedFiles` and `/FileAttachment` annotations with pdf-lib.
- **Privacy note:** local only.

### Build order

1. Shared core (loader, thumbnails, page range parser, worker, ZIP).
2. Merge, Split, Extract Pages, Page Organizer (one engine, very high demand).
3. Compress, PDF to Images (home), Images to PDF.
4. Sign PDF and Signature Maker, then Password Protect and Unlock.
5. PDF to Text, then OCR and Scan to PDF.
6. Watermark, Page Numbers, Flatten, Form Filler, Grayscale, Resize, Crop.
7. Redactor, Compare, Extract Images, Blank Page Remover, Annotator.
8. Print group: N-up, Booklet, Manual Duplex, Poster, Bleed.
9. Remaining P3 tools: Markdown, HTML, Text to PDF, Bookmarks, Night Mode, Stamp, Initials, Metadata, Attachments, Search Many, Offline Viewer.

## 4. UI and UX

**Home page.** The H1 "PDF to Images" sits with its drop zone at the top, because the home route is that tool. Directly under it a "What do you want to do with your PDF?" panel lists all 42 tools in five named groups from `navGroups`: Convert (9), Organize Pages (7), Edit & Annotate (13), Print (5), Security & Sign (8). Each tool row has a line icon, name and an eight-word job line ("Join several PDFs into one file"). Then the sponsor list, a short "Why nothing is uploaded" explainer with a diagram, two blog posts and the FAQ.

**Tool page anatomy (desktop, 1024 px and up).** Left: the persistent sidebar of tool groups (section 5). Centre: H1, one-line intro, then the working area: drop zone, page thumbnails, options panel to the right of the thumbnails inside the centre column, primary action button pinned at the bottom of the working area. Right: sticky sponsor list. Below the working area: "How to use" steps, explainer, FAQ, related tools (3 to 5), and a link to the sister site that fits (for example Printables for print templates).

**Mobile at 360 px.** The sidebar collapses into a "All tools" sheet opened from the header. The drop zone fills the width with a 48 px "Choose PDF" button. Options move into a bottom sheet with a summary line ("A4, 150 DPI, JPG"). The primary action sits in a sticky footer bar that never covers the consent banner. Thumbnails show 2 per row. The sponsor list follows the tool, before the steps.

**States.**

- Empty: a drop zone with a sample link "Try with a sample PDF" that loads a three-page sample from `/samples/`, so people can see the tool work before choosing their own file.
- Loading: a per-page progress line ("Rendering page 12 of 48") from the worker, a Cancel button, and thumbnails filling in as they are ready.
- Errors: plain and specific ("This file is not a PDF. It starts with PK, so it may be a Word or ZIP file."). Never a stack trace.
- Success: a result card with the size change, a preview of page 1, "Download", and two next actions relevant to the tool ("Compress this file", "Add page numbers") that pass the result along without a new upload.

**Accessibility (WCAG 2.2 AA).** Every drag action has a keyboard equivalent (select a thumbnail, then Alt+Arrow to move, Delete to remove, R to rotate). Thumbnails are a `listbox` with `aria-selected`. Progress uses `role="status"`. Focus is visible with a 2 px brand ring plus offset. Target sizes at least 24 x 24 px. Canvas tools (Sign, Annotate, Redact) have a typed alternative for placing items by page and position.

**Autosave and reset.** Options per tool persist in `localStorage` under `pdfweave:<tool>:settings`. Files are never persisted. A "Reset options" link sits under each options panel.

**Undo.** Page Organizer, Annotator, Redactor, Sign PDF and Bookmarks Editor have undo and redo for each action, with Ctrl+Z and buttons.

**Shareable URLs.** Option-only state can be put in the URL for print tools (`/n-up-pages/?n=4&sheet=a4`), never file data.

**Print styles.** The site's own pages print cleanly (no sidebar or sponsor list). Print tools show a "How to print this" card that also prints.

**Performance budget.** Under 150 KB gzip JS per tool route on first load; pdf-lib, pdf.js, tesseract.js and OpenCV.js load only when a file is added or the tool starts. LCP under 2.5 s on 4G, CLS under 0.1, INP under 200 ms (keep thumbnail work off the main thread).

## 5. Visual identity

**Theme name: "Paper and Ribbon".** Paper red with warm cream, like a red silk ribbon marker in a cream-paged ledger. Calm, bookish and precise, never alarmed: red is the brand, not an error colour.

**Fonts (2 families).**

| Role | Family | Weights | Notes |
|---|---|---|---|
| Headings, tool names in the sidebar, result numbers | Fraunces | 600, 700 | Optical size axis gives crisp small headings; use soft, low-wonk settings |
| Body, UI, buttons, inputs | Source Sans 3 | 400, 600 | Has Cyrillic, so it also carries Russian headings |

Fraunces has `latin`, `latin-ext` and `vietnamese` only (no Cyrillic), so `ru` headings use Source Sans 3 at 600.

```ts
// apps/pdfweave/app/layout.tsx
import { Fraunces, Source_Sans_3 } from "next/font/google";

const heading = Fraunces({
  subsets: ["latin", "latin-ext"],
  weight: ["600", "700"],
  variable: "--font-display",
  display: "swap",
  preload: true,
});
const body = Source_Sans_3({
  subsets: ["latin", "latin-ext", "cyrillic", "vietnamese"],
  weight: ["400", "600"],
  variable: "--font-body",
  display: "swap",
  preload: false,
});
```

**Colour tokens.** Set `site.theme.accent` to `#D53838` and define the full set in the app's CSS.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--tk-brand` | `#D53838` | `#D53838` | Ribbon, primary buttons, active sidebar mark (fills only, not body text) |
| `--tk-brand-ink` | `#FFFFFF` | `#FFFFFF` | Text on brand fills |
| `--tk-accent-2` | `#2F5D62` | `#7FB7BC` | Deep teal ink for links, focus details, secondary buttons |
| `--tk-bg` | `#FBF6EC` | `#1E1714` | Page background (warm cream, dark walnut) |
| `--tk-surface` | `#FFFDF8` | `#2A211C` | Panels, thumbnails tray |
| `--tk-ink` | `#2A1F1A` | `#F3E9DC` | Body text |
| `--tk-muted` | `#6B5A4E` | `#BFAE9C` | Secondary text |
| `--tk-border` | `#E6DACA` | `#4A3B32` | Hairlines, card borders |
| `--tk-success` | `#2E6B34` | `#7CC98A` | Done states |
| `--tk-warning` | `#8A5300` | `#E8B04B` | Large file, low DPI warnings |
| `--tk-danger` | `#A1261B` | `#FF8A80` | Errors, always paired with an icon so it is not confused with brand red |
| Red text (links in danger contexts, ribbon labels) | `#A82A2A` | `#F2A08F` | When red must be text, use this darker or lighter red |

Measured with `node scripts/contrast.mjs`:

| Pair | Light | Dark |
|---|---|---|
| ink on bg | 14.89:1 | 14.73:1 |
| ink on surface | n/a | 13.13:1 |
| muted on bg | 6.10:1 | 8.21:1 |
| accent-2 on bg | 6.81:1 | 7.92:1 |
| accent-2 on surface | 7.22:1 | 7.05:1 |
| brand-ink on brand | 4.72:1 | 4.72:1 |
| red text on bg (`#A82A2A`, `#F2A08F`) | 6.43:1 | 8.59:1 |
| success on bg | 5.96:1 | 8.91:1 |
| warning on bg | 5.88:1 | 9.04:1 |
| danger on bg | 6.94:1 | 7.74:1 |

Brand `#D53838` on cream is 4.38:1 and on dark walnut 3.75:1, so it is never used for body text; it is a fill colour and a UI mark (above 3:1).

**Layout: sidebar.**

- Header: 56 px, logo mark and "PDF Studio" in Fraunces 600 at left, a tool search field in the centre (filters the sidebar as you type), language switcher (globe icon plus locale code, opens a list of 11 native names) and theme toggle at right.
- Sidebar: 264 px fixed on desktop, five group headings in small caps Source Sans 3 600, tool links below each. The current tool has the ribbon (signature detail). Groups collapse; state saved.
- Home: tool area first, then the tool directory as a five-column "contents page" on wide screens, styled like a book's table of contents with dotted leaders to the group name.
- Tool grid: centre column max 880 px; thumbnails 132 px wide with a 4:3 tray; options panel 280 px on the right inside the centre column above 1280 px, below the thumbnails otherwise.
- Panels: `--tk-surface`, 1 px `--tk-border`, 6 px radius, no drop shadows except a 0 1px 0 hairline under the sticky action bar. Thumbnails sit on the cream with a 1 px border and a folded top right corner (a 10 px triangle in `--tk-border`).
- Icons: 1.5 px stroke line icons on a 20 px grid, square caps, drawn for this project (pages, ribbon, scissors, stack).

**Signature detail: the ribbon bookmark.** The active tool in the sidebar carries a 6 px wide brand-red ribbon that hangs from the top of the sidebar item and continues down past it with a notched swallowtail end, like a ribbon marker in a hardback book. On tool pages the same ribbon hangs from the top edge of the working area at the left, marking "you are here". No other project uses a ribbon.

**Motion.** Thumbnails fade and rise 4 px as they render (160 ms ease-out); the ribbon slides to a new sidebar item (200 ms); reorder drags use FLIP animation (180 ms). With `prefers-reduced-motion: reduce`, all of these become instant and the progress bar is replaced by a text counter.

**How this differs from its sisters.** Docs Kit (fileconvertly) is a bright office-blue step-by-step wizard for developer docs and e-books. Business Document Maker (dockit) is a navy and gold split editor and preview for invoices. Office Letter Generator (letterkit) is a sepia studio with wax-red seals. Printables (printkit) is a playful craft-orange magazine layout. PDF Studio is the only one with a persistent left sidebar, cream paper, a serif display face and a red ribbon.

**Logo prompt.**

> A flat vector logo mark: a single sheet of paper folded once at the top right corner, with a red ribbon (#D53838) weaving through two short slits in the page, going under then over, ending in a notched swallowtail below the page edge. The paper is warm cream (#FBF6EC) with a dark brown outline (#2A1F1A). Geometric, flat colour, 2 px stroke at 64 px size, rounded joins, no gradients, no shadows, no text. Centred on a square canvas with even padding. Must stay readable at 16 px: the ribbon and the folded corner are the only details.

Negative prompt: no letters, no "PDF" text, no Adobe-like triangle, no 3D, no gradient, no glossy effects, no drop shadow, no photo texture, no clip-art people.

Variants:

- Favicon: the ribbon and folded corner only, on a cream rounded square, simplified to 2 slits.
- Horizontal lockup: mark at left, "PDF Studio" in Fraunces 600 in `#2A1F1A`, cap height matching the page height of the mark.
- Dark mode: page in `#2A211C` with `#F3E9DC` outline, ribbon stays `#D53838`.

Deliverables in `public/brand/`: `logo.svg`, `logo-dark.svg`, `lockup.svg`, `favicon.ico` (16, 32, 48), `apple-touch-icon.png` (180 x 180), `og-default.png` (1200 x 630).

## 6. Languages

English stays at the root. Ten more locales live under prefixes: `es` Spanish, `pt` Portuguese, `fr` French, `de` German, `ru` Russian, `ar` Arabic, `ur` Urdu, `hi` Hindi, `id` Indonesian, `zh` Chinese (Simplified).

**Routing.** `app/[locale]/...` with `generateStaticParams` returning the 10 prefixes; English pages stay at `/`. English slugs are kept in every locale (`/ur/merge-pdf/`). No automatic redirect by IP or browser language: a dismissible banner suggests the matching locale ("This page is available in Urdu") and remembers the dismissal in `pdfweave:locale-banner`.

**Messages.** Typed JSON message files in `messages/<locale>.json`, with a TypeScript type generated from `en.json`. Missing keys fall back to English at runtime and fail CI through a key-diff script.

**Formatting.** File sizes, page counts and dates use `Intl.NumberFormat` and `Intl.DateTimeFormat`. `ar` offers Arabic-Indic or Latin digits as a user setting (default Latin for file sizes and page numbers inside tools, because people match them against their own files). `ur` keeps Latin digits by default. `hi` uses `en-IN` style grouping for large counts. Page numbering tools offer the locale's digits as an option.

**RTL for `ar` and `ur`.** `dir="rtl"` on `<html>`, CSS logical properties throughout (`margin-inline-start`), the sidebar moves to the right, the ribbon hangs from the right edge. Arrow and "next page" icons mirror; page thumbnails, the PDF preview and number inputs stay LTR because PDFs keep their own direction. Booklet Maker defaults to right binding in `ar` and `ur`.

**Fonts per script.** Two families per locale at most: Arabic uses Noto Naskh Arabic for both roles; Urdu uses Noto Nastaliq Urdu with line height 2.0 for body; Hindi uses Noto Sans Devanagari; Chinese uses the system stack (`"PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif`); Russian headings fall back to Source Sans 3 because Fraunces lacks Cyrillic. These fonts are also needed inside tools (Text to PDF, Watermark, Stamp Maker), loaded only when that script is chosen.

**Localised content beyond words.**

| Tool | What changes per locale |
|---|---|
| Images to PDF, Resize Pages, N-up, Booklet, Poster | Default paper is A4 in every locale; switch the default to Letter only when the browser region (from `navigator.language`, for example `en-US`, `es-MX`, `fr-CA`) is a Letter country |
| OCR | Default OCR language follows the locale (`ur` picks Urdu plus English) |
| Booklet Maker | Right-edge binding default for `ar`, `ur` |
| Page Numbers | Digit style option: Arabic-Indic (`ar`), Devanagari (`hi`) |
| Redactor | Pattern presets per region: CNIC and PK IBAN (`ur`, `en`), Aadhaar-style 12-digit (`hi`, verify format), CPF (`pt`, verify format), NIK 16-digit (`id`, verify format) |
| Sign PDF | Legal note about e-signatures differs per country; keep it general and link to the visitor's own law, verified before launch |
| Stamp Maker | Ring text in the locale's script |

**Rollout order.**

| Order | Locale | Reason |
|---|---|---|
| 1 | `es` | Large global PDF tool search demand |
| 2 | `pt` | Brazil has heavy PDF tool search |
| 3 | `id` | Large student and office population |
| 4 | `ur` | Owner's home market; CNIC, HEC and bank statement use cases |
| 5 | `hi` | Large audience with the same tasks |
| 6 | `ar` | Gulf workers and offices, right binding matters |
| 7 | `fr` | France and francophone Africa |
| 8 | `de` | High value, strict privacy expectations fit the promise |
| 9 | `ru` | Russia and Central Asia |
| 10 | `zh` | Hardest to rank, system font only |

**SEO per locale.** Each tool has a natively written title, description, H1, intro, steps and FAQ in every locale (the translator writes them for local search terms, for example "unir PDF" in `es`, "juntar PDF" in `pt`, "PDF jodna" style phrasing checked by a native speaker in `hi` and `ur`). Every page lists hreflang alternates for all 11 locales plus `x-default` pointing to English. Each locale has its own sitemap (`/es/sitemap.xml`) referenced from a sitemap index.

## 7. Technical SEO

- **Rendering:** static export; H1, intro, steps, FAQ, related links and JSON-LD render at build time in the server `page.tsx`; the tool is a `"use client"` island. With JavaScript off, every page still explains the tool.
- **URLs:** trailing slashes (`trailingSlash: true`), lowercase, one canonical per page, English slugs in every locale. `/merge-pdf/` is the canonical merge page; no duplicate `/merge/`.
- **Robots and sitemap:** `robots.txt` allows all and points to `/sitemap.xml`; the sitemap index lists one sitemap per locale with hreflang alternates and real `lastModified` dates from `site.config.ts`. Coming-soon tools are `noindex`, out of the sitemap and out of the sidebar until `ready: true`.
- **Metadata:** Open Graph and Twitter `summary_large_image` on every page; `scripts/fix-export.mjs` generates one OG image per tool showing the tool name in Fraunces on cream with the ribbon at the left edge.
- **JSON-LD:** `WebSite` (with `SearchAction` pointing to the tool search) and `Organization` (founder: the owner `Person`) on home; `WebApplication` per tool with `applicationCategory: "UtilitiesApplication"`, `operatingSystem: "Any (web browser)"`, `offers` price 0, `isAccessibleForFree: true`; `BreadcrumbList` (Home, group, tool); `FAQPage` only where the FAQ is visible; `HowTo` on tools with visible numbered steps.
- **Error pages:** `app/not-found.tsx` with the tool search field and the five group lists, `noindex`.
- **Performance:** `display: "swap"` for both fonts; preload only Fraunces 600; sample thumbnails and blog images in AVIF or WebP with width and height; pdf.js, pdf-lib, tesseract.js and OpenCV.js imported dynamically inside workers. The pdf.js worker file is served from `/_next/static` with long cache.
- **Headers (`netlify.toml`):** `Cache-Control: public, max-age=31536000, immutable` for `/_next/static/*` and `/brand/*`; `max-age=0, must-revalidate` for HTML; OCR language data cached for 30 days. Security headers: `Content-Security-Policy: default-src 'self'; script-src 'self' https://www.googletagmanager.com; connect-src 'self' https://www.google-analytics.com https://*.analytics.google.com; img-src 'self' data: blob: https://www.google-analytics.com; worker-src 'self' blob:; style-src 'self' 'unsafe-inline'; font-src 'self'; frame-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'none'`, plus `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(self), microphone=(), geolocation=()` (camera allowed for Scan to PDF only).
- **Internal links:** each tool links 3 to 5 related tools (Merge to Compress, Page Numbers, Split), its group hub anchor on home, and one sister site through the shared catalog (Crop & Margins to fileconvertlab's e-reader cropper, print tools to printkit, Sign PDF to dockit's invoice maker).
- **Monitoring:** Search Console and Bing Webmaster verification files in `public/`; Lighthouse CI on home and 5 top tools with thresholds 95+ for performance, accessibility, best practices and SEO; a link checker (for example `lychee`) on the built `out/` folder in CI.

## 8. On-page SEO

Titles end with "PDF Studio" where length allows. Lengths are counted in characters. Each block gives intent, keywords, title, description, H1, intro, steps, FAQ questions and related tools.

### PDF to Images (`/`)
- Intent: convert PDF pages to JPG or PNG to share or post.
- Keywords: pdf to jpg, pdf to png, convert pdf to image, pdf to jpg high quality, save pdf page as image.
- Title: `PDF to JPG or PNG, Private and Free - PDF Studio`
- Description: `Turn every page of a PDF into JPG, PNG or WebP images in your browser. Pick the DPI, preview each page and download a ZIP. Free, and nothing is uploaded.`
- H1: PDF to Images
- Intro: Drop a PDF and each page becomes a JPG, PNG or WebP image at the resolution you choose. Download one page or all of them as a ZIP; the file never leaves your device.
- Steps: 1. Choose or drop your PDF. 2. Pick format and DPI. 3. Download a page or the ZIP.
- FAQ: What DPI should I use for printing? Can I convert only some pages? Why is my PNG so large? Does it work on a phone? Is my file uploaded?
- Related: Images to PDF, Extract Images, Compress.

### Images to PDF (`/images-to-pdf/`)
- Intent: combine photos or scans into one PDF.
- Keywords: jpg to pdf, images to pdf, photo to pdf, combine images into pdf, png to pdf.
- Title: `JPG and PNG to PDF, Combine Images - PDF Studio`
- Description: `Combine photos and scans into one PDF in your browser. Reorder, rotate, choose A4 or Letter and margins, then download. Free, private, nothing uploaded.`
- H1: Images to PDF
- Intro: Add your photos or scans, put them in order and get one PDF with clean margins. Phone photos are resized so the file stays small.
- Steps: 1. Add images. 2. Drag to reorder and rotate. 3. Pick page size and press Make PDF.
- FAQ: Can I put two images on one page? Why is my PDF so big? Does it read iPhone HEIC photos? Can I set the page to A4?
- Related: Scan to PDF, Compress, Merge.

### Markdown to PDF (`/markdown-to-pdf/`)
- Intent: print a Markdown file as a clean PDF.
- Keywords: markdown to pdf, md to pdf, convert readme to pdf, markdown pdf online.
- Title: `Markdown to PDF Online, Clean Print - PDF Studio`
- Description: `Paste Markdown or open a .md file, choose a theme and save a clean PDF with selectable text. Tables, code and task lists work. Free and runs in your browser.`
- H1: Markdown to PDF
- Intro: Paste Markdown and see a print-ready page at once. Save it as a PDF with real, selectable text.
- Steps: 1. Paste or open your .md file. 2. Pick a theme and page size. 3. Press Save as PDF.
- FAQ: Why does it open the print dialog? Are images from the web included? Can I add a table of contents? Does code highlighting print?
- Related: HTML to PDF, Text to PDF, Page Numbers.

### HTML to PDF (`/html-to-pdf/`)
- Intent: turn saved HTML into a PDF.
- Keywords: html to pdf, convert html file to pdf, save html as pdf, html to pdf offline.
- Title: `HTML to PDF Converter, Offline - PDF Studio`
- Description: `Convert an HTML file or pasted HTML to PDF in your browser with your own page size and margins. Scripts never run and nothing is uploaded. Free to use.`
- H1: HTML to PDF
- Intro: Open an HTML file or paste markup and save it as a PDF. Scripts are blocked, and remote files load only if you allow them.
- Steps: 1. Paste HTML or open a file. 2. Set page size and margins. 3. Save as PDF.
- FAQ: Can I convert a web page by URL? Why are some images missing? Is the text selectable? Can I hide parts of the page?
- Related: Markdown to PDF, Text to PDF, Compress.

### Text to PDF (`/text-to-pdf/`)
- Intent: turn a .txt file into PDF.
- Keywords: txt to pdf, text to pdf, convert notepad to pdf, urdu text to pdf.
- Title: `Text to PDF, TXT Files and Urdu Text - PDF Studio`
- Description: `Turn plain text or a .txt file into a PDF with your font, size and margins. Works with Urdu, Arabic and Hindi text. Free, private and runs in your browser.`
- H1: Text to PDF
- Intro: Paste text or open a .txt file and download a PDF with selectable text. Choose the font, size and margins.
- Steps: 1. Paste or open text. 2. Pick font and size. 3. Download the PDF.
- FAQ: Does it support Urdu? Can I keep long log lines? Will page numbers be added? What encoding does my file need?
- Related: Markdown to PDF, Page Numbers, Watermark.

### PDF to Text (`/pdf-to-text/`)
- Intent: copy text out of a PDF.
- Keywords: pdf to text, extract text from pdf, pdf to txt, copy text from pdf.
- Title: `PDF to Text, Extract and Copy Text - PDF Studio`
- Description: `Extract the text from a PDF in your browser, keep or join line breaks, and copy or download it as .txt or .md. Scanned pages can go to OCR. Free and private.`
- H1: PDF to Text
- Intro: Drop a PDF and read its text in a clean pane ready to copy. Scanned pages are spotted and can be sent to OCR.
- Steps: 1. Drop the PDF. 2. Choose layout options. 3. Copy or download.
- FAQ: Why is my text empty? Can I remove the hyphens at line ends? Does it keep tables? Does Urdu text come out in order?
- Related: OCR, Search Many PDFs, Compare Two PDFs.

### OCR (`/ocr/`)
- Intent: make a scanned PDF searchable or get its text.
- Keywords: ocr pdf, scanned pdf to text, searchable pdf, urdu ocr, image to text.
- Title: `OCR PDF Online, Urdu and English - PDF Studio`
- Description: `Make scanned PDFs and images searchable with OCR that runs in your browser. Urdu, Arabic, Hindi, English and 7 more languages. Free, nothing is uploaded.`
- H1: OCR: Scanned PDF to Searchable Text
- Intro: Run text recognition on scans in your own browser and get a searchable PDF plus plain text. Pick the languages on the page.
- Steps: 1. Drop a scan. 2. Pick languages. 3. Wait for each page, then download.
- FAQ: How accurate is Urdu OCR? Why does it download language data? Can it read handwriting? How long does a 20 page scan take?
- Related: PDF to Text, Scan to PDF, Compress.

### Scan to PDF (`/scan-to-pdf/`)
- Intent: scan paper with a phone camera into a PDF.
- Keywords: scan to pdf, phone scanner online, camera to pdf, scan documents with phone.
- Title: `Scan to PDF With Your Phone Camera - PDF Studio`
- Description: `Use your phone camera to scan pages, straighten them and save one clean PDF, with no app to install. Black and white mode for forms. Free and private.`
- H1: Scan to PDF
- Intro: Point your camera at a page and the tool finds the edges and straightens it. Add more pages and save them as one PDF.
- Steps: 1. Allow the camera. 2. Capture each page. 3. Adjust corners and press Make PDF.
- FAQ: Is the camera video recorded? Why is the scan blurry? Can I scan on a laptop? Can I make it searchable?
- Related: Images to PDF, OCR, Compress.

### Extract Images (`/extract-images/`)
- Intent: get the original images out of a PDF.
- Keywords: extract images from pdf, save images from pdf, pdf image extractor.
- Title: `Extract Images From PDF, Original Quality - PDF Studio`
- Description: `Pull every embedded image out of a PDF at its original quality, skip tiny icons, and download one image or a ZIP. Runs in your browser and nothing is uploaded.`
- H1: Extract Images From PDF
- Intro: List every photo inside a PDF and save the originals, not screenshots. Small icons are filtered out.
- Steps: 1. Drop the PDF. 2. Filter by size. 3. Download images or the ZIP.
- FAQ: Why is a chart missing? Are images recompressed? Why can one image not be exported? Can I get PNG instead?
- Related: PDF to Images, Compress, Attachment Extractor.

### Search Many PDFs (`/search-many-pdfs/`)
- Intent: find a word across many PDFs.
- Keywords: search multiple pdfs, find text in many pdf files, pdf folder search.
- Title: `Search Text Across Many PDFs at Once - PDF Studio`
- Description: `Drop a folder of PDFs and search all of them at once in your browser, with results by file and page and a CSV export. Nothing is uploaded or stored. Free.`
- H1: Search Many PDFs
- Intro: Search a whole folder of PDFs for a word, number or phrase. Results show file, page and the line around each match.
- Steps: 1. Drop files or a folder. 2. Wait for indexing. 3. Search and open matches.
- FAQ: Is there a file limit? Does it search scanned PDFs? Can I use regular expressions? Is the index saved?
- Related: PDF to Text, OCR, Compare Two PDFs.

### Compare Two PDFs (`/compare-two-pdfs/`)
- Intent: see what changed between two versions.
- Keywords: compare pdf, pdf diff, compare two pdf files, find differences in pdf.
- Title: `Compare Two PDFs and See Changes - PDF Studio`
- Description: `Compare two versions of a PDF in your browser and see added, removed and changed words side by side, or a visual overlay. Free, private, nothing uploaded.`
- H1: Compare Two PDFs
- Intro: Put the old and new version side by side and every change is highlighted. Export a report of the differences.
- Steps: 1. Drop the old file. 2. Drop the new file. 3. Review changes and export.
- FAQ: Can it compare a scan with a Word export? What does the visual mode show? Does it handle inserted pages? Can I export the result?
- Related: PDF to Text, Search Many PDFs, Annotator.

### Offline Viewer (`/offline-viewer/`)
- Intent: read a PDF in the browser with no internet.
- Keywords: pdf viewer online, offline pdf reader, open pdf in browser.
- Title: `Offline PDF Viewer in Your Browser - PDF Studio`
- Description: `Read PDFs in your browser with thumbnails, search and zoom, and keep reading with no connection after the first visit. Files are never stored. Free to use.`
- H1: Offline PDF Viewer
- Intro: Open a PDF and read it with thumbnails, search and zoom. After one visit the viewer works with no connection.
- Steps: 1. Open the PDF. 2. Use thumbnails or search. 3. Read, print or download.
- FAQ: Does it save my file? How does offline mode work? Can it open locked PDFs? Will it remember my page?
- Related: Night Mode, Annotator, PDF to Text.

### Merge (`/merge-pdf/`)
- Intent: combine several PDFs into one.
- Keywords: merge pdf, combine pdf, join pdf files, merge pdf offline, combine pdf free.
- Title: `Merge PDF Files Without Uploading - PDF Studio`
- Description: `Combine PDFs in the order you want, pick page ranges and add a bookmark per file, all in your browser. No upload, no sign-up and no watermark. Free.`
- H1: Merge PDF Files
- Intro: Drop your PDFs, drag them into order and download one combined file. Page ranges and bookmarks are optional.
- Steps: 1. Add your PDFs. 2. Drag to order or sort by name. 3. Press Merge.
- FAQ: Is there a limit on files? Can I merge only some pages? Will links and bookmarks stay? Can I add images too? Does it add a watermark?
- Related: Split, Compress, Page Numbers.

### Split (`/split/`)
- Intent: break one PDF into several.
- Keywords: split pdf, separate pdf pages, split pdf by size, split pdf every page.
- Title: `Split PDF by Pages, Ranges or Size - PDF Studio`
- Description: `Split a PDF into single pages, fixed groups, custom ranges or parts under a size limit, then download a ZIP. Runs in your browser with no upload. Free.`
- H1: Split PDF
- Intro: Break one PDF into many by page, range, bookmark or size. Each part is named for you and packed in a ZIP.
- Steps: 1. Drop the PDF. 2. Choose how to split. 3. Download the ZIP.
- FAQ: How do I split every 3 pages? Can I split to fit an email limit? Can I split at chapters? Are the files named?
- Related: Extract Pages, Merge, Compress.

### Extract Pages (`/extract-pages/`)
- Intent: save selected pages as a new PDF.
- Keywords: extract pages from pdf, save one page of pdf, select pages pdf.
- Title: `Extract Pages From a PDF, Free - PDF Studio`
- Description: `Click the pages you want, or type a range, and save them as a new PDF in your browser. Keep your order or the original order. Free and nothing is uploaded.`
- H1: Extract Pages From PDF
- Intro: Pick pages by clicking thumbnails or typing a range and save them as a new file. The original is not changed.
- Steps: 1. Drop the PDF. 2. Select pages. 3. Press Extract.
- FAQ: Can I save each page separately? How do I select odd pages? Does the original change? Can I extract from a locked PDF?
- Related: Split, Page Organizer, Merge.

### Page Organizer (`/page-organizer/`)
- Intent: reorder, rotate or delete pages.
- Keywords: rearrange pdf pages, reorder pdf, rotate pdf pages, delete pages from pdf.
- Title: `Rearrange, Rotate and Delete PDF Pages - PDF Studio`
- Description: `Drag pages into order, rotate, delete, duplicate and add blank pages in one view, with undo. Works with several PDFs at once in your browser. Free, private.`
- H1: Page Organizer
- Intro: See every page as a thumbnail and fix the order by dragging. Rotate, delete or duplicate with one click and undo any step.
- Steps: 1. Drop one or more PDFs. 2. Drag, rotate and delete. 3. Save the PDF.
- FAQ: Can I use the keyboard to move pages? Does rotating lower quality? Can I mix pages from two PDFs? Can I undo?
- Related: Merge, Extract Pages, Blank Page Remover.

### Blank Page Remover (`/blank-page-remover/`)
- Intent: delete blank pages from a scan.
- Keywords: remove blank pages from pdf, delete empty pages pdf, duplex scan blank pages.
- Title: `Remove Blank Pages From a Scanned PDF - PDF Studio`
- Description: `Find and remove empty pages from scanned PDFs automatically, adjust sensitivity and review each page before saving. Runs in your browser. Free and private.`
- H1: Blank Page Remover
- Intro: Blank backs from a duplex scan are found and marked for you. Check the marks, then save a clean file.
- Steps: 1. Drop the scan. 2. Adjust sensitivity and review. 3. Save.
- FAQ: What counts as blank? Will it remove pages with only a page number? Can I keep a page it marked? Does it work on digital PDFs?
- Related: Page Organizer, Compress, OCR.

### Annotator (`/pdf-annotator/`)
- Intent: highlight and comment on a PDF.
- Keywords: annotate pdf, highlight pdf, add comments to pdf, draw on pdf.
- Title: `Annotate PDF: Highlight, Comment, Draw - PDF Studio`
- Description: `Highlight text, add notes, draw and add text boxes on a PDF in your browser, then save real annotations other readers can see. Free, nothing uploaded.`
- H1: PDF Annotator
- Intro: Mark up a PDF with highlights, notes, shapes and a pen. The marks are saved as standard annotations.
- Steps: 1. Open the PDF. 2. Choose a tool and mark up. 3. Save or flatten.
- FAQ: Will my highlights show in other readers? Can I edit existing comments? Can I highlight a scanned page? Can I export the comments?
- Related: Sign PDF, Flatten, Compare Two PDFs.

### Watermark (`/watermark/`)
- Intent: add a text or logo watermark.
- Keywords: add watermark to pdf, pdf watermark, confidential watermark pdf, logo watermark pdf.
- Title: `Add a Watermark to PDF, Text or Logo - PDF Studio`
- Description: `Add a text or logo watermark to every PDF page with your own size, angle, opacity and position, and preview it first. Runs in your browser. Free, no upload.`
- H1: Add Watermark to PDF
- Intro: Stamp "CONFIDENTIAL", "DRAFT" or your logo across your pages. Preview the angle and opacity before saving.
- Steps: 1. Drop the PDF. 2. Type text or add a logo, then adjust. 3. Download.
- FAQ: Can someone remove the watermark? Can I put it behind the text? Can I watermark only some pages? Can I make one copy per recipient?
- Related: Page Numbers, Password Protect, Flatten.

### Page Numbers, Header & Footer (`/page-numbers-header-and-footer/`)
- Intent: number pages or add header text.
- Keywords: add page numbers to pdf, pdf header and footer, bates numbering pdf, number pdf pages.
- Title: `Add Page Numbers, Header and Footer - PDF Studio`
- Description: `Add page numbers, headers and footers to a PDF with your format, position and start number, or Bates numbers for legal files. Free and runs in your browser.`
- H1: Page Numbers, Header and Footer
- Intro: Number your pages in any format and corner, and add header or footer text. Skip the cover and start where you need.
- Steps: 1. Drop the PDF. 2. Choose format and position. 3. Download.
- FAQ: Can I start numbering on page 3? What is Bates numbering? Can I use Urdu or Arabic digits? Will numbers overlap my footer?
- Related: Merge, Watermark, Bookmarks Editor.

### Bookmarks Editor (`/bookmarks-editor/`)
- Intent: add or edit PDF bookmarks.
- Keywords: add bookmarks to pdf, edit pdf outline, pdf table of contents.
- Title: `PDF Bookmarks Editor, Add and Edit - PDF Studio`
- Description: `Add, rename, nest and fix PDF bookmarks in your browser, or build them from headings, so readers can jump to each chapter. Free and nothing is uploaded.`
- H1: PDF Bookmarks Editor
- Intro: Build the bookmark panel readers see in their PDF app. Add chapters by hand or from large headings.
- Steps: 1. Open the PDF. 2. Add and arrange bookmarks. 3. Save.
- FAQ: Can it make bookmarks automatically? Will they show on phones? Can I import a list? Can I fix broken bookmarks?
- Related: Page Numbers, Merge, Split.

### Night Mode (`/night-mode/`)
- Intent: read a PDF in dark colours.
- Keywords: dark mode pdf, invert pdf colors, pdf night mode.
- Title: `PDF Night Mode, Dark Colours for Reading - PDF Studio`
- Description: `Turn a white PDF into dark or sepia pages for reading at night, keep photos in colour, and read in the browser or download. Free, private, no upload.`
- H1: PDF Night Mode
- Intro: Swap bright white pages for dark grey, sepia or black. Read here or download a copy for your phone.
- Steps: 1. Drop the PDF. 2. Pick a scheme. 3. Read or download.
- FAQ: Why is the file bigger? Can I still select text? Will photos look wrong? Can I go back to normal?
- Related: Offline Viewer, Grayscale, Compress.

### N-up Pages (`/n-up-pages/`)
- Intent: print several pages per sheet.
- Keywords: multiple pages per sheet pdf, 2 pages per page pdf, 4 slides per page pdf, n-up pdf.
- Title: `Print 2, 4 or More PDF Pages per Sheet - PDF Studio`
- Description: `Put 2, 4, 6, 8, 9 or 16 PDF pages on each sheet with your order, gaps and borders, ready to print. Saves paper. Runs in your browser, free, no upload.`
- H1: N-up Pages
- Intro: Fit several pages on one sheet for handouts and cheaper printing. Choose order, spacing and borders.
- Steps: 1. Drop the PDF. 2. Pick pages per sheet. 3. Download and print.
- FAQ: Will text be too small? What order are pages placed in? Can I use A3? Can I add borders?
- Related: Booklet Maker, Manual Duplex Reorder, Resize Pages.

### Booklet Maker (`/booklet-maker/`)
- Intent: print a folded booklet.
- Keywords: pdf booklet maker, print booklet from pdf, saddle stitch imposition, a5 booklet pdf.
- Title: `PDF Booklet Maker for Folded Printing - PDF Studio`
- Description: `Rearrange a PDF into booklet order so you can print double-sided, fold and staple. Left or right binding and blank-page padding. Free, in your browser.`
- H1: Booklet Maker
- Intro: Get pages in the right order to print, fold and staple a booklet. Right binding is there for Urdu and Arabic books.
- Steps: 1. Drop the PDF. 2. Pick sheet size and binding. 3. Print both sides, flip on short edge.
- FAQ: Why does it add blank pages? Which way do I flip the paper? What is creep? Can I bind on the right?
- Related: N-up Pages, Manual Duplex Reorder, Bleed & Margins.

### Poster Tiling (`/poster-tiling/`)
- Intent: print a big poster on A4 sheets.
- Keywords: print poster on multiple pages, pdf poster tiling, tile pdf a4, large print on a4.
- Title: `Print a Large Poster on A4 Sheets - PDF Studio`
- Description: `Enlarge a PDF page into a poster and split it across A4 or Letter sheets with overlap, crop marks and an assembly map. Free and runs in your browser.`
- H1: Poster Tiling
- Intro: Set the final size and the tool splits the page across sheets you can tape together. Overlap and labels help line them up.
- Steps: 1. Drop the PDF. 2. Set poster size and overlap. 3. Print and assemble.
- FAQ: How many sheets will I need? Why does my picture look blocky? What overlap should I use? Can I print on A3?
- Related: Resize Pages, Bleed & Margins, N-up Pages.

### Bleed & Margins (`/bleed-and-margins/`)
- Intent: add bleed for a print shop.
- Keywords: add bleed to pdf, pdf crop marks, print ready pdf bleed, 3mm bleed pdf.
- Title: `Add Bleed and Crop Marks to a PDF - PDF Studio`
- Description: `Add 3 mm bleed (or your own size), crop marks and extra margins to a PDF so the print shop can trim it cleanly. Free, in your browser, nothing uploaded.`
- H1: Bleed and Margins
- Intro: Print shops ask for bleed so colour runs past the cut. Add it, set crop marks and send a file they can trim.
- Steps: 1. Drop the PDF. 2. Set bleed and marks. 3. Download.
- FAQ: What is bleed? How much bleed do print shops want? Is mirrored bleed as good as a designer's? What are trim and bleed boxes?
- Related: Poster Tiling, Booklet Maker, Resize Pages.

### Manual Duplex Reorder (`/manual-duplex-reorder/`)
- Intent: print double-sided on a single-sided printer.
- Keywords: manual duplex printing, print double sided manually, odd even pages pdf.
- Title: `Manual Double-Sided Printing Helper - PDF Studio`
- Description: `Print double-sided on a one-sided printer: get odd pages first, then even pages in the right order, with a printer test sheet. Free, in your browser.`
- H1: Manual Duplex Reorder
- Intro: Two downloads and one flip of the paper stack give you double-sided pages. A test sheet shows how your printer feeds.
- Steps: 1. Drop the PDF. 2. Print pass 1. 3. Reload the stack as shown and print pass 2.
- FAQ: Why are my backs upside down? What if the page count is odd? How do I know if output is face up? Does it work with booklets?
- Related: Booklet Maker, N-up Pages, Page Organizer.

### Compress (`/compress-pdf/`)
- Intent: make a PDF smaller.
- Keywords: compress pdf, reduce pdf size, compress pdf to 200kb, pdf size reducer, compress pdf offline.
- Title: `Compress PDF to a Smaller Size, Privately - PDF Studio`
- Description: `Shrink PDFs in your browser by resizing and recompressing images, or aim for a target size in KB. Check quality before you download. Free, no upload.`
- H1: Compress PDF
- Intro: Make a PDF small enough for a portal or email without sending it to anyone. See the new size and check a page before you save.
- Steps: 1. Drop the PDF. 2. Pick a level or target size. 3. Check and download.
- FAQ: Why did my PDF barely shrink? Can I get it under 300 KB? Will text get blurry? Is it safe for bank statements?
- Related: Grayscale, Images to PDF, Merge.

### Grayscale (`/grayscale/`)
- Intent: convert a colour PDF to black and white.
- Keywords: pdf to grayscale, convert pdf to black and white, remove color from pdf.
- Title: `Convert PDF to Grayscale, Black and White - PDF Studio`
- Description: `Turn a colour PDF into grayscale for cheaper printing, keep text sharp, and preview before saving. Runs in your browser. Free, nothing is uploaded.`
- H1: Grayscale PDF
- Intro: Remove colour from pages so they print well on an office laser printer. Text stays as text where possible.
- Steps: 1. Drop the PDF. 2. Pick method. 3. Download.
- FAQ: Will text stay selectable? Does grayscale make the file smaller? Can I make text pure black? Why did some pages become images?
- Related: Compress, N-up Pages, Night Mode.

### Resize Pages (`/resize-pages/`)
- Intent: change PDF page size.
- Keywords: resize pdf pages, letter to a4 pdf, change pdf page size, scale pdf to a4.
- Title: `Resize PDF Pages to A4, Letter or Custom - PDF Studio`
- Description: `Change PDF page size to A4, Letter, A3, Legal or a custom size, scaled to fit or fill, with a preview. Free and works in your browser with no upload.`
- H1: Resize PDF Pages
- Intro: Convert every page to the paper size you print on. Content is scaled evenly and centred.
- Steps: 1. Drop the PDF. 2. Choose size and fit. 3. Download.
- FAQ: Will it stretch my pages? Can I resize only some pages? What is the difference between fit and fill? Does Letter to A4 cut anything?
- Related: Crop & Margins, N-up Pages, Poster Tiling.

### Flatten (`/flatten/`)
- Intent: lock form fields and annotations.
- Keywords: flatten pdf, flatten pdf form, make pdf non editable.
- Title: `Flatten PDF Forms and Annotations - PDF Studio`
- Description: `Flatten filled form fields and comments into the page so they cannot be changed in ordinary PDF readers. Free, private, and runs in your browser.`
- H1: Flatten PDF
- Intro: Turn filled fields and comments into fixed page content. Use it before sending a completed form.
- Steps: 1. Drop the PDF. 2. Choose forms, annotations or both. 3. Download.
- FAQ: Can flattened fields be edited again? Why did my field values disappear? Does it work on XFA forms? Is raster flatten safer?
- Related: Form Filler, Annotator, Sign PDF.

### Crop & Margins (`/crop-and-margins/`)
- Intent: trim PDF margins.
- Keywords: crop pdf, trim pdf margins, remove white margins pdf.
- Title: `Crop PDF and Trim White Margins - PDF Studio`
- Description: `Crop PDF pages by dragging a box or entering millimetres, apply to all or some pages, or trim white margins automatically. Free, runs in your browser.`
- H1: Crop and Margins
- Intro: Cut away scanner edges or wide margins on all pages at once. Auto trim finds the content for you.
- Steps: 1. Drop the PDF. 2. Drag the crop box or use auto trim. 3. Download.
- FAQ: Is cropped content really gone? Can I crop odd and even pages differently? Can I add margins? Why do pages look different sizes?
- Related: Resize Pages, Bleed & Margins, Compress.

### Sign PDF (`/sign-pdf/`)
- Intent: put a signature on a PDF.
- Keywords: sign pdf, add signature to pdf, e-sign pdf free, sign pdf online without uploading.
- Title: `Sign a PDF Without Uploading It - PDF Studio`
- Description: `Draw, type or upload your signature and place it on any PDF page, plus the date. Your file and signature stay in your browser. Free, no sign-up needed.`
- H1: Sign PDF
- Intro: Add your signature where it belongs on any page and save the signed PDF. Saved signatures stay on this device only.
- Steps: 1. Open the PDF. 2. Draw, type or upload a signature. 3. Place it and save.
- FAQ: Is this a legal digital signature? Can I sign several pages? Where is my saved signature kept? Can I add the date?
- Related: Signature Maker, Initials on Every Page, Flatten.

### Form Filler (`/form-filler/`)
- Intent: fill a PDF form.
- Keywords: fill pdf form, fill pdf online free, type on pdf, fillable pdf.
- Title: `Fill PDF Forms in Your Browser - PDF Studio`
- Description: `Type into fillable PDF forms, tick boxes and pick options, or add text anywhere on forms that are not fillable. Save or flatten. Free and nothing uploaded.`
- H1: Fill PDF Forms
- Intro: Fill in any PDF form and save a clean copy. For forms that are not fillable, click to add text where you need it.
- Steps: 1. Open the form. 2. Fill the fields. 3. Save or flatten.
- FAQ: Why can I not type in this form? Can I save my answers for next time? Does Urdu text work? What are XFA forms?
- Related: Flatten, Sign PDF, Annotator.

### Signature Maker (`/signature-maker/`)
- Intent: create a signature image.
- Keywords: signature maker, create signature png, transparent signature, draw signature online.
- Title: `Signature Maker, Transparent PNG - PDF Studio`
- Description: `Draw or type a signature, or clean up a photo of your paper signature, and download a transparent PNG or SVG. Free, private and runs in your browser.`
- H1: Signature Maker
- Intro: Make a clean signature image with a transparent background. Use it on PDFs, emails or documents.
- Steps: 1. Draw, type or upload a photo. 2. Adjust and trim. 3. Download PNG or SVG.
- FAQ: How do I remove the paper background? What size should it be? Can I use it in Word? Is my signature saved?
- Related: Sign PDF, Stamp Maker, Initials on Every Page.

### Stamp Maker (`/stamp-maker/`)
- Intent: make a company stamp image.
- Keywords: stamp maker online, company stamp png, round stamp maker, received stamp.
- Title: `Online Stamp Maker, Round or Rectangle - PDF Studio`
- Description: `Design a round, oval or rectangle stamp with your company name, city and date, then download a transparent PNG or place it on a PDF. Free, in your browser.`
- H1: Stamp Maker
- Intro: Make a clean stamp for "Received", "Paid" or your company name. Place it on a PDF or save it as an image.
- Steps: 1. Pick a shape. 2. Type the ring and centre text. 3. Download or place on a PDF.
- FAQ: Can I write the name in Urdu? Is an image stamp legally valid? Can I add a date? What size is a normal stamp?
- Related: Sign PDF, Signature Maker, Watermark.

### Initials on Every Page (`/initials-on-every-page/`)
- Intent: initial every page of a contract.
- Keywords: initial every page pdf, add initials to pdf, initials on all pages.
- Title: `Add Initials to Every PDF Page - PDF Studio`
- Description: `Draw or type your initials once and place them on every page of a PDF in the same corner, with an optional date. Free, private and in your browser.`
- H1: Initials on Every Page
- Intro: Long agreements often need initials on every page. Place them once and they are copied to each page.
- Steps: 1. Open the PDF. 2. Make your initials and pick a corner. 3. Save.
- FAQ: Can two people initial? Can I skip the last page? Does it work on landscape pages? Is this a legal signature?
- Related: Sign PDF, Signature Maker, Page Numbers.

### Password Protect (`/password-protect/`)
- Intent: lock a PDF with a password.
- Keywords: password protect pdf, encrypt pdf, lock pdf, add password to pdf.
- Title: `Password Protect a PDF With AES-256 - PDF Studio`
- Description: `Add a password to a PDF with AES-256 encryption and choose print or copy permissions, all in your browser. The file and password never leave. Free.`
- H1: Password Protect PDF
- Intro: Lock a PDF so only people with the password can open it. Encryption happens on your device.
- Steps: 1. Drop the PDF. 2. Type the password twice. 3. Download.
- FAQ: How strong is AES-256? What is an owner password? Can you recover my password? Can I protect many files at once?
- Related: Unlock, Redactor, Watermark.

### Unlock (`/unlock/`)
- Intent: remove a password you know.
- Keywords: unlock pdf, remove password from pdf, pdf password remover, decrypt pdf.
- Title: `Remove a Known Password From a PDF - PDF Studio`
- Description: `Type the password you already know and save an unlocked copy of your PDF, with print and copy limits removed. Runs in your browser. Free, nothing uploaded.`
- H1: Unlock PDF
- Intro: Save a copy of a protected PDF that opens without a password. You need to know the password; nothing is guessed.
- Steps: 1. Drop the PDF. 2. Type the password. 3. Download.
- FAQ: Can it crack a forgotten password? Why do bank statements have passwords? Can I remove print restrictions? Is my password stored?
- Related: Password Protect, Compress, Merge.

### Redactor (`/redactor/`)
- Intent: permanently hide sensitive text.
- Keywords: redact pdf, black out text in pdf, remove sensitive information pdf, redact pdf free.
- Title: `Redact PDF Text Permanently, Free - PDF Studio`
- Description: `Find and black out account numbers, CNIC numbers and names in a PDF, and remove the hidden text for real, not just cover it. Free, runs in your browser.`
- H1: Redact PDF
- Intro: Black boxes alone do not hide text. This tool removes what is under them and checks the result.
- Steps: 1. Open the PDF. 2. Search or draw areas. 3. Apply and download.
- FAQ: Is a black box enough? Why is redacted text not selectable? Does it remove metadata? Can I redact every CNIC number at once?
- Related: Metadata Editor, Password Protect, Flatten.

### Metadata Editor (`/metadata-editor/`)
- Intent: view or remove PDF properties.
- Keywords: edit pdf metadata, remove pdf metadata, change pdf title author.
- Title: `Edit or Remove PDF Metadata - PDF Studio`
- Description: `See and change a PDF's title, author, subject, keywords and dates, or remove all metadata before sharing. Free, private and runs in your browser.`
- H1: PDF Metadata Editor
- Intro: Check what your PDF says about itself and fix it. Clear the author name before you send a file out.
- Steps: 1. Open the PDF. 2. Edit or clear fields. 3. Save.
- FAQ: What is XMP? Does the title show in search results? Can I edit many files at once? Why does the creator say Word?
- Related: Redactor, Compress, Password Protect.

### Attachment Extractor (`/attachment-extractor/`)
- Intent: save files embedded in a PDF.
- Keywords: extract attachments from pdf, pdf embedded files, pdf portfolio extract.
- Title: `Extract Attachments From a PDF - PDF Studio`
- Description: `List and save files embedded inside a PDF, such as XML e-invoice data or spreadsheets, one by one or as a ZIP. Runs in your browser. Free, nothing uploaded.`
- H1: Attachment Extractor
- Intro: Some PDFs carry other files inside them. See what is attached and save it.
- Steps: 1. Drop the PDF. 2. Review the list. 3. Download files or the ZIP.
- FAQ: Why does my PDF have a paperclip? Is it safe to open attachments? Can I add an attachment? What is a PDF portfolio?
- Related: Extract Images, Metadata Editor, PDF to Text.

### Site pages

| Page | Title | Description |
|---|---|---|
| Home | `PDF Studio: 42 Private PDF Tools in Your Browser` | `Merge, split, compress, convert, sign, protect and print PDFs with 42 free tools that run in your browser. Your files are never uploaded. No sign-up.` |
| About | `About PDF Studio and Who Builds It` | `Who builds PDF Studio, why every tool runs in your browser instead of a server, and how files stay on your device. Contact details and profile links.` |
| Contact | `Contact PDF Studio` | `Email the person who builds PDF Studio with a bug, a tool idea or a question about privacy. There is no form, just an email address and profile links.` |
| Privacy | `Privacy Policy - PDF Studio` | `How PDF Studio handles your files (never uploaded), what is saved in your browser, the consent-based analytics we use and how to clear or opt out.` |
| Cookies | `Cookie and Storage Policy - PDF Studio` | `Every cookie and localStorage key PDF Studio uses, what it is for and how long it lasts, plus how to change consent and clear saved tool settings.` |
| Sponsors | `Sponsor PDF Studio` | `Put your brand beside 42 PDF tools used by students, offices and freelancers. See the sponsor slots, the rules for listings and how to get in touch.` |

All of these are 60 characters or fewer for titles and 140 to 160 for descriptions; recount after any edit.

### Blog post outlines

**1. `/blog/merge-and-compress-pdf-for-university-portal/`**
- Angle: a student uploading CNIC, transcripts and a degree into one file under a portal's size limit, done without uploading the documents to a converter site.
- Sections: why portals reject files (size, format, page order); scanning with a phone in good light; Images to PDF for the CNIC front and back; Merge in the order the portal lists; Compress to the limit and checking the stamp is still readable; common mistakes (photos at full 12 MP, wrong order, password-protected statements); short FAQ.
- Links to: Scan to PDF, Images to PDF, Merge, Compress; sister: dockit for anyone who also needs a fee receipt.
- Verify first: the actual size limits of 2 or 3 named portals (HEC, a university admissions page) on the day of writing, with links; measure real before and after sizes from a test file.

**2. `/blog/print-a-booklet-at-home-from-a-pdf/`**
- Angle: printing a 16 page event programme or Urdu poetry booklet on a home printer that cannot print both sides.
- Sections: what booklet order means (with a diagram of a 4-sheet booklet); Booklet Maker settings, including right binding; manual duplex for one-sided printers and the test sheet; folding and stapling; common mistakes (flipping on the long edge, odd page counts, margins too small); FAQ.
- Links to: Booklet Maker, Manual Duplex Reorder, N-up Pages; sister: printkit for printable templates.
- Verify first: test the full flow on at least two real printers (one face-up, one face-down output) and photograph the results for the post.

## 9. Quality bar: not vibe coded

**Writing.**

- No em dashes or en dashes anywhere, including `site.config.ts` descriptions (the current ones contain them and must be rewritten) and OG images.
- None of the banned phrases from `docs/PROJECT_RULES.md` A5: no "unlock" as a verb about benefits (the Unlock tool name is fine), no "seamless", "elevate", "delve", "robust", "game-changer".
- No fake user counts, "trusted by", star ratings or testimonials. No "100% secure" claims; say what actually happens ("the file is read by your browser and never sent").
- Every tool intro states the result in plain words. Examples use real situations: a Lahore print shop asking for 3 mm bleed, a scanned NADRA form, a Karachi landlord's rent agreement, a HEC attestation pack.
- Every limit is stated honestly: OCR accuracy on Nastaliq, Sign PDF is not a certificate signature, watermarks can be removed, Night Mode makes image PDFs.

**Design.**

- No gradient hero, no stock illustrations of people with laptops, no emoji icons, no lorem ipsum.
- No default component-library look: buttons, inputs and the drop zone are styled to the cream and ribbon theme.
- 4 px base spacing scale (4, 8, 12, 16, 24, 32, 48).
- Every empty state has the sample file link and a one-line description of what happens.
- Thumbnails always show the real page, never a generic PDF icon once loaded.

**Code.**

- TypeScript strict; no `any` in `lib/`.
- Pure functions in `lib/` (page-range parser, booklet imposition order, duplex pass order, N-up grid, poster tile count, image fit scale, blank-page ratio, redaction pattern regexes) with unit tests using worked examples: an 8 page booklet, a 7 page duplex job, `1-3, 5, 8-` on a 10 page file, a CNIC pattern that must not match a phone number.
- Workers have typed message contracts.
- No dead code or commented-out blocks; scaffold placeholder text is removed when a tool ships.
- `node scripts/check-bundle.mjs` and `node scripts/check-dashes.mjs` pass.

**Accuracy.**

- Each method above has a test and a source comment (for example the Rec. 709 luminance coefficients, the ID-1 card size from ISO/IEC 7810, the PDF spec section for TrimBox and BleedBox).
- Anything legal or regional (e-signature law notes, ID number formats used by redaction presets) lives in `lib/data/regional.ts` with a `lastChecked` date shown on the relevant tool pages.

## 10. Definition of done

- [ ] All 42 tools built to the specs in section 3 and set to `ready: true` one by one.
- [ ] Shared PDF core in `lib/` with unit tests for every pure function listed in section 9.
- [ ] Encrypted, damaged, huge and scanned inputs handled with the messages in section 3.
- [ ] English plus `es`, `pt`, `fr`, `de`, `ru`, `ar`, `ur`, `hi`, `id`, `zh` with native titles, descriptions, H1s, intros and FAQs.
- [ ] RTL layout checked in `ar` and `ur`, including the sidebar, the ribbon and Booklet Maker defaults.
- [ ] Missing translation keys fail CI.
- [ ] Titles and descriptions from section 8 in place and length-checked.
- [ ] Sitemaps per locale with hreflang and `x-default`; coming-soon tools `noindex` and out of sitemaps.
- [ ] JSON-LD (`WebSite`, `Organization`, `WebApplication`, `BreadcrumbList`, `FAQPage`, `HowTo`) validates in the Rich Results Test.
- [ ] OG image generated per tool.
- [ ] Fraunces and Source Sans 3 in `layout.tsx`, tokens from section 5 in CSS, `site.theme.accent` set to `#D53838`.
- [ ] Sidebar layout and ribbon bookmark built; logo files in `public/brand/`.
- [ ] Keyboard-only run through Merge, Page Organizer, Sign PDF and Redactor; screen reader check with NVDA and VoiceOver.
- [ ] Contrast ratios re-measured after any colour change.
- [ ] Bundle check under 150 KB gzip per tool route; heavy libraries load on demand.
- [ ] Lighthouse 95+ in all four categories on home and the top five tools, mobile profile.
- [ ] Privacy policy, cookie policy (listing every `pdfweave:` key), terms, disclaimer, about, contact and sponsors pages live; sponsor list beside every tool.
- [ ] Two blog posts from section 8 published after the listed checks.
- [ ] `netlify.toml` cache and security headers in place; deployed to https://pdfweave.netlify.app and verified in Search Console and Bing Webmaster Tools.
