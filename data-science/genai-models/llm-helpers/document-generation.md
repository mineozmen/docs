# Document Generation

### Render Documents from Templates

`POST /api/request/rierino_llm.render/RenderProcess`

Generate Word, PowerPoint, Excel, PDF, and HTML documents from a template and LLM-written content. The template provides layout and branding. The LLM provides one JSON object whose keys map to template slots.

Long text can contain Markdown. It renders as native headings, lists, tables, and links using the template's styles.

Every helper request uses `{"args": {...}}`. See [#calling-a-helper](./#calling-a-helper "mention") for the shared `args` and `connections` model.

Set `parameters.action` to one of these values:

* `render` — fill a template with data. This is the default.
* `inspect` — return template slots and a JSON Schema for structured LLM output.
* `design` — create a document, theme, or tagged template from a design specification.
* `design_schema` — return the design schema and LLM instructions.

### Content model

Use JSON for separate template slots. JSON Schema can enforce its shape. Use Markdown inside JSON for rich text that LLMs write well.

```json
{
  "title": "Q3 Procurement Review",
  "customer": { "name": "Ministry of Health" },
  "summary": "Spend was **8% below** plan, driven by:\n- tender savings\n- lower freight",
  "suppliers": [{ "name": "Alpha Medical", "spend": 120000, "status": "On track" }],
  "logo": "https://cdn.example.com/logo.png"
}
```

* Use plain values for titles, names, dates, and numbers.
* Use Markdown for long text. Mark its slot with `{{ summary | md }}`.
* Use lists of objects for repeated rows, sections, and slides.
* Use an HTTPS URL, data URI, or base64 data for images. Mark image slots with `{{ logo | image }}`.
* Pass `data` as an object or raw JSON text. Code fences are accepted. Use `markdown` as a shortcut for `data.body`.

### Template types

|            | Tagged template                                                     | Theme template                                                                          |
| ---------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Made by    | A template author who places tags                                   | Anyone using a styled document                                                          |
| Contains   | Jinja tags, such as `{{ title }}`, `{{ summary \| md }}`, and loops | No tags. It supplies styles, fonts, colours, headers, footers, logos, or master slides. |
| LLM output | Values for known slots. `inspect` returns the schema.               | Free-form `title`, `subtitle`, and Markdown `body`, or `slides` / `sheets`.             |
| Best for   | Fixed reports, invoices, letters, and KPI decks                     | Memos, proposals, decks, and workbooks with LLM-defined structure                       |

The renderer detects a theme when the body has no tags. Force the mode with `docx.mode`, `pptx.mode`, `xlsx.mode`, or `pdf.mode`.

#### Theme behaviour

* **Word:** Keeps styles, page setup, headers, and footers. It replaces the sample body. The first sample table styles generated tables.
* **PowerPoint:** Uses master slides and layouts. Provide `slides` with `layout`, `title`, `subtitle`, `body`, `image`, `chart`, `diagram`, and `notes`. A Markdown `body` creates one slide per heading.
* **Excel:** Uses the first sheet as a style sample for titles, headers, rows, totals, and notes. Provide `sheets` with `columns`, `rows`, `totals`, `chart`, and `notes`.
* **HTML/PDF:** Keeps the page `<head>`, including CSS, `@page` rules, and fonts. It replaces the body.

```json
{
  "sheets": [{
    "name": "Suppliers",
    "title": "Supplier spend",
    "subtitle": "Q3 2026",
    "columns": [
      { "name": "Supplier" },
      { "name": "On-time", "format": "percent" },
      { "name": "Spend", "format": "number" }
    ],
    "rows": [["Alpha", 0.97, 1250000], ["Beta", "86%", "980,000"]],
    "totals": [{ "column": "Spend", "function": "sum" }],
    "chart": { "type": "column", "title": "Spend", "category": "Supplier", "values": ["Spend"] }
  }]
}
```

Use `[TOC]` for a Word table of contents or linked PDF contents. Use `<!-- pagebreak -->` to start a new page.

### Tagged-template syntax

| Tag                                        | Use                                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `{{ name }}`, `{{ customer.name }}`        | Inserts a value in Word, PowerPoint text, tables, notes, SmartArt, Excel cells, or HTML.    |
| `{{ x \| md }}`                            | Renders Markdown. When alone in a paragraph or shape, it creates styled blocks.             |
| `{{ x \| image }}`, `{{ x \| image(40) }}` | Inserts a picture. The optional width is in millimetres.                                    |
| `{{ x \| chart }}`                         | In a PowerPoint chart's alt text, refills it with `{categories, series: [{name, values}]}`. |
| `{{ x \| diagram("process") }}`            | In a PowerPoint shape's alt text, replaces it with a diagram.                               |
| `{%p for x in items %}` … `{%p endfor %}`  | Repeats paragraphs in Word or PowerPoint.                                                   |
| `{%tr for r in rows %}` … `{%tr endfor %}` | Repeats table rows in Word, PowerPoint, or Excel.                                           |
| `{%slide for s in sections %}`             | Repeats a PowerPoint slide.                                                                 |
| `{%p if %}`, `{%tr if %}`, `{%slide if %}` | Conditionally renders paragraphs, rows, or slides.                                          |
| `{# path: description #}`                  | Describes a slot in the generated schema.                                                   |

Excel formulas, ranges, conditional formats, validations, and charts follow repeated rows. For example, `=SUM(C6:C6)` becomes `=SUM(C6:C14)`.

Slots without a value render empty and appear in `missing`. Set `strict: true` to fail instead. Templates run in a sandbox. Avoid list field names `items`, `keys`, and `values`.

### Design documents without a template

With `action: "design"`, the LLM writes a design specification. It defines `styles`, `page`, and `body` elements. The renderer creates native Word styles, Office theme colours, PowerPoint masters, and native charts.

`styles` defines palette, fonts, and named paragraph, table, and box styles. `page` defines size, margins, direction, and headers or footers. Use `{page}` and `{pages}` in headers or footers.

Document body elements include `heading`, `paragraph`, `markdown`, `list`, `quote`, `callout`, `columns`, `kpis`, `cards`, `table`, `chart`, `image`, `cover`, `toc`, `pagebreak`, `divider`, and `spacer`. Charts support `bar`, `column`, `stacked_bar`, `stacked_column`, `line`, `area`, `pie`, and `doughnut`.

Deck slides support `title`, `section`, `closing`, `content`, `two_column`, `cards`, `kpis`, `image_text`, `table`, `chart`, `diagram`, `quote`, and `blank`. Any slide can also use free `elements`: text, box, card, KPI, image, table, chart, diagram, built-in PowerPoint shapes, and lines.

Workbooks use `sheets`, table styles, and conditional formats. Supported conditional formats include highlight, data bar, and colour scale.

Set `design.output` to `document`, `theme`, or `template`. A `template` result is a tagged template that the renderer checks with `inspect`. Use `design.lock: true` with a template to preserve its theme colours, fonts, and styles.

```json
{
  "styles": {
    "palette": { "primary": "#0B5394", "accent": "#E69138" },
    "fonts": { "heading": "Georgia", "body": "Calibri" }
  },
  "page": { "size": "A4", "footer": { "right": "Page {page} of {pages}" } },
  "body": [
    { "type": "cover", "title": "Procurement Quarterly Review", "subtitle": "Q3 2026" },
    { "type": "heading", "level": 1, "text": "Executive summary" },
    { "type": "kpis", "items": [{ "label": "Total spend", "value": "SAR 4.1M", "delta": "+12%", "good": "down" }] },
    { "type": "table", "columns": [{ "name": "Supplier" }, { "name": "Spend", "format": "integer" }],
      "rows": [["Alpha", 1250000], ["Beta", 980000]], "totals": [{ "column": "Spend", "function": "sum" }] }
  ]
}
```

#### PowerPoint diagrams

Diagrams use native, editable shapes in design decks, theme decks, and tagged decks.

```json
{
  "type": "process",
  "style": "solid",
  "items": [{ "title": "Discover", "text": "Interview users", "label": "Week 1" }]
}
```

| Type        | Drawn as                            |
| ----------- | ----------------------------------- |
| `process`   | Left-to-right chevrons              |
| `timeline`  | Arrow axis with one marker per item |
| `cycle`     | Nodes on a ring                     |
| `funnel`    | Narrowing trapezoids                |
| `pyramid`   | Stacked levels                      |
| `steps`     | Rising staircase                    |
| `target`    | Concentric rings                    |
| `matrix`    | 2 × 2 quadrants                     |
| `hierarchy` | Top-down tree, up to four levels    |
| `venn`      | Two or three overlapping circles    |

Set `style` to `solid`, `gradient`, or `light`. Colours come from the theme. Text fits automatically.

#### Right-to-left content

Arabic and Hebrew content automatically switches Word lists, PDF layouts, charts, and diagrams to right-to-left. Charts place categories on the right. Chevrons point left.

Override this behaviour with `pdf.direction`, `pptx.chart_direction`, `pptx.diagram_direction`, or a chart or diagram's `direction`.

### Request

| Parameter     | Type             | Default | Description                                                                                                                                                                           |
| ------------- | ---------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `template`    | object           | —       | Provide `path` and `connection`, or `base64Data` and `filename` or `format`. It is optional because the renderer can use a built-in look. `.dotx`, `.potx`, and `.xltx` are accepted. |
| `data`        | object or string | —       | Provides slot values or a design specification. It accepts an object or JSON text.                                                                                                    |
| `markdown`    | string           | —       | A shortcut for `data.body`. Use it for Markdown-first content.                                                                                                                        |
| `output`      | object           | —       | Provide `path` and `connection` to write a file. Set `filename` or `base64: true` as needed. Without `path`, the response returns `base64Data`.                                       |
| `connections` | array            | —       | Defines the connections used by `template` and `output`. See [#calling-a-helper](./#calling-a-helper "mention") for the shared format.                                                |
| `parameters`  | object           | `{}`    | Configures rendering, inspection, or design. See the following table.                                                                                                                 |

### Parameters

| Parameter                                         | Type             | Default               | Description                                                                                              |
| ------------------------------------------------- | ---------------- | --------------------- | -------------------------------------------------------------------------------------------------------- |
| `action`                                          | string           | `render`              | Selects `render`, `inspect`, `design`, or `design_schema`.                                               |
| `format`                                          | string           | inferred              | Uses `output.path`, then template type, then `docx`. Supports `docx`, `pptx`, `xlsx`, `pdf`, and `html`. |
| `design.output`                                   | string           | `document`            | Returns a `document`, reusable `theme`, or tagged `template`.                                            |
| `design.lock`                                     | boolean          | `false`               | Keeps a supplied template's brand while designing on it.                                                 |
| `strict`                                          | boolean          | `false`               | Fails when a template slot has no value.                                                                 |
| `remote_images`                                   | boolean          | `true`                | Fetches images from HTTP or HTTPS URLs.                                                                  |
| `allow_private_hosts`                             | boolean          | `false`               | Allows image fetching from private or loopback addresses.                                                |
| `image_max_bytes` / `image_timeout`               | integer / number | `26214400` / `20`     | Limits fetched image size in bytes and fetch time in seconds.                                            |
| `docx.heading_offset`                             | integer          | `0`                   | Shifts Markdown heading levels.                                                                          |
| `docx.table_style`                                | string           | `Table Grid`          | Sets the style for Markdown tables. Use `sample` to copy the template's first table.                     |
| `docx.toc_levels`                                 | string           | `1-3`                 | Selects heading levels for `[TOC]`.                                                                      |
| `docx.theme_content`                              | string           | `replace`             | In theme mode, `replace` or `append` the sample body.                                                    |
| `pptx.table_style`                                | string           | `sample`              | Uses `sample`, `default`, or a table-style GUID.                                                         |
| `pptx.split_heading_level`                        | integer          | `2`                   | Without `slides`, headings through this level start a new slide.                                         |
| `pptx.append_slides`                              | boolean          | `false`               | Adds layout-built slides after the template's slides.                                                    |
| `pptx.chart_font_size`                            | number           | `12`                  | Sets chart text size.                                                                                    |
| `xlsx.theme_sheet`                                | string           | first sheet           | Selects the sheet holding the style sample.                                                              |
| `xlsx.currency_format`                            | string           | `#,##0.00`            | Sets the format for `currency` columns.                                                                  |
| `xlsx.freeze_header` / `xlsx.autofilter`          | boolean          | `true`                | Freezes the header and enables autofilter.                                                               |
| `pdf.engine`                                      | string           | `auto`                | Uses `office` for LibreOffice or `html` for WeasyPrint. Office is the default for Office templates.      |
| `pdf.page_size` / `pdf.css` / `pdf.font_family`   | string           | `A4` / — / Noto fonts | Controls the built-in PDF layout.                                                                        |
| `docx.mode`, `pptx.mode`, `xlsx.mode`, `pdf.mode` | string           | `auto`                | Forces `auto`, `template`, or `theme` mode.                                                              |

Additional fine-tuning keys include `docx.list_style`, `docx.code_font`, `pptx.slides_key`, `pptx.remove_empty_placeholders`, `xlsx.total_label`, `xlsx.coerce_numbers`, `xlsx.header_fill`, and `pdf.timeout`.

### Response

| Action          | Response                                                                                                                                                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `render`        | `format`, `filename`, `size`, `path` or `base64Data`, `missing`, and `warnings`.                                                                                                                                             |
| `inspect`       | `format`, `mode`, `slots`, and `schema`. Each slot has `path`, `kind`, and optional `description`. `kind` is `text`, `md`, `image`, `chart`, `diagram`, or `array`. The schema requires every slot and supports strict mode. |
| `design`        | The `render` response, plus `inspect` output for `theme` and `template` results.                                                                                                                                             |
| `design_schema` | `format`, `output`, `schema`, and `instructions`. `instructions` is a system prompt for the LLM.                                                                                                                             |

### Typical LLM flow

#### With a template

1. Run `inspect` once and store its `schema`.
2. Give the schema to the LLM as its structured-output or tool schema.
3. Run `render` with the LLM JSON as `data`.
4. Check `missing` and `warnings`.

#### With design

1. Run `design_schema` once per format.
2. Use `instructions` as the LLM system prompt. Add brand or tone rules. Use `schema` as its output schema.
3. Run `design` with the specification as `data`. Add a template and `design.lock` to preserve a brand.
4. Set `design.output` to `template` when you need a reusable tagged template.

### Examples

Render a Word template to PDF:

```json
{
  "args": {
    "connections": [{ "name": "local_fs", "type": "fs" }],
    "template": { "path": "templates/report.docx", "connection": "local_fs" },
    "data": {
      "title": "Q3 Procurement Review",
      "summary": "Spend was **8% below** plan",
      "suppliers": [{ "name": "Alpha", "spend": 120000 }]
    },
    "output": { "path": "out/q3-review.pdf", "connection": "local_fs" },
    "parameters": { "format": "pdf" }
  }
}
```

Inspect a template:

```json
{ "args": { "connections": [{ "name": "local_fs", "type": "fs" }], "template": { "path": "templates/report.docx", "connection": "local_fs" }, "parameters": { "action": "inspect" } } }
```

Get design instructions and schema for a deck:

```json
{ "args": { "parameters": { "action": "design_schema", "format": "pptx", "design": { "output": "document" } } } }
```

### Requirements

PDF output requires LibreOffice for the `office` engine or Pango for the `html` engine. The Rierino Docker image includes both engines and Arabic-capable fonts.
