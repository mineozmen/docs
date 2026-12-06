---
description: >-
  Rierino turns documents — PDFs, spreadsheets, Office files, images, HTML, and
  audio — into clean RAG content
---

# Document Parsing

Three engines are available, each tuned for a different input:

| Engine        | Best for                                | Output                                                  |
| ------------- | --------------------------------------- | ------------------------------------------------------- |
| **XLSX**      | Excel spreadsheets                      | One Markdown table per sheet                            |
| **PDF (OCR)** | PDFs — born-digital or scanned          | Markdown text, with table detection                     |
| **Docling**   | PDFs, Office files, images, HTML, audio | Markdown / HTML / JSON / text, plus layout-aware chunks |

{% hint style="info" %}
All engines accept the same two source styles: **`base64Data`** (inline base64-encoded file) or a **`path` + `connection`** pair (a remote file downloaded through a named connection). Every engine returns `null` content when no source is supplied.
{% endhint %}

***

### Shared source

Common to all three engines. Passed under `source` in the process config.

| Field                 | Description                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| `base64Data`          | Base64-encoded file content (with or without a `data:...;base64,` prefix)    |
| `path`                | Remote file path, downloaded via the named `connection`                      |
| `connection`          | Name of the connection to use when `path` is set                             |
| `filename` / `format` | Docling only — optional file-type hint for `base64Data` (defaults to `.pdf`) |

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

Extracts text from PDFs. It always tries **pdfplumber** first (fast, no model required); if the PDF is scanned, rotated, or yields too little text, it falls back to an OCR engine. Tables are detected and rendered as Markdown.

```
PDF input
   │
   ▼
pdfplumber ──── enough good text? ──► return markdown
   │
   │ no (scanned / rotated / low yield)
   ▼
OCR engine (tesseract | paddle | docling | auto | chain)
   │
   ▼
return text
```

#### Top-level parameters

Passed under `parameters`.

