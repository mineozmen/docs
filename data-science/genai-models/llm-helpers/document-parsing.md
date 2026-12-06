---
description: >-
  Rierino turns documents — PDFs, spreadsheets, Office files, images, HTML, and
  audio — into clean RAG content
---

# Document Parsing

Rierino turns documents into clean content for RAG and agents. Pick the helper by input:

| Helper                                                           | Best for                                                        | Output                                                                      |
| ---------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [PDF (OCR)](document-parsing.md#pdf-ocr)                         | PDFs, digital or scanned                                        | Markdown with tables, headings, charts, diagrams, QR codes; optional chunks |
| [Docling](document-parsing.md#docling)                           | Office files, images, HTML, text, e-mail, XML, audio (and PDFs) | Markdown / HTML / JSON / text; optional chunks                              |
| [Excel to Markdown](document-parsing.md#excel-to-markdown)       | Plain data sheets                                               | One Markdown table per sheet                                                |
| [Embedded Attachments](document-parsing.md#embedded-attachments) | Files inside a PDF (e-invoice XML)                              | Metadata, original bytes, or converted content                              |
| [BPMN Process Models](document-parsing.md#bpmn-process-models)   | BPMN 2.0 models                                                 | Step-by-step Markdown; optional chunks                                      |

All helpers take `base64Data`, or `path` + `connection`, as their source, and return `null` content when no source is given.

***

### Shared source

Common to all helpers on this page. Passed under `source` in the process config.

| Field                     | Description                                                                                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `base64Data`              | Base64-encoded file content (with or without a `data:...;base64,` prefix)                                                                                                            |
| `path`                    | Remote file path, downloaded via the named `connection`                                                                                                                              |
| `connection`              | Name of the connection to use when `path` is set                                                                                                                                     |
| `filename` / `format`     | Optional file-type hint for `base64Data`. Docling uses it to pick the reader (default `.pdf`; must be a bare extension such as `docx`). Other helpers detect the type from the file. |
| `documentId` / `fileName` | Optional document id and file name for the output and chunk metadata. Default id: `sha256-` + the first 16 hex digits of the file hash.                                              |

***

### Excel to Markdown

`POST /api/request/rierino_llm.xlsx/XLSXProcess`

Reads every sheet of an Excel file into a Markdown table. Sheet names become level-2 headings, sheets are separated by a horizontal rule (`---`), and empty cells are left blank. Read options and table formatting are passed to pandas.

{% hint style="info" %}
For workbooks laid out as reports, use [Docling](document-parsing.md#docling). It reads values as Excel displays them and splits tables at empty rows and columns. This handles titles, several tables per sheet, merged cells, and number formats such as percentages and dates. XLSXProcess is the simple, fast option for plain data sheets.
{% endhint %}

Every request uses the shared `{"args": {...}}` envelope. See [LLM helpers](https://docs.rierino.com/data-science/genai-models/llm-helpers) for `args`, `source`, and `connections`.

#### Parameters

Passed under `parameters`.

| Parameter  | Type | Default | Description                            |
| ---------- | ---- | ------- | -------------------------------------- |
| `excel`    | dict | `{}`    | Excel read options (see below)         |
| `markdown` | dict | `{}`    | Markdown rendering options (see below) |

**Excel options (`parameters.excel`)**

| Parameter    | Type                       | Default             | Description                                             |
| ------------ | -------------------------- | ------------------- | ------------------------------------------------------- |
| `sheet_name` | string / int / list / null | `null` (all sheets) | Sheet or sheets to read.                                |
| `header`     | int / list / null          | `0`                 | Header row. Use `null` when the sheet has no header.    |
| `skiprows`   | int / list                 | `0`                 | Rows to skip at the start.                              |
| `usecols`    | string / list              | all                 | Columns to read, such as `"A:D"` or `["Name", "Date"]`. |
| `dtype`      | dict                       | —                   | Column types, such as `{"id": "str"}`.                  |
| `na_values`  | list                       | standard            | Extra values treated as empty.                          |
| `engine`     | string                     | auto                | `openpyxl`, `xlrd` for legacy `.xls`, or `odf`.         |

**Markdown options (`parameters.markdown`)**

| Parameter  | Type   | Default   | Description                         |
| ---------- | ------ | --------- | ----------------------------------- |
| `index`    | bool   | `false`   | Include the row index.              |
| `tablefmt` | string | `"pipe"`  | `pipe`, `grid`, `simple`, and more. |
| `floatfmt` | string | `"g"`     | Float format, such as `".2f"`.      |
| `numalign` | string | `"right"` | Number alignment.                   |
| `stralign` | string | `"left"`  | Text alignment.                     |

#### Output

| Field | Type          | Description                                                              |
| ----- | ------------- | ------------------------------------------------------------------------ |
| `md`  | string / null | All sheets rendered as Markdown tables. `null` if no source was provided |

#### Example

```json
{ "args": { "source": { "path": "reports/data.xlsx", "connection": "ftp" }, "parameters": { "excel": { "sheet_name": "Invoices", "dtype": { "ID": "str" } }, "markdown": { "floatfmt": ".2f" } } } }
```

***

### Embedded Attachments

`POST /api/request/rierino_llm.attachments/AttachmentProcess`

Reads files carried inside a document without converting the document itself. PDF/A-3 e-invoices, including ZATCA, Factur-X, and ZUGFeRD, often embed signed UBL or CII XML. The helper lists attachments, returns unchanged bytes for signature validation, or converts each attachment to Markdown.

The same options are available through `attachments` in **PDF Extraction (OCR)** and **Document Conversion (Docling)**. This lets one call read a PDF's text and its XML. See [Reading attachments from OCR or Docling](https://docs.rierino.com/data-science/genai-models/llm-helpers/document-parsing#reading-attachments-from-ocr-or-docling).

Currently, PDFs are supported. Embedded PDF files use `source: "pdf:embedded"` and include their PDF/A-3 relationship and MIME type. Page attachment annotations use `source: "pdf:annotation"` and include `page`. Other files return `attachments: []`.

Every request uses the shared `{"args": {...}}` envelope. See [LLM helpers](https://docs.rierino.com/data-science/genai-models/llm-helpers) for `args`, `source`, and `connections`.

#### Source (`args.source`)

Use `base64Data`, or `path` with `connection`. `filename` and `format` are optional. The format is detected from the file bytes.

#### Parameters (`args.parameters`)

| Parameter         | Type          | Default            | Description                                                                                                                                                                                            |
| ----------------- | ------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `mode`            | string        | `"list"`           | `list` returns metadata only. `extract` also returns unchanged base64 `data` and `sha256`. `convert` also returns converted attachment content. PDFs use OCR; other files, including XML, use Docling. |
| `names`           | list / string | —                  | File-name patterns, such as `"*.xml"`. Matching is case-insensitive.                                                                                                                                   |
| `extensions`      | list / string | —                  | Extensions to match, such as `"xml"`.                                                                                                                                                                  |
| `mime_types`      | list / string | —                  | MIME patterns to match, such as `"*/xml"`.                                                                                                                                                             |
| `relationships`   | list / string | —                  | PDF/A-3 relationship: `Source`, `Data`, `Alternative`, `Supplement`, or `Unspecified`.                                                                                                                 |
| `max_bytes`       | int           | `26214400` (25 MB) | Larger attachments are listed with `skipped`.                                                                                                                                                          |
| `max_attachments` | int           | `50`               | Attachments beyond this limit are listed with `skipped`.                                                                                                                                               |
| `include_data`    | bool          | `false`            | In `convert` mode, also returns the attachment bytes.                                                                                                                                                  |
| `password`        | string        | —                  | Password for an encrypted PDF.                                                                                                                                                                         |
| Other keys        | —             | —                  | In `convert` mode, other parameters pass to attachment conversion. Examples include `xml_signatures: false`, `xml_skip_binary`, `chunk`, `format`, and `ocr`.                                          |

An attachment must match every supplied filter. Lists can also be comma-separated strings.

#### Output

```json
{ "format": "pdf", "attachments": [{ "name": "invoice_2500003899.xml", "size": 14921, "mime": "application/xml", "source": "pdf:embedded", "relationship": "Source", "created": "2025-02-27T12:01:44+00:00", "modified": "2025-02-27T12:01:44+00:00", "sha256": "07abfdbc…", "data": "PD94bWwgdmVyc2lvbj0i…" }] }
```

| Field                                                            | Description                                                                                                                   |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `format`                                                         | Container format (`pdf`), or `null` when unsupported.                                                                         |
| `attachments[]`                                                  | `name`, `size`, `mime`, `source`, `relationship`, `description`, `page`, `created`, and `modified`. Empty values are omitted. |
| `attachments[].sha256` / `data`                                  | Returned when bytes were read: `extract`, or `convert` with `include_data`.                                                   |
| `attachments[].skipped`                                          | Why bytes were not read: too large, over the count limit, or unreadable.                                                      |
| `attachments[].route`, `format`, `content`, `chunks`, `document` | In `convert` mode, the conversion route (`ocr` or `docling`) and its result.                                                  |
| `attachments[].error`                                            | In `convert` mode, the attachment could not be read or conversion failed.                                                     |
| `error`                                                          | The document could not be opened, such as an encrypted PDF without `password`. `attachments` is `[]`.                         |

#### Examples

Signed e-invoice XML, unchanged for signature validation:

```json
{ "args": { "source": { "base64Data": "<base64 PDF>" }, "parameters": { "mode": "extract", "extensions": "xml" } } }
```

Invoice XML as Markdown chunks, without signatures:

```json
{ "args": { "source": { "base64Data": "<base64 PDF>" }, "parameters": { "mode": "convert", "relationships": ["Source", "Data", "Alternative"], "xml_signatures": false, "chunk": { "enabled": true } } } }
```

#### Reading attachments from OCR or Docling

Both accept `attachments` in `parameters`.

| Value                                                                          | Result                                                                                                |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `"skip"` (default)                                                             | Nothing is read.                                                                                      |
| `"list"`                                                                       | Output includes `attachments` with metadata for each file.                                            |
| `"separate"`                                                                   | Each attachment converts separately and returns in `attachments`. It never merges with the main text. |
| `{ "mode": "list" \| "separate", ...filters, limits, password, include_data }` | Same behavior with this helper's filters.                                                             |

OCR parameters can read PDF text and its XML in one call:

```json
{ "chunk": { "enabled": true }, "attachments": { "mode": "separate", "extensions": "xml", "include_data": true }, "xml_signatures": false }
```

***

### PDF (OCR)

`POST /api/request/rierino_llm.ocr/OCRProcess`

Extracts text from PDFs as structured Markdown. It reads the PDF's text layer first (fast, no model) and sends to OCR **only the pages that need it**: scanned pages, sideways or garbled pages, and pages with too little text. Digital pages come out with Markdown tables, section headings, footnotes and links, without running headers and footers. The result can be chunked in the same call.

* A page goes to OCR when its text is garbled (20+ words with a very short average word length, typical of rotated text), or when it has fewer than `page_min_chars` letters/digits **and** contains images.
* Blank pages and short divider pages without images keep their text layer.
* A failure on one page affects only that page.
* With `per_page_fallback: false`, one decision is made for the whole document.

#### Top-level parameters

Passed under `parameters`.

| Parameter              | Type          | Default       | Description                                                                                                                                                                                                             |
| ---------------------- | ------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ocr_engine`           | string        | `"tesseract"` | OCR backend: `tesseract`, `paddle`, `docling`, `auto`, or a comma-separated engine chain.                                                                                                                               |
| `min_chars`            | int           | `100`         | Whole-document mode (`per_page_fallback: false`) only: letters/digits the text layer must give in total.                                                                                                                |
| `min_avg_word_len`     | float         | `3.0`         | Text with a shorter average word length is treated as garbled (rotated text).                                                                                                                                           |
| `ocr_page_min_chars`   | int           | `50`          | Per-page threshold for engine chains and `auto`. Below it, the next engine is tried.                                                                                                                                    |
| `dpi_retry`            | int           | `300`         | High-resolution retry DPI for engine chains and `auto` (`0` disables it).                                                                                                                                               |
| `per_page_fallback`    | bool          | `true`        | Decide text layer vs OCR per page. `false`: one decision for the whole document.                                                                                                                                        |
| `page_min_chars`       | int           | `50`          | Letters/digits a page's text layer needs to be kept (pages below it are OCR'd only if they contain images).                                                                                                             |
| `text_layer_min_words` | int           | `8`           | A page with at least this many text-layer words is never OCR'd as a whole; its pictures are read by figure OCR.                                                                                                         |
| `ocr_images`           | bool          | `true`        | OCR pictures inside text pages (charts, diagrams, images of text) and insert their text as a `[Figure]` block.                                                                                                          |
| `ocr_image_regions`    | bool          | `true`        | On a scanned page with a short digital header/footer, keep the text layer and OCR only the images.                                                                                                                      |
| `ocr_min_words`        | int           | `8`           | An image-only page in a digital document that reads fewer words (a cover logo) is left out.                                                                                                                             |
| `vision`               | dict          | —             | Vision model for charts and pictured process diagrams over an OpenAI-compatible `/chat/completions` endpoint: `url`, `model`, `api_key`, `headers`, `timeout` (120), `prompt`, `params`. Without it, Tesseract is used. |
| `qr`                   | bool / dict   | on            | Read QR codes into `document.qr`. `false` turns it off.                                                                                                                                                                 |
| `attachments`          | string / dict | `"skip"`      | Files embedded in the PDF: `skip`, `list`, `separate`. See [Embedded Attachments](document-parsing.md#embedded-attachments).                                                                                            |
| `ocr_docling`          | dict          | `{}`          | docling-engine overrides: `engine` (`tesseract` default, `easyocr`, `rapidocr`, `auto`), `psm`, `pipeline`, `layout_model`.                                                                                             |
| `figure_min_conf`      | int           | `60`          | Figure words read with lower Tesseract confidence are dropped (other `figure_*` keys fine-tune figure OCR).                                                                                                             |
| `extract`              | dict          | `{}`          | pdfplumber open options (e.g. `{"password": "secret"}`)                                                                                                                                                                 |
| `page`                 | dict          | `{}`          | Page range and rendering options (see below)                                                                                                                                                                            |
| `ocr`                  | dict          | `{}`          | Shared OCR options (see below)                                                                                                                                                                                          |
| `ocr_tesseract`        | dict          | `{}`          | Tesseract-specific overrides, merged on top of `ocr`                                                                                                                                                                    |
| `ocr_paddle`           | dict          | `{}`          | Paddle-specific overrides, merged on top of `ocr`                                                                                                                                                                       |
| `chunk`                | dict          | `{}`          | Optional post-extraction [#chunking](text-processing.md#chunking "mention")                                                                                                                                             |

**Engine choice**

| Value         | Description                                                                                                                                                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tesseract`   | CPU, fast (\~0.5 s/page). Sideways pages are turned upright when they read poorly                                                                                                                                                                     |
| `paddle`      | Better on complex layouts and non-Latin scripts. CPU (standard model) or GPU (vision-language model)                                                                                                                                                  |
| `docling`     | docling's layout model and table recognition over Tesseract: best structure on CPU, several times slower                                                                                                                                              |
| `"a,b"` chain | Per page: the first engine reads it; later engines re-read it when its text is shorter than `ocr_page_min_chars`. `docling` also re-reads pages Tesseract found laid out as a table or form. Engines that aren't installed are skipped with a warning |
| `auto`        | The chain of installed engines `tesseract,paddle,docling`, with a `dpi_retry` re-read for pages still too short                                                                                                                                       |

**Page options (`parameters.page`)**

| Parameter           | Type | Default      | Description                                                                           |
| ------------------- | ---- | ------------ | ------------------------------------------------------------------------------------- |
| `first_page`        | int  | `null` (all) | First page to process, 1-indexed                                                      |
| `last_page`         | int  | `null` (all) | Last page to process, inclusive                                                       |
| `concatenate_pages` | bool | `true`       | Join all page outputs. When false, only the first page is returned                    |
| `dpi`               | int  | `200`        | Render resolution for OCR. Higher = better quality, slower                            |
| `extract_tables`    | bool | `true`       | Detect tables on text-layer pages and write them as Markdown tables in reading order. |
| `char_threshold`    | int  | `10`         | Smaller text outside tables is treated as a stray mark.                               |
| `text_params`       | dict | `{}`         | pdfplumber text settings, e.g. `{"x_tolerance": 1.5}` when words come out joined.     |

**Structure features (all on by default; `false` turns one off)**

| Parameter                                         | What it does                                                                                                        |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `detect_headings`                                 | Marks section headings as `#`/`##`/`###` and removes running headers/footers                                        |
| `max_heading_levels`                              | Heading levels from font sizes (default `3`)                                                                        |
| `detect_cover`                                    | A sparse first page is a cover: its largest text is the document title, kept in its own chunk                       |
| `drop_toc`                                        | Drops table-of-contents pages                                                                                       |
| `detect_columns`                                  | Reads multi-column pages column by column                                                                           |
| `continue_tables`                                 | A table continued on the next page gets the previous header repeated                                                |
| `footnotes`                                       | Footnotes become `[^1]` Markdown footnotes                                                                          |
| `hyperlinks`                                      | Web links become Markdown links                                                                                     |
| `form_fields`                                     | PDF form values written next to their labels; checkboxes as `[x]` / `[ ]`                                           |
| `infographics`                                    | Vector bar/column charts become tables; KPI cards keep their labels                                                 |
| `flowcharts`                                      | Vector process diagrams are written as step-by-step processes, like [BPMN](document-parsing.md#bpmn-process-models) |
| `split_spreads`                                   | Two printed pages on one PDF page are read as two pages; printed page numbers recorded                              |
| `watermark`                                       | Watermark text is reported in `document.watermark`, never in the text                                               |
| `fix_rotation`                                    | Sideways digital pages are turned upright before reading                                                            |
| `fix_rtl`                                         | Arabic/Hebrew text put in reading order; presentation forms become standard letters                                 |
| `normalize_digits`                                | Arabic-Indic digits and `٪ ٫ ٬` become ASCII                                                                        |
| `glyph_ocr`                                       | Glyphs the font gives no character for (`(cid:N)`) are read from the page image                                     |
| `ocr_tables` / `ocr_headings` / `ocr_orientation` | On OCR'd pages: ruled tables as Markdown, headings from size/colour, sideways scans turned upright                  |

**OCR options (`parameters.ocr`)**

The shared `lang` sets the document language and accepts either code style (`"eng"` or `"en"`); each engine normalises automatically. Supported languages include English, French, German, Spanish, Italian, Portuguese, Dutch, Russian, Turkish, Arabic, Chinese (Simplified/Traditional), Japanese, Korean, and Hindi.

`device` accepts `cpu` or `gpu` for Paddle.

**Tesseract options (`parameters.ocr_tesseract`)**

| Parameter            | Type   | Default | Description                                            |
| -------------------- | ------ | ------- | ------------------------------------------------------ |
| `min_conf`           | int    | `50`    | Drops words below this confidence.                     |
| `rebuild_paragraphs` | bool   | `true`  | Rebuilds paragraphs from OCR lines.                    |
| `script_reread`      | bool   | `true`  | Re-reads Arabic words misread as Latin with `eng+ara`. |
| `config`             | string | —       | Raw Tesseract config, e.g. `"--psm 6"`.                |
| `timeout`            | int    | `0`     | OCR timeout in seconds. `0` disables it.               |

Paddle's most useful overrides (`parameters.ocr_paddle`):

| Parameter                      | Type   | Default                       | Description                                                                 |
| ------------------------------ | ------ | ----------------------------- | --------------------------------------------------------------------------- |
| `device`                       | string | `"cpu"`                       | `cpu` or `gpu`. Determines the default backend                              |
| `use_vl_model`                 | bool   | `false` on CPU, `true` on GPU | `false` = standard PP-OCRv5 (CNN, fast on CPU); `true` = PaddleOCR-VL (GPU) |
| `use_doc_orientation_classify` | bool   | —                             | Detect and correct page rotation                                            |
| `vl_rec_backend`               | string | `"local"`                     | `local` or `openai` — offload VLM inference to a remote server              |
| `vl_rec_server_url`            | string | —                             | OpenAI-compatible base URL for remote VL inference                          |

#### Engine comparison

|                         | Text layer (pdfplumber)                  | Tesseract                                  | Paddle (CPU) | Paddle (GPU/VL)                 | docling (CPU)                                        |
| ----------------------- | ---------------------------------------- | ------------------------------------------ | ------------ | ------------------------------- | ---------------------------------------------------- |
| Digital PDFs            | Best                                     | —                                          | —            | —                               | —                                                    |
| Scanned PDFs            | —                                        | Good                                       | Good         | Best                            | Good text, best structure on CPU                     |
| Tables                  | Markdown                                 | Markdown for ruled tables, else plain text | Plain text   | Markdown                        | Markdown                                             |
| Headings                | Markdown (font size, weight, bookmarks)  | Markdown (letter size and colour)          | —            | Markdown                        | Markdown                                             |
| Running headers/footers | Removed                                  | Removed                                    | Removed      | Removed                         | Removed                                              |
| Rotated pages           | Turned upright                           | Turned upright when the page reads poorly  | Handles      | Handles                         | Not turned (use `auto`, where Tesseract reads first) |
| Non-Latin scripts       | Yes (Arabic/Hebrew put in reading order) | With language pack                         | Yes          | Yes                             | As its OCR engine (Tesseract language packs)         |
| Speed                   | Fast                                     | Fast (\~0.5 s/page)                        | Medium       | Slow (local) / network (remote) | Slow (\~8–17 s/page)                                 |
| GPU required            | No                                       | No                                         | No           | Yes                             | No (faster with one)                                 |

With `ocr_engine: "auto"`, each page uses the first engine that reads it well. Engine chains use their configured order.

#### Output

| Field             | Type          | Description                                                                                                                                                                        |
| ----------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `md`              | string / null | Extracted text. `null` if no source was provided; empty string if extraction yielded nothing.                                                                                      |
| `chunks`          | list          | Only when `chunk.enabled` is true (see Chunking).                                                                                                                                  |
| `document`        | object        | `file_name`, `doc_id`, `file_hash`, `title`; when found: `subtitle`, `cover_page`, `edition`, `running_header`, `watermark`, `qr`, `documents`, `glyph_repairs`, `ocr_corrections` |
| `attachments`     | list          | With `attachments` set to `list` or `separate`.                                                                                                                                    |
| `empty_pages`     | list          | Pages sent to OCR that gave no text (blank scans).                                                                                                                                 |
| `failed_pages`    | list          | Pages whose OCR failed with an engine error (not read, as opposed to blank).                                                                                                       |
| `unchunked_pages` | list          | Pages with text that ended up in no chunk (should be empty).                                                                                                                       |

#### Features

**Charts.** With `vision`, a chart picture becomes a `[Figure: chart]` block with a title and a `Category | Value` table. Vector charts become tables without a model.

**Process diagrams.** Vector or, with `vision`, pictured flowcharts become numbered steps with roles, decisions and branch conditions.

**QR codes.** These are listed in `document.qr`, never in the text. ZATCA e-invoice QR codes decode into `seller`, `vat_number`, `timestamp`, `total`, and `vat_total`.

**Printed page numbers.** Chunks keep real `pages` and printed `printed_pages`.

#### Examples

```json
{ "args": { "source": { "connection": "s3", "path": "invoices/inv-001.pdf" },
  "parameters": { "ocr_engine": "auto", "ocr": { "lang": "eng+ara" },
                  "chunk": { "enabled": true, "size_unit": "tokens", "chunk_size": 512, "chunk_overlap": 64 } } } }
```

```json
{ "args": { "source": { "base64Data": "<base64>" },
  "parameters": { "vision": { "url": "http://vllm:8000/v1/chat/completions", "model": "Qwen/Qwen2.5-VL-7B-Instruct" } } } }
```

```json
{ "args": { "source": { "base64Data": "<base64>" },
  "parameters": { "extract": { "password": "secret" }, "page": { "first_page": 1, "last_page": 5 } } } }
```

***

### Docling

Converts documents into Markdown, HTML, JSON, text, DocTags, VTT, or DocLang using [docling](https://github.com/docling-project/docling). It can also chunk converted content.

Use Docling for every format except PDF-first extraction. For PDFs, [PDF (OCR)](https://docs.rierino.com/data-science/genai-models/llm-helpers/document-parsing#pdf-ocr) is usually the better first choice. Docling also handles PDFs.

Supported inputs:

* PDF.
* Word, PowerPoint, and Excel, including legacy `.doc`, `.ppt`, and `.xls` files converted with LibreOffice.
* Images: `png`, `jpg`, `tif`, `bmp`, and `webp`.
* HTML, Markdown, and plain text.
* E-mail (`.eml`), including converted attachments.
* XML in any vocabulary, including UBL e-invoices.
* Audio, transcribed with Whisper.

Two entry points share one engine:

* `POST /api/request/rierino_llm.docling/DoclingProcess` — document to converted content, with optional chunks.
* `POST /api/request/rierino_llm.docling/ChunkerProcess` — document to chunks.

Every request uses the shared `{"args": {...}}` envelope. See [LLM helpers](https://docs.rierino.com/data-science/genai-models/llm-helpers) for `args`, `source`, and `connections`.

#### Source (`args.source`)

| Field                 | Description                                                                                                                             |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `base64Data`          | Base64 file content.                                                                                                                    |
| `path` + `connection` | Remote file and its configured connection.                                                                                              |
| `filename` / `format` | File-type hint for `base64Data`. The default is `.pdf`. `format` must be a bare extension, such as `docx` or `xlsx`; other values fail. |
| `documentId`          | Optional ID written to the output and chunk metadata. The default comes from the file hash.                                             |

#### DoclingProcess parameters

Passed under `parameters`.

| Parameter                      | Type          | Default               | Description                                                                                                                                                                                                |
| ------------------------------ | ------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `format`                       | string        | `"md"`                | Output format: `md`, `html`, `json`, `text`, `doctags`, `vtt`, `doclang`                                                                                                                                   |
| `asr_model`                    | string        | `"WHISPER_TURBO"`     | Whisper model for audio transcription                                                                                                                                                                      |
| `ocr`                          | dict          | `{}`                  | OCR for images and scanned PDFs. Set `engine` to `auto`, `tesseract`, `easyocr`, or `rapidocr`; `auto` is the default. `lang` defaults to `"eng+ara"` and `psm` sets the Tesseract page-segmentation mode. |
| `normalize_digits`             | bool          | `true`                | Converts Arabic-Indic digits and `٪ ٫ ٬` to ASCII in every output format.                                                                                                                                  |
| `normalize_presentation_forms` | bool          | `true`                | Converts Arabic presentation-form glyphs into standard letters. This helps with text pasted from PDFs.                                                                                                     |
| `hidden_content`               | string        | `"drop"`              | Controls hidden Word text, Excel rows, columns and sheets, and PowerPoint slides. Use `drop`, `flag`, or `keep`; `flag` retains marked content.                                                            |
| `picture_ocr`                  | bool          | `true`                | Reads pictures in Office files and images with Tesseract. Detected text follows as a `[Figure]` paragraph; photos and logos add nothing.                                                                   |
| `picture_ocr_min_px`           | int           | `100`                 | Skips pictures smaller than this size. This prevents OCR on icons.                                                                                                                                         |
| `qr`                           | bool / dict   | on                    | Lists QR codes from PDFs and images in `document.qr`. ZATCA fields are decoded.                                                                                                                            |
| `attachments`                  | string / dict | `"skip"`              | Controls files embedded in a PDF: `skip`, `list`, or `separate`. See [Embedded Attachments](https://docs.rierino.com/data-science/genai-models/llm-helpers/document-parsing#embedded-attachments).         |
| `layout_model`                 | string        | docling default       | Selects the Docling layout model for PDFs and images, such as `DOCLING_LAYOUT_HERON`.                                                                                                                      |
| `layout_model_fallback`        | string / null | `"DOCLING_LAYOUT_V2"` | Retries once with this model when the primary layout model cannot load. Set `null` to disable the retry.                                                                                                   |
| `convert`                      | dict          | `{}`                  | Conversion bounds (see below)                                                                                                                                                                              |
| `pipeline`                     | dict          | `{}`                  | PDF/image pipeline overrides (see below)                                                                                                                                                                   |
| `vlm`                          | dict          | `{}`                  | Convert with a vision-language model over an OpenAI-compatible endpoint. Takes precedence over `pipeline`                                                                                                  |
| `chunk`                        | dict          | `{}`                  | Optional post-conversion chunking. Requires `enabled: true`                                                                                                                                                |

**Convert bounds (`parameters.convert`)**

Use these to bound cost and memory on large documents.

| Parameter       | Type           | Description                                           |
| --------------- | -------------- | ----------------------------------------------------- |
| `page_range`    | `[start, end]` | 1-based page window to process                        |
| `max_num_pages` | int            | Abort cleanly if the document exceeds this many pages |
| `max_file_size` | int            | Abort cleanly if the file exceeds this many bytes     |
| `headers`       | dict           | HTTP headers for URL sources                          |

**Pipeline overrides (`parameters.pipeline`)**

Applies to PDF and image inputs.

| Parameter                 | Type  | Description                                                  |
| ------------------------- | ----- | ------------------------------------------------------------ |
| `do_ocr`                  | bool  | Run OCR (turn off for born-digital PDFs to save time/memory) |
| `do_table_structure`      | bool  | Recover table structure                                      |
| `images_scale`            | float | Render scale for page images (lower = less memory)           |
| `generate_page_images`    | bool  | Retain full-page images (memory-heavy — off by default)      |
| `generate_picture_images` | bool  | Retain extracted picture images                              |
| `table_structure_options` | dict  | e.g. `{ "mode": "accurate", "do_cell_matching": true }`      |
| `accelerator_options`     | dict  | e.g. `{ "device": "cuda", "num_threads": 8 }`                |

**VLM conversion (`parameters.vlm`)**

When present, docling converts pages with a **vision-language model** — running locally or on any OpenAI-compatible `/v1/chat/completions` endpoint (LocalAI, Ollama, vLLM) — instead of the standard layout+OCR pipeline.

| Parameter         | Type   | Default                          | Description                                                         |
| ----------------- | ------ | -------------------------------- | ------------------------------------------------------------------- |
| `url`             | string | Ollama localhost                 | Endpoint URL                                                        |
| `model`           | string | —                                | Model name                                                          |
| `headers`         | dict   | `{}`                             | Request headers, e.g. `{ "Authorization": "Bearer ..." }`           |
| `prompt`          | string | "Convert this page to markdown." | Instruction sent with each page image                               |
| `response_format` | string | `"markdown"`                     | Expected output: `markdown`, `doctags`, `html`, `otsl`, `plaintext` |
| `timeout`         | float  | `60`                             | Per-request timeout (seconds)                                       |
| `concurrency`     | int    | `1`                              | Concurrent page requests                                            |
| `scale`           | float  | `2`                              | Image scale sent to the model.                                      |
| `params`          | dict   | `{}`                             | Extra request parameters for the model endpoint.                    |

{% hint style="warning" %}
`response_format` must match what the model actually returns. Keep `markdown` for a general OCR/markdown VLM; use `doctags` only for docling-tags-native models (e.g. Granite-Docling / SmolDocling).
{% endhint %}

#### DoclingProcess output

| Field             | Type          | Description                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `format`          | string        | The format the content was exported to                                                                                                                                                                                                                                                                                                  |
| `content`         | string / null | Converted document. `null` if no source was provided or conversion failed                                                                                                                                                                                                                                                               |
| `chunks`          | list          | Only when `chunk.enabled` is true. The default `markdown` engine uses the shared Markdown chunker.                                                                                                                                                                                                                                      |
| `document`        | object        | With chunks, includes `file_name`, `doc_id`, `file_hash`, `title`, and `edition`. Word can add `header_text`, `reference`, `date`, `watermark`, `tracked_changes`, and `pages_estimated`; e-mail can add `email`, `attachments`, and `links`; images can add `rotated`. `qr` is returned whenever codes are found, even without chunks. |
| `attachments`     | list          | Returned when `attachments` is `list` or `separate`.                                                                                                                                                                                                                                                                                    |
| `tracked_changes` | bool          | Returned when a Word document contained tracked changes. Changes are accepted in the content.                                                                                                                                                                                                                                           |
| `failed_pages`    | list          | PDF or image pages that Docling could not process. These pages are omitted from `content`.                                                                                                                                                                                                                                              |

#### Office preparation

##### Word (`.docx` / `.doc`)

| Parameter            | Type | Default | Description                                                                                                           |
| -------------------- | ---- | ------- | --------------------------------------------------------------------------------------------------------------------- |
| `prepare_docx`       | bool | `true`  | Reads the document as Word displays it. Set `false` to use Docling's own reader.                                      |
| `detect_headings`    | bool | `true`  | Detects headings made manually with bold text, size, outline level, or numbering. Chunks then retain section context. |
| `max_heading_levels` | int  | `3`     | Limits heading levels inferred from font sizes.                                                                       |
| `relevel_numbered`   | bool | `true`  | Uses numbering depth for numbered headings. For example, `2.1` becomes a child of `2`.                                |
| `heading_break_join` | bool | `true`  | Replaces a line break within a heading with a space. The whole paragraph remains one heading.                         |
| `docx_comments`      | bool | `true`  | Writes review comments after their paragraph as `Comment by <author>: …`.                                             |

| What Docling alone does     | With `prepare_docx`                                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------------------------- |
| Tracked changes             | Accepts changes and flags `tracked_changes`.                                                             |
| Hidden text                 | Applies `hidden_content`.                                                                                |
| Content controls and fields | Writes selected values, checkboxes (`☑` / `☐`), and drop-down selections. Unfilled prompts remain empty. |
| Table of contents           | Removes it.                                                                                              |
| List numbers                | Preserves Word's displayed numbering, such as `5.2.1` and `(a)`.                                         |
| Footnotes and endnotes      | Adds `[^1]` markers and writes each note after its citing paragraph.                                     |
| Charts and embedded Excel   | Converts their data into tables.                                                                         |
| Merged cells                | Repeats vertically merged text per row and writes horizontally merged text once.                         |
| Hyperlinks                  | Preserves original addresses.                                                                            |

Word has no fixed pages. Chunk pages use saved Word page breaks or text length. Such chunks include `pages_estimated: true`.

##### PowerPoint (`.pptx` / `.ppt`)

| Parameter      | Type | Default | Description                                                                                                                                                                                                                                                                       |
| -------------- | ---- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prepare_pptx` | bool | `true`  | Reads slides as shown. It orders shapes top-to-bottom and left-to-right, reverses for Arabic slides, detects text-box titles, removes repeated footers and slide numbers, and converts charts to data tables. Repeated footer text is retained once in `document.running_header`. |
| `pptx_notes`   | bool | `true`  | Adds speaker notes after each slide as a `Notes:` paragraph.                                                                                                                                                                                                                      |

Fine-tune slide detection with `pptx_row_tolerance`, `pptx_title_band`, `pptx_title_size_ratio`, `pptx_footer_band`, and `pptx_footer_min_share`.

##### Excel (`.xlsx` / `.xlsm` / `.xls`)

| Parameter                 | Type  | Default | Description                                                                                                                                                                                                             |
| ------------------------- | ----- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prepare_xlsx`            | bool  | `true`  | Reads the workbook as Excel shows it. Each sheet becomes a heading and page, so chunks remain within a sheet. It applies number formats, computed formula values, table boundaries, header detection, and merged cells. |
| `xlsx_header_min_fill`    | float | `0.6`   | Treats the first all-text row as a header when it fills this share of table columns.                                                                                                                                    |
| `xlsx_merged_title_rows`  | bool  | `true`  | Writes title or letterhead rows merged across a table as text. It does not treat them as headers.                                                                                                                       |
| `xlsx_merged_header_once` | bool  | `true`  | Writes a header merged across columns once.                                                                                                                                                                             |
| `xlsx_totals_row_gap`     | int   | `1`     | Keeps a totals row with its table when it appears within this many empty rows. Set `-1` to disable.                                                                                                                     |

##### Images

| Parameter             | Type        | Default  | Description                                                                                                                       |
| --------------------- | ----------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `image_orientation`   | string      | `"auto"` | Turns sideways or upside-down photos and scans upright. Use `auto`, `exif`, or `off`; rotation is reported in `document.rotated`. |
| `image_tables`        | bool        | `true`   | Rebuilds ruled tables, such as invoice line items. It flattens photographed pages first.                                          |
| `image_reading_order` | bool        | `true`   | Orders content for reading, including columns and right-to-left text.                                                             |
| `image_script_ocr`    | bool        | `true`   | Adds lines in scripts Docling's default OCR cannot read, such as Arabic. It uses Tesseract with `ocr.lang`.                       |
| `image_badges`        | bool / dict | `true`   | Places small numbered circle or square badges before their text, for example `2. Move to storage`.                                |
| `image_stroke_glyphs` | bool        | `true`   | Removes diagram lines and specks misread as characters.                                                                           |

#### Text, e-mail, and XML

| Parameter                  | Type          | Default                | Description                                                                                                           |
| -------------------------- | ------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `text_encodings`           | list / string | `["cp1256", "cp1252"]` | Tries these code pages, in order, for non-UTF-8 text without a byte-order mark. Put `cp1252` first for Western files. |
| `eml_attachments`          | bool          | `true`                 | Converts e-mail attachments. Set `false` to list them only.                                                           |
| `eml_max_depth`            | int           | `3`                    | Limits conversion depth for attached e-mails.                                                                         |
| `eml_max_attachment_bytes` | int           | `26214400`             | Lists larger attachments without converting them.                                                                     |
| `eml_max_attachments`      | int           | `50`                   | Limits converted attachments per e-mail.                                                                              |
| `xml_signatures`           | bool          | `true`                 | Writes XML digital signatures as elements. Set `false` to omit them from content without changing the file.           |
| `xml_skip_binary`          | bool          | `false`                | Replaces clear base64 values with `[binary data skipped: N characters]`.                                              |

**E-mail.** The subject becomes the title, followed by From, To, Cc, and Date. Docling uses the plain-text body, then HTML when needed. Each attachment follows a heading with its file name, so chunk headings include the e-mail and file name. An `## Attachments` list records every attachment and outcome. Links and external references are never fetched.

**XML.** Any vocabulary becomes headings and `Tag: value` lines. Namespaces are removed and repeated elements are numbered, such as `InvoiceLine 1`. XML with declared entities is refused; Docling loads no DTD or external resource. For signature validation, use the original bytes from [Embedded Attachments](https://docs.rierino.com/data-science/genai-models/llm-helpers/document-parsing#embedded-attachments) with `mode: "extract"`.

**Markdown and text.** Every line is preserved. Lines containing `|` outside tables remain text.

#### Chunking

For `DoclingProcess`, configure `parameters.chunk`. For `ChunkerProcess`, put the same options directly under `parameters`.

| Parameter          | Type   | Default         | Description                                                                                                                                           |
| ------------------ | ------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`          | bool   | `false`         | Turns on chunking for `DoclingProcess`. `ChunkerProcess` ignores this option.                                                                         |
| `engine`           | string | `"markdown"`    | `markdown` uses the shared [#chunking](text-processing.md#chunking "mention") options and metadata. Use `docling` for Docling's own chunkers.         |
| `page_chars`       | int    | `3000`          | Sets characters per estimated page for the Markdown engine when inputs have no pages. This includes Word without saved breaks, text, e-mail, and XML. |
| `type`             | string | `"hybrid"`      | With `engine: "docling"`, selects `hybrid` or `hierarchical`. It has no effect with the default `markdown` engine.                                    |
| `max_tokens`       | int    | chunker default | Sets the maximum tokens per hybrid Docling chunk.                                                                                                     |
| `merge_peers`      | bool   | `true`          | Merges small neighbouring hybrid chunks below one heading.                                                                                            |
| `contextualize`    | bool   | `true`          | Prefixes Docling-engine chunks with their heading path.                                                                                               |
| `include_metadata` | bool   | `true`          | Returns `{text, metadata}` objects. Set `false` to return strings.                                                                                    |

The Markdown engine keeps tables whole or splits them by rows with repeated headers. It preserves real pages, languages, and heading paths. Image chunks include `ocr: true`; Office chunks include it only for picture OCR. Docling-engine metadata includes `index`, `headings`, `heading_path`, `pages`, `page_start`, `page_end`, and `char_count`.

#### ChunkerProcess

`ChunkerProcess` accepts the same source as `DoclingProcess`. It accepts the chunking options above, plus `asr_model`, `convert`, and the Word heading options. It returns `chunks` — `null` without a source or after a conversion failure — and `document` with `file_name`, `doc_id`, `file_hash`, and `title`.

#### Examples

PDF to Markdown from S3:

```json
{ "args": { "source": { "path": "docs/report.pdf", "connection": "s3" }, "parameters": { "format": "md" } } }
```

Word file with RAG chunks:

```json
{ "args": { "source": { "base64Data": "<base64>", "filename": "policy.docx" }, "parameters": { "chunk": { "enabled": true, "size_unit": "tokens", "chunk_size": 512 } } } }
```

E-mail with attachments and XML signatures omitted:

```json
{ "args": { "source": { "base64Data": "<base64>", "filename": "message.eml" }, "parameters": { "xml_signatures": false, "chunk": { "enabled": true } } } }
```

Large PDF, first 50 pages, without OCR:

```json
{ "args": { "source": { "path": "docs/big-report.pdf", "connection": "s3" }, "parameters": { "convert": { "page_range": [1, 50] }, "pipeline": { "do_ocr": false } } } }
```

`ChunkerProcess` with Docling's hybrid chunker:

```json
{ "args": { "source": { "base64Data": "<base64>", "filename": "report.pdf" }, "parameters": { "engine": "docling", "type": "hybrid", "max_tokens": 512 } } }
```

***

### BPMN Process Models

`POST /api/request/rierino_llm.bpmn/BPMNProcess`

Converts a BPMN 2.0 process model into Markdown for agents and retrieval indexes. It works with BPMN 2.0 exports from ARIS, Camunda, Signavio, and bpmn.io.

The output lists steps in flow order, including performers, data, exceptions, and explicit **Next** routing. Agents can answer questions such as “what happens after approval?” or “who does step 4?”. Enable chunking to create one chunk per step.

**PDF Extraction (OCR)** uses the same rendering for process diagrams found in PDFs. Diagrams from either source therefore have the same structure.

Every request uses the shared `{"args": {...}}` envelope. See [LLM helpers](https://docs.rierino.com/data-science/genai-models/llm-helpers) for `args`, `source`, and `connections`.

#### What the Markdown contains

| Part                | Content                                                                                                                                                                                                                                      |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Front matter (YAML) | Title, description, model properties such as ID, version, owner, and status. Also includes exporter, processes, counts, roles, systems, data objects, data stores, and triggers.                                                             |
| Overview            | Process description, owner pool, triggers from start events, outcomes from end events, and roles.                                                                                                                                            |
| Steps               | `S1`, `S2`, and later steps in flow order. Several processes use `P2.S3`; sub-process steps use `S4.1`. Each step includes type, performer, description, data, vendor attributes, notes, exceptions, timers, messages, and **Next** routing. |
| Next routing        | One target; `all in parallel`; `choose one` with `If <condition> → Sx` and `Otherwise`; `take every branch whose condition holds`; or `wait for whichever happens first`. Loops use `↩ (loops back)`.                                        |
| Flow diagram        | Optional Mermaid flowchart, with one subgraph per lane.                                                                                                                                                                                      |
| Interactions        | Message flows and signals between pools.                                                                                                                                                                                                     |

Example step:

```markdown
### S3. Amount above limit?

- **Type:** Decision (exclusive — exactly one path)
- **Performed by:** Buyer
- **Next — choose one:**
  - If Yes / `amount > 1000` → **S4** Approve
  - Otherwise (default) — No → **S5** Create PO
```

#### Source (`args.source`)

| Field                     | Description                                     |
| ------------------------- | ----------------------------------------------- |
| `base64Data`              | Base64 BPMN XML.                                |
| `path` + `connection`     | Remote `.bpmn` or `.xml` file.                  |
| `xml`                     | BPMN XML as a string.                           |
| `documentId` / `fileName` | Optional identifiers for the `document` output. |

#### Parameters (`args.parameters`)

| Parameter           | Type | Default                                                                   | Description                                                                                                                                                                                                                                     |
| ------------------- | ---- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mermaid`           | bool | `true`                                                                    | Adds a Mermaid flowchart for each process.                                                                                                                                                                                                      |
| `keep_ids`          | bool | `false`                                                                   | Shows each step's BPMN element ID for traceability.                                                                                                                                                                                             |
| `front_matter`      | bool | `true`                                                                    | Starts the output with YAML front matter.                                                                                                                                                                                                       |
| `reading_guide`     | bool | `true`                                                                    | Adds a short **How to read this** note under the title.                                                                                                                                                                                         |
| `system_attributes` | list | `["system", "systems", "application", "application system", "it system"]` | Values for these attribute names appear in `systems`.                                                                                                                                                                                           |
| `chunk`             | dict | `{}`                                                                      | Set `enabled: true` to chunk Markdown without front matter. Any [#chunking](text-processing.md#chunking "mention") option applies. Each step is a heading, so a step is one chunk by default. The heading path is process > sub-process > step. |
| `chunk_diagram`     | bool | `false`                                                                   | Includes the Mermaid diagram in chunks.                                                                                                                                                                                                         |

#### Output

| Field      | Description                                                                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `md`       | Rendered Markdown. `null` when no source is supplied or the file is not BPMN 2.0.                                                                                                                               |
| `document` | `file_name`, `doc_id`, `file_hash`, `title`, `description`, model properties, `processes`, `step_count`, `activity_count`, `decision_count`, `roles`, `systems`, `data_objects`, `data_stores`, and `triggers`. |
| `chunks`   | Returned only when `chunk.enabled` is true.                                                                                                                                                                     |

Example `document`:

```json
{ "file_name": "purchase.bpmn", "doc_id": "sha256-5562b506715f7256", "title": "Purchase Requisition", "version": "4.1", "process_owner": "Procurement Director", "exporter": "ARIS 10.0", "step_count": 12, "activity_count": 6, "decision_count": 1, "roles": ["Requester", "Buyer"], "systems": ["SAP ERP"], "triggers": ["Need identified (S1)"] }
```

#### Example request

```json
{ "args": { "source": { "connection": "local_fs", "path": "/models/purchase.bpmn" }, "parameters": { "mermaid": false, "keep_ids": true, "chunk": { "enabled": true, "chunk_size": 500, "size_unit": "tokens" } } } }
```

***

### Chunking

All helpers on this page chunk with `chunk: {"enabled": true, ...}`. Options, strategies and chunk metadata are documented in [Text Processing → Chunking](https://docs.rierino.com/data-science/genai-models/llm-helpers/text-processing#chunking). Docling can also use docling's own chunkers with `engine: "docling"` (see [Docling](document-parsing.md#docling)).

***

### Choosing an engine

| Your input                                           | Use                                                           |
| ---------------------------------------------------- | ------------------------------------------------------------- |
| Plain Excel data sheet                               | **Excel to Markdown**                                         |
| Report-style Excel workbook                          | **Docling**                                                   |
| PDF, digital or scanned                              | **PDF (OCR)**                                                 |
| Office files, images, HTML, text, e-mail, XML, audio | **Docling**                                                   |
| E-invoice PDF with embedded XML                      | **PDF (OCR)** with `attachments`, or **Embedded Attachments** |
| BPMN 2.0 model                                       | **BPMN Process Models**                                       |
| Any of the above, split for RAG                      | Add `chunk` to the chosen helper                              |
