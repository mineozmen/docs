# Text Processing

Use these helpers to prepare and classify text.

### Chunking

`POST /api/request/rierino_llm.chunk/ChunkProcess`

Splits text or Markdown into retrieval-friendly chunks for RAG. The same chunker runs in [#pdf-ocr](document-parsing.md#pdf-ocr "mention"), [#docling](document-parsing.md#docling "mention"), and [#bpmn-process-models](document-parsing.md#bpmn-process-models "mention") through their `chunk` option. Use ChunkProcess when you already have text.

For request conventions, including `args`, `source`, and `connections`, see [.](./ "mention").

The chunker:

* Starts chunks at section headings and records their heading paths.
* Keeps tables intact, or splits large tables between rows with repeated headers.
* Keeps page numbers, source types, and languages in separate chunks.
* Adds a document and section context line to each chunk.
* Attaches cited footnotes and supports character, word, or token sizing.

#### Source (`args.source`)

| Field                 | Description                                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text` / `md`         | Text or Markdown to chunk, numbered from `start_page`. Use `page_delimiter` to split the value into pages first.                                        |
| `pages`               | Pre-paginated strings, `[page, text]` pairs, or `{page, text}` objects. Page numbers are retained. Objects can also contain `ocr` and `ocr_confidence`. |
| `document`            | `{doc_id, file_name, file_hash}` copied to chunk metadata. `documentId` and `fileName` are also accepted.                                               |
| `base64Data`          | Base64-encoded UTF-8 text.                                                                                                                              |
| `path` + `connection` | A remote text or Markdown file.                                                                                                                         |
| `start_page`          | First page number. Defaults to `1`.                                                                                                                     |
| `page_delimiter`      | String that separates pages in `text`.                                                                                                                  |

#### Parameters

Pass these in `args.parameters`. In other helpers, pass them under `parameters.chunk`.

##### Size and strategy

| Parameter          | Type   | Default                         | Description                                                                                                                  |
| ------------------ | ------ | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `enabled`          | bool   | `false`                         | Applies only to the `chunk` option of other helpers. ChunkProcess always chunks.                                             |
| `strategy`         | string | `"recursive"`                   | Use `recursive`, `markdown`, `fixed`, `page`, `grouped`, or `hierarchical`. See [Strategies](text-processing.md#strategies). |
| `chunk_size`       | int    | `1000`                          | Target maximum size in `size_unit`.                                                                                          |
| `size_unit`        | string | `"chars"`                       | Use `chars`, `words`, or `tokens`.                                                                                           |
| `token_encoding`   | string | `"cl100k_base"`                 | tiktoken encoding used when counting tokens.                                                                                 |
| `chunk_overlap`    | int    | `150`                           | Overlap between consecutive chunks in one section. It never carries table rows or crosses headings.                          |
| `min_chunk_size`   | int    | `100`                           | A smaller chunk merges into the previous chunk in its section.                                                               |
| `separators`       | list   | `["\n\n", "\n", ". ", " ", ""]` | Split order for `recursive`.                                                                                                 |
| `keep_separator`   | bool   | `true`                          | Keeps each separator with its text.                                                                                          |
| `strip_whitespace` | bool   | `true`                          | Trims each chunk.                                                                                                            |

##### Boundaries

| Parameter            | Type  | Default | Description                                                                                                              |
| -------------------- | ----- | ------- | ------------------------------------------------------------------------------------------------------------------------ |
| `respect_headers`    | bool  | `true`  | Breaks at headings and records the heading path.                                                                         |
| `header_split_level` | int   | `6`     | Forces a new chunk at headings of this level or higher. The default splits at every heading; `0` disables this behavior. |
| `respect_tables`     | bool  | `true`  | Keeps tables whole. Large tables split between rows with the header repeated.                                            |
| `respect_pages`      | bool  | `false` | Prevents chunks from spanning pages.                                                                                     |
| `split_on_source`    | bool  | `true`  | Starts a new chunk where scanned and digital pages meet.                                                                 |
| `split_on_language`  | bool  | `true`  | Starts a new chunk when the script or language changes. Bilingual text does not split.                                   |
| `bilingual_share`    | float | `0.33`  | Minimum share of a second script that marks a block bilingual.                                                           |
| `join_page_breaks`   | bool  | `true`  | Keeps a sentence that continues on the next page in one paragraph.                                                       |

##### Context and clean-up

| Parameter                  | Type   | Default | Description                                                                                                                 |
| -------------------------- | ------ | ------- | --------------------------------------------------------------------------------------------------------------------------- |
| `heading_context`          | bool   | `true`  | Starts each chunk with its heading path, preceded by the document title.                                                    |
| `table_context`            | bool   | `true`  | Adds the same context to table chunks and includes the table caption. Later table parts add `(continued)`.                  |
| `attach_footnotes`         | bool   | `true`  | Appends footnote definitions, such as `[^1]: …`, to chunks that cite them.                                                  |
| `split_repeated_footnotes` | bool   | `true`  | Gives reused labels with different page-local text distinct labels, such as `*` and `*-2`.                                  |
| `dedupe_chunks`            | bool   | `true`  | Indexes a word-for-word repeat of 80 or more characters once. The first chunk lists the other pages in `repeated_on_pages`. |
| `min_content_chars`        | int    | `12`    | Merges or drops chunks below this real-content length, such as stray labels. Set `0` to disable it.                         |
| `empty_heading_rehome`     | bool   | `true`  | Attaches headings without content to a neighbouring chunk. No heading is lost.                                              |
| `merge_leading_preamble`   | bool   | `true`  | Joins a small pre-heading first chunk to the next chunk.                                                                    |
| `default_language`         | string | `"en"`  | Language code reported for Latin-script text.                                                                               |
| `include_metadata`         | bool   | `true`  | Returns `{text, metadata}` objects. Set `false` to return plain strings.                                                    |
| `metadata_fields`          | list   | all     | Restricts returned metadata to these keys.                                                                                  |

For `grouped`, `group_siblings` defaults to `true` and packs adjacent small section parts. `split_oversized_leaves` defaults to `false`; set it to `true` to split a heading-free section larger than `chunk_size`.

#### Strategies

| Value          | Description                                                                                                                                                                                                                                                                                                                      |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `recursive`    | Structure-aware splitting from paragraph through word, packed to `chunk_size`. **Recommended.**                                                                                                                                                                                                                                  |
| `markdown`     | Splits on structure only. `chunk_size` is a soft cap.                                                                                                                                                                                                                                                                            |
| `fixed`        | Uses size and overlap only. It ignores structure; page fields are empty unless `respect_pages` is enabled.                                                                                                                                                                                                                       |
| `page`         | Creates one chunk per page, then splits oversized pages.                                                                                                                                                                                                                                                                         |
| `grouped`      | Keeps fitting sections whole. Larger sections split into their introduction and subsections, recursively; small neighbours are packed together. It has no overlap and never cuts at page or language boundaries. Adds `heading_level` and `section_complete`. Set `split_oversized_leaves: true` for documents without headings. |
| `hierarchical` | Returns a section tree. Section nodes have `type: "section"`, `heading_level`, `heading`, `heading_path`, pages, and `children`; content nodes use `text`, `table`, `figure`, or `form`.                                                                                                                                         |

With `strategy: "grouped"` and `chunk_size: 1000`:

```
1 Scope (3200)                     chunks:
├─ intro (300)                     [1 intro + 1.1]       700
├─ 1.1 (400)                       [1.2 intro + 1.2.1]   800
├─ 1.2 (2100)                      [1.2.2]              1300  (kept whole)
│  ├─ intro (100)                  [1.3]                 400
│  ├─ 1.2.1 (700)                  [2 Terms]             600
│  └─ 1.2.2 (1300)
└─ 1.3 (400)
2 Terms (600)
```

#### Chunk context line

```
ACME Procurement Manual > 1. Procurement Principles

### 1.7 Records

All tender files, including unsuccessful bids, are retained for ten years ...
```

#### Output

| Field    | Description                                                                                                                                                                    |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `chunks` | `{text, metadata}` objects, or strings when metadata is disabled. With `hierarchical`, returns top-level section and content nodes. Returns `null` when no source is supplied. |

#### Chunk metadata

| Field                                                       | Description                                                                                                                                      |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `index`                                                     | Zero-based chunk position.                                                                                                                       |
| `doc_id`, `file_name`, `file_hash`                          | Source-document identifiers.                                                                                                                     |
| `doc_title`, `doc_subtitle`, `doc_edition`, `doc_documents` | Document title, cover subtitle, stated edition, and titles of documents bound together. OCR and Docling provide these values.                    |
| `page_start`, `page_end`, `pages`                           | Real one-based page range and page list.                                                                                                         |
| `printed_pages`                                             | Printed page numbers when they differ from document pages or come from spreads.                                                                  |
| `pages_estimated`                                           | `true` when page numbers are estimated, such as for Word or text sources.                                                                        |
| `repeated_on_pages`                                         | Pages containing the same text again when `dedupe_chunks` is enabled.                                                                            |
| `headings`, `heading_path`, `heading_paths`                 | Heading breadcrumb list, its `>`-joined form, and every section path represented in the chunk.                                                   |
| `heading_level`, `section_complete`                         | Grouped-strategy fields.                                                                                                                         |
| `char_count`, `token_count`                                 | Chunk size. `token_count` requires tiktoken.                                                                                                     |
| `language`, `languages`                                     | Main language and all languages detected from scripts. Values include `ar`, `he`, `ru`, `el`, `zh`, `ja`, `ko`, or `default_language` for Latin. |
| `element_type`, `element_types`                             | `text`, `table`, `form`, `figure`, or `mixed`.                                                                                                   |
| `ocr`, `ocr_confidence`                                     | Whether the source used OCR and its mean confidence from `0` to `1`.                                                                             |
| `is_table`, `table_id`, `table_ids`, `table_part`           | Table flags and identifiers. Split table parts share `table_id` and use `table_part`, such as `"2/3"`.                                           |
| `footnotes`                                                 | Labels of footnotes appended to the chunk.                                                                                                       |

For precise detection across 176 languages, run [Language Detection](text-processing.md#language-detection) on the chunks.

#### Examples

Markdown string, token-sized:

```json
{
  "args": {
    "source": { "text": "# Title\n\nSome long markdown ..." },
    "parameters": {
      "strategy": "recursive",
      "size_unit": "tokens",
      "chunk_size": 512,
      "chunk_overlap": 64
    }
  }
}
```

Pages with real page numbers:

```json
{
  "args": {
    "source": {
      "pages": [
        { "page": 12, "text": "Content of page 12 ..." },
        { "page": 13, "text": "Content of page 13 ..." }
      ]
    },
    "parameters": { "chunk_size": 800, "respect_pages": true }
  }
}
```

Whole sections:

```json
{
  "args": {
    "source": {
      "md": "<markdown>",
      "document": { "doc_id": "D1", "file_name": "manual.pdf" }
    },
    "parameters": {
      "strategy": "grouped",
      "size_unit": "tokens",
      "chunk_size": 800,
      "split_oversized_leaves": true
    }
  }
}
```

### Language Detection

`POST /api/request/rierino_llm.langdetect/LangDetectProcess`

Detects a document's language with fastText across 176 languages. It can also detect each page and tag each chunk. Short or uncertain pages and chunks inherit the document language. Their score is `null`, which distinguishes inherited values from detected ones.

For `args`, `source`, and `connections`, see [.](./ "mention").

#### Source (`args.source`)

| Field                 | Description                                                                            |
| --------------------- | -------------------------------------------------------------------------------------- |
| `text` / `md`         | Text or Markdown to detect. Use `start_page` and `page_delimiter` as with Chunking.    |
| `pages`               | Pre-paginated content to detect by page.                                               |
| `base64Data`          | Base64-encoded UTF-8 text.                                                             |
| `path` + `connection` | A remote text or Markdown file.                                                        |
| `chunks`              | Chunks to tag. Without text, the document language is detected from their joined text. |

#### Parameters

| Parameter      | Type   | Default                             | Description                                                                                             |
| -------------- | ------ | ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `sample_chars` | int    | `5000`                              | Maximum characters sampled per text.                                                                    |
| `min_chars`    | int    | `200`                               | Pages and chunks below this length inherit the document language.                                       |
| `min_score`    | float  | `0.5`                               | Lower document scores are unknown. Lower page and chunk scores inherit the document language.           |
| `top_k`        | int    | `1`                                 | Number of candidate languages returned for the document.                                                |
| `per_page`     | bool   | `false`                             | Returns a language result for every page.                                                               |
| `model`        | string | library default                     | Use `lite` for the bundled offline model, `full` for higher accuracy, or `auto` to fall back to `lite`. |
| `cache_dir`    | string | `FTLANG_CACHE` environment variable | Directory for the downloaded full model. Use a mounted volume on Kubernetes.                            |

#### Output

| Field        | Description                                                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `language`   | ISO 639-1 code, such as `it`, or `null` below `min_score` or without input. Some codes are regional, including `arz` and `pt-br`. |
| `score`      | Detection confidence.                                                                                                             |
| `candidates` | Present when `top_k` exceeds `1`: `[{lang, score}]`.                                                                              |
| `pages`      | Present with `per_page`: `[{page, language, score}]`.                                                                             |
| `chunks`     | Input chunks with `metadata.language` and `metadata.language_score` added.                                                        |

#### Example

```json
{
  "args": {
    "parameters": { "min_chars": 150 },
    "source": {
      "chunks": [
        { "text": "Il presente documento descrive il servizio.", "metadata": { "index": 0 } },
        { "text": "Tabella 1", "metadata": { "index": 1 } }
      ]
    }
  }
}
```

This returns `language: "it"`. The second chunk inherits `it` and has `language_score: null`. Pass this chunk metadata to [Extractive Summary](text-processing.md#extractive-summary) to select the matching language processing.

{% hint style="info" %}
The document language uses the first `sample_chars` characters. Use `per_page` or chunk tagging for mixed-language documents.
{% endhint %}

### Extractive Summary

`POST /api/request/rierino_llm.summarize/SummarizeProcess`

Selects representative sentences word for word in milliseconds, without token cost or LLM calls. It cleans Markdown, tables, and code, removes overlap and repeated sentences, then uses two stages for long documents. Pass selected sentences to a small LLM when fluent prose is needed.

For `args`, `source`, and `connections`, see [.](./ "mention").

#### Source (`args.source`)

| Field                 | Description                                                        |
| --------------------- | ------------------------------------------------------------------ |
| `text` / `md`         | Text or Markdown to summarize.                                     |
| `pages`               | Pre-paginated content.                                             |
| `base64Data`          | Base64-encoded UTF-8 text.                                         |
| `path` + `connection` | A remote text or Markdown file.                                    |
| `page_delimiter`      | String that separates pages in `text`.                             |
| `chunks`              | Preferred input when present. Table chunks are skipped by default. |
| `language`            | Language supplied by the source.                                   |

#### Parameters

| Parameter                                         | Type   | Default                          | Description                                                                                                   |
| ------------------------------------------------- | ------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `algorithm`                                       | string | `"lexrank"`                      | Use `lexrank` for most documents, `textrank`, `lsa` for distinct themes, or `luhn` for the fastest result.    |
| `sentence_count`                                  | int    | `5`                              | Number of sentences in the summary.                                                                           |
| `ratio`                                           | float  | —                                | Summary share of input sentences. Overrides `sentence_count`.                                                 |
| `min_sentence_count` / `max_sentence_count`       | int    | `1` / `30`                       | Lower and upper bounds when using `ratio`.                                                                    |
| `language`                                        | string | —                                | ISO 639-1 code. The helper uses `source.language`, then chunk metadata, then `en`.                            |
| `clean_markdown`                                  | bool   | `true`                           | Removes Markdown, tables, and code before scoring.                                                            |
| `skip_tables`                                     | bool   | `true`                           | Excludes table chunks.                                                                                        |
| `min_sentence_words`                              | int    | `4`                              | Ignores shorter sentences and unpunctuated lines, such as page numbers.                                       |
| `dedupe`                                          | bool   | `true`                           | Removes chunk overlap and repeated sentences.                                                                 |
| `max_input_sentences`                             | int    | `1000`                           | Enables two-stage summarization above this count.                                                             |
| `stage_window_sentences` / `stage_sentence_count` | int    | `50` / `3`                       | First-stage window size and sentences retained per window.                                                    |
| `nltk_data`                                       | string | `NLTK_DATA` environment variable | Folder for tokenizer data. Use a mounted volume.                                                              |
| `nltk_download`                                   | bool   | `true`                           | Downloads missing tokenizer data on first use. Set `false` for offline clusters after installing `punkt_tab`. |

#### Language support

| Support        | Languages                                                                    |
| -------------- | ---------------------------------------------------------------------------- |
| Full           | `en`, `it`, `de`, `fr`, `es`, `pt`, `cs`, `sk`, `pl`, `el`, `sv`, `uk`, `ar` |
| No stop words  | `nl`, `ru`, `da`, `fi`, `no`                                                 |
| Tokenizer only | `tr`, `sl`, `et`                                                             |
| Fallback       | Other languages use English processing with `language_supported: false`.     |

Arabic uses a dedicated tokenizer that preserves decimals and diacritics.

#### Output

| Field                  | Description                                                                   |
| ---------------------- | ----------------------------------------------------------------------------- |
| `summary`              | Selected sentences joined in document order. Returns `null` without a source. |
| `sentences`            | The selected sentences.                                                       |
| `language`             | Language used for processing.                                                 |
| `language_supported`   | `false` when the helper falls back to English processing.                     |
| `input_sentence_count` | Sentences considered after clean-up.                                          |
| `two_stage`            | Whether two-stage summarization ran.                                          |

#### Example

```json
{
  "args": {
    "parameters": { "ratio": 0.05, "max_sentence_count": 15 },
    "source": {
      "chunks": [
        { "text": "Il contratto definisce obblighi e scadenze.", "metadata": { "index": 0, "language": "it" } }
      ]
    }
  }
}
```

### Categorization

`POST /api/request/rierino_llm.categorize/CategorizeProcess`

Assigns business domains, tags, or other facets through embedding similarity. It needs no LLM calls or training data. Describe each label, then the helper selects the closest labels. Updating domains or tags only changes configuration.

For `args`, `source`, and `connections`, see [.](./ "mention").

{% hint style="warning" %}
**Label and chunk embeddings must use the same embedding model.** Store label embeddings in the taxonomy, or set `embedding_model` to the model that produced the chunk embeddings.
{% endhint %}

#### Source (`args.source`)

| Field       | Description                                                                                               |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| `chunks`    | Chunks with an `embedding` array. Chunks without one are ignored, and used chunks are weighted by length. |
| `embedding` | A single document embedding. Used when chunks are absent.                                                 |

#### Parameters

| Parameter                      | Type   | Default                                     | Description                                                                         |
| ------------------------------ | ------ | ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `taxonomy`                     | dict   | —                                           | Facet name mapped to its facet configuration.                                       |
| `taxonomy_path` + `connection` | string | —                                           | Loads taxonomy JSON from a remote file.                                             |
| `embedding_model`              | string | —                                           | fastembed model for labels lacking an `embedding`. It must match the chunks' model. |
| `embedding_cache`              | string | `FASTEMBED_CACHE_PATH` environment variable | fastembed model directory. Use a mounted volume.                                    |
| `label_prefix`                 | string | `""`                                        | Prefix for label text, such as `"passage: "` for e5 models.                         |
| `score_count`                  | int    | `5`                                         | Maximum label scores returned per facet.                                            |
| `per_chunk`                    | bool   | `false`                                     | Returns chunks with categories in metadata. Use this for retrieval filtering.       |
| `keep_embeddings`              | bool   | `true`                                      | Keeps `embedding` arrays in returned chunks.                                        |

#### Facet configuration

| Field          | Type   | Default                     | Description                                                                                                            |
| -------------- | ------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `mode`         | string | `"single"`                  | Use `single` for one label, such as a domain, or `multi` for tags.                                                     |
| `labels`       | list   | —                           | Required label definitions. Each supports `id`, `description`, `examples`, `embedding`, `embeddings`, and `threshold`. |
| `threshold`    | float  | `0.3` single / `0.35` multi | Minimum similarity. Set it per label when needed.                                                                      |
| `margin`       | float  | `0.02`                      | With `single`, the leading label must exceed the runner-up by this amount.                                             |
| `max_labels`   | int    | `10`                        | Maximum labels for `multi`.                                                                                            |
| `aggregation`  | string | `"top_chunks"`              | For `multi`, use `top_chunks` for local tags or `centroid` for whole-document similarity.                              |
| `top_chunks`   | int    | `1`                         | Number of chunks averaged for each multi-label score.                                                                  |
| `min_coverage` | float  | `0.0`                       | Minimum content share required for a multi-label match.                                                                |

Single-choice facets always compare against the whole document.

#### Example

```json
{
  "args": {
    "parameters": {
      "taxonomy": {
        "domain": {
          "mode": "single",
          "labels": [
            { "id": "finance", "description": "Financial reports, budgets, revenue, costs, accounting and tax." },
            { "id": "hr", "description": "Human resources, hiring, employees, payroll and benefits." }
          ]
        },
        "tags": {
          "mode": "multi",
          "min_coverage": 0.05,
          "labels": [
            { "id": "gdpr", "description": "Personal data protection, GDPR and privacy." },
            { "id": "payroll", "description": "Salaries, wages, payslips and payroll processing." }
          ]
        }
      }
    },
    "source": {
      "chunks": [
        { "text": "Payroll data must follow GDPR rules.", "embedding": [0.12, 0.34] }
      ]
    }
  }
}
```

#### Output

| Field            | Description                                                                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `categories`     | Per facet. Single facets return `label`, `score`, `margin`, `low_confidence`, and `scores`. Multi facets return `labels` as `[{id, score, coverage}]` and `scores`.        |
| `low_confidence` | `true` when any single-choice facet is unresolved. Route these documents to review or [Extractive Summary](text-processing.md#extractive-summary) with the allowed labels. |
| `chunk_count`    | Number of chunks used.                                                                                                                                                     |
| `chunks`         | Present with `per_chunk`. Each chunk has `metadata.categories`, such as `{"domain": "legal", "tags": ["gdpr"]}`.                                                           |

{% hint style="info" %}
**Calibrate thresholds with known documents.** Run 20–50 categorized documents and compare correct and incorrect scores. Set `threshold` between them and set `margin` so ambiguous documents return `low_confidence`.

Better descriptions usually help more than tuning numbers. Write examples like your documents and in every processed language. Multilingual models can categorize Arabic or Italian content from English labels, often with lower scores.
{% endhint %}