| Parameter            | Type   | Default       | Description                                                                               |
| -------------------- | ------ | ------------- | ----------------------------------------------------------------------------------------- |
| `ocr_engine`         | string | `"tesseract"` | OCR backend: `tesseract`, `paddle`, `docling`, `auto`, or a comma-separated engine chain. |
| `min_chars`          | int    | `100`         | Minimum characters pdfplumber must return before its output is accepted                   |
| `min_avg_word_len`   | float  | `3.0`         | Minimum average word length of pdfplumber output — catches rotated/garbled PDFs           |
| `ocr_page_min_chars` | int    | `50`          | Per-page threshold for engine chains and `auto`. Below it, the next engine is tried.      |
| `dpi_retry`          | int    | `300`         | High-resolution retry DPI for engine chains and `auto` (`0` disables it).                 |
| `extract`            | dict   | `{}`          | pdfplumber open options (e.g. `{"password": "secret"}`)                                   |
| `page`               | dict   | `{}`          | Page range and rendering options (see below)                                              |
| `ocr`                | dict   | `{}`          | Shared OCR options (see below)                                                            |
| `ocr_tesseract`      | dict   | `{}`          | Tesseract-specific overrides, merged on top of `ocr`                                      |
| `ocr_paddle`         | dict   | `{}`          | Paddle-specific overrides, merged on top of `ocr`                                         |
| `chunk`              | dict   | `{}`          | Optional post-extraction [#chunking](text-processing.md#chunking "mention")               |

**Engine choice**

| Value       | Description                                                                                              |
| ----------- | -------------------------------------------------------------------------------------------------------- |
| `tesseract` | CPU-only, fast, good for clean single-column text. Does not handle rotated pages                         |
| `paddle`    | Better for complex layouts, tables, and non-Latin scripts. Handles rotation. CPU (CNN) or GPU (VL model) |
| `docling`   | Preserves document structure and tables. Best for complex forms and layouts.                             |
| `auto`      | Per-page: Tesseract → Paddle → Paddle @ high DPI. Best quality, highest cost                             |
| chain       | Comma-separated engines, such as `tesseract,paddle,docling`, tried in order.                             |

**Page options (`parameters.page`)**

| Parameter           | Type | Default      | Description                                                          |
| ------------------- | ---- | ------------ | -------------------------------------------------------------------- |
| `first_page`        | int  | `null` (all) | First page to process, 1-indexed                                     |
| `last_page`         | int  | `null` (all) | Last page to process, inclusive                                      |
| `concatenate_pages` | bool | `true`       | Join all page outputs. When false, only the first page is returned   |
| `dpi`               | int  | `200`        | Render resolution for OCR. Higher = better quality, slower           |
| `extract_tables`    | bool | `true`       | pdfplumber only — detect and render tables as Markdown               |
| `char_threshold`    | int  | `10`         | pdfplumber only — minimum characters a page must have to be included |

**OCR options (`parameters.ocr`)**

The shared `lang` sets the document language and accepts either code style (`"eng"` or `"en"`); each engine normalises automatically. Supported languages include English, French, German, Spanish, Italian, Portuguese, Dutch, Russian, Turkish, Arabic, Chinese (Simplified/Traditional), Japanese, Korean, and Hindi.

Paddle's most useful overrides (`parameters.ocr_paddle`):

| Parameter                      | Type   | Default                       | Description                                                                 |
| ------------------------------ | ------ | ----------------------------- | --------------------------------------------------------------------------- |
| `device`                       | string | `"cpu"`                       | `cpu` or `gpu`. Determines the default backend                              |
| `use_vl_model`                 | bool   | `false` on CPU, `true` on GPU | `false` = standard PP-OCRv5 (CNN, fast on CPU); `true` = PaddleOCR-VL (GPU) |
| `use_doc_orientation_classify` | bool   | —                             | VL only — detect and correct page rotation                                  |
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

| Field    | Type          | Description                                                                                  |
| -------- | ------------- | -------------------------------------------------------------------------------------------- |
| `md`     | string / null | Extracted text. `null` if no source was provided; empty string if extraction yielded nothing |
| `chunks` | list          | Only when `chunk.enabled` is true (see Chunking)                                             |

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
| `scale`           | float  | `1`                              | Image scale sent to the model.                                      |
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

Both the PDF (OCR) engine and Docling can split their output into retrieval-friendly **chunks** for RAG. The chunker is structure-aware: it keeps Markdown tables intact, breaks at headers (attaching a heading breadcrumb to each chunk), and preserves real page numbers.

* For **PDF (OCR)**, chunking runs on the extracted Markdown — pass options under `parameters.chunk` with `enabled: true`.
* For **Docling**, chunking uses docling's layout-aware chunker over the structured document — pass options under `parameters.chunk` (DoclingProcess), or use **ChunkerProcess** to convert and chunk in one call.

#### Markdown chunk options (PDF/OCR)

| Parameter         | Type   | Default       | Description                                        |
| ----------------- | ------ | ------------- | -------------------------------------------------- |
| `enabled`         | bool   | `false`       | Master toggle                                      |
| `strategy`        | string | `"recursive"` | `recursive`, `markdown`, `fixed`, or `page`        |
| `chunk_size`      | int    | `1000`        | Target maximum size per chunk, in `size_unit`      |
| `size_unit`       | string | `"chars"`     | `chars`, `words`, or `tokens`                      |
| `chunk_overlap`   | int    | `150`         | Overlap between consecutive chunks                 |
| `respect_headers` | bool   | `true`        | Break at headers and attach the heading breadcrumb |
| `respect_tables`  | bool   | `true`        | Never split inside a Markdown table                |
| `respect_pages`   | bool   | `false`       | Never let a chunk span more than one page          |

#### Docling chunk options

| Parameter          | Type   | Default         | Description                                                                                        |
| ------------------ | ------ | --------------- | -------------------------------------------------------------------------------------------------- |
| `enabled`          | bool   | `false`         | DoclingProcess only — master toggle (ignored by ChunkerProcess)                                    |
| `type`             | string | `"hybrid"`      | `hybrid` (token-budgeted, merges undersized peers) or `hierarchical` (one chunk per document leaf) |
| `max_tokens`       | int    | chunker default | Hybrid only — target maximum tokens per chunk                                                      |
| `merge_peers`      | bool   | `true`          | Hybrid only — merge adjacent undersized chunks sharing a heading path                              |
| `contextualize`    | bool   | `true`          | Prefix each chunk with its heading breadcrumb                                                      |
| `include_metadata` | bool   | `true`          | Emit `{text, metadata}` objects; when false, emit bare strings                                     |

#### Chunk metadata

When metadata is included, each chunk is `{ "text": …, "metadata": {…} }` with fields such as `index` (position), `headings` / `heading_path` (breadcrumb), `pages` / `page_start` / `page_end` (real source pages), `char_count`, `token_count`, and `is_table`.

***

### Choosing an engine

| Your input                                               | Use                                   |
| -------------------------------------------------------- | ------------------------------------- |
| Excel spreadsheet                                        | **XLSX**                              |
| Born-digital or scanned PDF, need fast text/tables       | **PDF (OCR)**                         |
| Office docs, images, HTML, or audio                      | **Docling**                           |
| PDF where you want layout-aware, structure-native chunks | **Docling (ChunkerProcess)**          |
| Any of the above, then split for RAG                     | Add **chunking** to the chosen engine |
