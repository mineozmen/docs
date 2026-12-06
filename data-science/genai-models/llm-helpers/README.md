---
description: >-
  Rierino includes several Python helpers for fine-tuning and complementing
  GenAI models
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# LLM Helpers

Rierino includes Python helpers that prepare content for GenAI models. They extract and chunk documents, find website documents, remove personal data, check messages, generate branded documents, and fine-tune models. They run locally, and most make no LLM calls.

### How helpers are run

* As stand-alone **Jobs** for long-running work, such as model training or large document batches.
* Through the **Python-Java bridge**, as steps inside saga flows.
* As **API endpoints** on the Python API runner.

### Calling a helper

Every helper uses the same request format:

```
POST https://{host}/api/request/rierino_llm.<module>/<ProcessClass>
Content-Type: application/json

{ "args": { ... } }
```

Common keys inside `args` are listed below. Each helper page identifies the keys it uses.

| Key                 | Description                                                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `parameters`        | The helper's options.                                                                                                                                                                     |
| `source`            | The input. Files use `base64Data`, with or without a `data:...;base64,` prefix, or `path` and `connection`.                                                                               |
| `connections`       | Named data connections that `source.connection`, `target.connection`, and similar fields reference: `{ "name", "type" }` with backend-specific keys. Types include `fs`, `s3`, and `ftp`. |
| `target` / `output` | Where Masking, Discover, or Render writes a file, using `path` and `connection`.                                                                                                          |
| `lists`             | Custom entity lists for Anonymizer and Masking.                                                                                                                                           |

A helper given no input returns its output fields as `null`.

### Helper catalog

| Helper             | Endpoint (`/api/request/...`)                | What it does                                                                                                           | Page                                                                                                 |
| ------------------ | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| OCR                | `rierino_llm.ocr/OCRProcess`                 | PDF → Markdown: text layer first, OCR for scanned pages; tables, headings, charts, diagrams, QR codes; optional chunks | [#pdf-ocr](document-parsing.md#pdf-ocr "mention")                                                    |
| Docling            | `rierino_llm.docling/DoclingProcess`         | Office files, images, HTML, text, e-mail, XML, audio → Markdown/HTML/JSON/text; optional chunks                        | [#docling](document-parsing.md#docling "mention")                                                    |
| Docling Chunker    | `rierino_llm.docling/ChunkerProcess`         | Any docling input straight to chunks                                                                                   | [#docling](document-parsing.md#docling "mention")                                                    |
| XLSX               | `rierino_llm.xlsx/XLSXProcess`               | Excel sheets → Markdown tables                                                                                         | [#excel-to-markdown](document-parsing.md#excel-to-markdown "mention")                                |
| Attachments        | `rierino_llm.attachments/AttachmentProcess`  | List, extract, or convert files embedded in a PDF, such as an e-invoice's signed XML                                   | [#embedded-attachments](document-parsing.md#embedded-attachments "mention")                          |
| BPMN               | `rierino_llm.bpmn/BPMNProcess`               | BPMN 2.0 process models → step-by-step Markdown                                                                        | [#bpmn-process-models](document-parsing.md#bpmn-process-models "mention")                            |
| Chunk              | `rierino_llm.chunk/ChunkProcess`             | Split text or Markdown into retrieval chunks                                                                           | [#chunking](text-processing.md#chunking "mention")                                                   |
| Language Detection | `rierino_llm.langdetect/LangDetectProcess`   | Language of a document, its pages, and chunks                                                                          | [#language-detection](text-processing.md#language-detection "mention")                               |
| Summarize          | `rierino_llm.summarize/SummarizeProcess`     | Extractive summary with no LLM                                                                                         | [#extractive-summary](text-processing.md#extractive-summary "mention")                               |
| Categorize         | `rierino_llm.categorize/CategorizeProcess`   | Domain and tag labels from embeddings with no LLM                                                                      | [#categorization](text-processing.md#categorization "mention")                                       |
| Crawl              | `rierino_llm.crawler/CrawlProcess`           | One URL → Markdown, with JavaScript rendering                                                                          | [#crawl-a-page](web-content.md#crawl-a-page "mention")                                               |
| Discover           | `rierino_llm.crawler/DiscoverProcess`        | Find and download new or changed documents and pages on websites                                                       | [#discover-new-and-changed-documents](web-content.md#discover-new-and-changed-documents "mention")   |
| Anonymizer         | `rierino_llm.anonymizer/AnonymizerProcess`   | Replace PII in text with reversible placeholders                                                                       | [#pii-anonymization](privacy-and-safety.md#pii-anonymization "mention")                              |
| Deanonymizer       | `rierino_llm.anonymizer/DeanonymizerProcess` | Put the original values back                                                                                           | [#pii-anonymization](privacy-and-safety.md#pii-anonymization "mention")                              |
| Masking            | `rierino_llm.masking/MaskingProcess`         | Redact sensitive text in PDFs and images                                                                               | [#document-masking](privacy-and-safety.md#document-masking "mention")                                |
| Guardrails         | `rierino_llm.guardrails/GuardrailsProcess`   | Accept, modify, or reject a user, assistant, or tool message using LLM-as-judge                                        | [#guardrails](privacy-and-safety.md#guardrails "mention")                                            |
| Render             | `rierino_llm.render/RenderProcess`           | Generate docx, pptx, xlsx, PDF, or HTML from templates and LLM-written JSON                                            | [#render-documents-from-templates](document-generation.md#render-documents-from-templates "mention") |
| Tuner              | `rierino_llm.tuner/TuneProcess`              | Multi-step post-training: CPT, SFT, DPO, KTO, PPO, GRPO, and Reward                                                    | [#llm-post-training-tuner](model-training.md#llm-post-training-tuner "mention")                      |

### Typical pipelines

#### Building a knowledge base (RAG ingestion)

1. Discover finds new or changed website documents. It saves them to a connection folder.
2. OCR handles PDFs. Docling handles other formats. Both can convert and chunk files with `chunk.enabled: true`.
3. Language Detection tags chunks with their language.
4. Your embedding step embeds the chunks.
5. Categorize assigns domains and tags. Summarize adds a short listing or fallback summary.

#### Calling an LLM with private data

1. Guardrails checks the user message.
2. Anonymizer replaces personal data with placeholders.
3. The LLM answers.
4. Deanonymizer restores the original values.
5. Guardrails checks the answer. Render can create a branded document.

### Installation

The helpers ship in the `rierino_llm` Python package. Each helper has an optional dependency group, so a runner installs only what it uses.

| Extra        | Helpers                                                                                |
| ------------ | -------------------------------------------------------------------------------------- |
| `ocr`        | OCR. Also needs the Tesseract binary and language data.                                |
| `docling`    | Docling and Docling Chunker. Legacy `.doc`, `.ppt`, and `.xls` files need LibreOffice. |
| `xlsx`       | XLSX                                                                                   |
| `chunk`      | Chunk token counting                                                                   |
| `langdetect` | Language Detection                                                                     |
| `summarize`  | Summarize                                                                              |
| `categorize` | Categorize. `fastembed` is needed only when the helper embeds labels.                  |
| `crawl`      | Crawl                                                                                  |
| `discover`   | Discover. Rendered pages need Chromium through Playwright.                             |
| `anonymizer` | Anonymizer and Deanonymizer. Also needs a spaCy model.                                 |
| `masking`    | Masking. Includes OCR and anonymizer dependencies.                                     |
| `guardrails` | Guardrails                                                                             |
| `render`     | Render. PDF output needs LibreOffice or Pango.                                         |
| `tuner`      | Tuner                                                                                  |
| `all`        | Everything                                                                             |
