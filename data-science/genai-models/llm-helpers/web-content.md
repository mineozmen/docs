# Web Content

Use these helpers to collect website content.

### Crawl a Page

`POST /api/request/rierino_llm.crawler/CrawlProcess`

Fetch one URL and return its content as Markdown, including links and media. The helper uses crawl4ai and a headless browser. It can handle JavaScript-rendered content, select part of a page, and remove pop-ups.

For the common `args`, `source`, `target`, and `connections` conventions, see [#calling-a-helper](./#calling-a-helper "mention"). Use [Discover](web-content.md#discover-new-and-changed-documents) to watch a site for new or changed documents.

#### Parameters (`args.parameters`)

| Parameter | Type   | Default | Description                                                                            |
| --------- | ------ | ------- | -------------------------------------------------------------------------------------- |
| `url`     | string | —       | **Required.** URL to crawl.                                                            |
| `crawler` | dict   | `{}`    | Options passed to crawl4ai's `CrawlerRunConfig`. Any supported run option can be used. |

#### Crawler options

| Parameter                 | Type          | Default | Description                                                                                 |
| ------------------------- | ------------- | ------- | ------------------------------------------------------------------------------------------- |
| `css_selector`            | string        | —       | Extract only the matching part of the page. For example, use `"article"`.                   |
| `word_count_threshold`    | int           | `200`   | Minimum word count for a content block.                                                     |
| `js_code`                 | string / list | —       | JavaScript to run before extraction.                                                        |
| `wait_for`                | string        | —       | CSS selector or JavaScript condition to wait for. For example, use `"css:.content-loaded"`. |
| `remove_overlay_elements` | bool          | `false` | Remove pop-ups and cookie banners before extraction.                                        |
| `exclude_external_links`  | bool          | `false` | Exclude links to other hosts from the result.                                               |
| `screenshot` / `pdf`      | bool          | `false` | Also capture a screenshot or PDF.                                                           |
| `simulate_user`, `magic`  | bool          | `false` | Enable human-like browser behavior and anti-bot handling.                                   |
| `cache_mode`              | string        | —       | Cache mode: `enabled`, `disabled`, `bypass`, `read_only`, or `write_only`.                  |

#### Output

`result` is the crawl result, or `null` when no URL is supplied.

| Field                     | Description                                    |
| ------------------------- | ---------------------------------------------- |
| `markdown`                | Extracted Markdown.                            |
| `html` / `cleaned_html`   | Original and cleaned HTML.                     |
| `links`                   | Internal and external links found on the page. |
| `media`                   | Media found on the page.                       |
| `success` / `status_code` | Request outcome and HTTP status.               |

#### Example

```json
{
  "args": {
    "parameters": {
      "url": "https://example.gov/news/story",
      "crawler": {
        "css_selector": "article",
        "remove_overlay_elements": true,
        "word_count_threshold": 100
      }
    }
  }
}
```

### Discover New and Changed Documents

`POST /api/request/rierino_llm.crawler/DiscoverProcess`

Watch websites for new and changed documents and pages. Sources can be paginated listings, sitemaps, SharePoint document libraries, or bounded crawls.

The helper keeps no state. Pass items from a previous run as `known`. Every returned item is marked `new`, `changed`, `unchanged`, or `gone`, with fields for the next run. New and changed files are saved to a connection folder. Process them with [#pdf-ocr](document-parsing.md#pdf-ocr "mention") or [#docling](document-parsing.md#docling "mention").

The crawler obeys `robots.txt`, including `Crawl-delay`. It spaces requests to each host. A request or time budget ends the run cleanly with `truncated: true`.

#### How it works

1. **Enumerate** each source through listings, sitemaps, SharePoint libraries, or a bounded crawl.
2. **Follow item pages** to read titles, dates, and linked documents.
3. **Compare with `known`** using document validators or content hashes.
4. **Store** new and changed files under `target.path/<source name>/`.

Documents have a configured file extension or match `document_patterns`. Titles use the link text, its card, or the file name. Dates use the first nearby Gregorian date. Arabic-Indic digits are supported. Hijri years are ignored.

Set `render` when a site reveals links through JavaScript. It also detects PDFs loaded by script. Set `fetch: "browser"` for sites that require Chromium. Set `fetch: "curl"` only with the site owner's permission.

Set `save_pages` to store item pages trimmed to `content_selector`. Changes to surrounding navigation then do not affect page-change detection.

#### Parameters (`args.parameters`)

| Parameter                     | Type         | Default                                                                     | Description                                                                                               |
| ----------------------------- | ------------ | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `sources`                     | list         | —                                                                           | **Required.** Sources to scan. See source options below.                                                  |
| `known`                       | list / dict  | `[]`                                                                        | Items returned by earlier runs. You can also provide `{url: item}`.                                       |
| `check_known`                 | string       | `"head"`                                                                    | `head` re-checks known documents with HEAD. `none` uses listing validators only.                          |
| `validators`                  | list         | `["etag", "last_modified", "size"]`                                         | Validators proving documents are unchanged without download. Use `["size"]` where ETags vary per request. |
| `report_gone`                 | bool         | `false`                                                                     | Report unseen items as `gone` after a complete run. A 404 or 410 during re-check is always `gone`.        |
| `download`                    | bool         | `true`                                                                      | Download new and changed documents to `target`.                                                           |
| `max_downloads`               | int          | `200`                                                                       | Maximum downloads per run. Remaining items are `pending`.                                                 |
| `ignore_params`               | list         | `["utm_*"]`                                                                 | Query parameters ignored when URLs are compared. Add cache-busters such as `ts`.                          |
| `document_extensions`         | list         | `["pdf", "doc", "docx", "xls", "xlsx", "ppt", "pptx", "rtf", "odt", "zip"]` | Extensions that identify document URLs.                                                                   |
| `min_year`                    | int          | `1900`                                                                      | Earlier years are not treated as Gregorian dates.                                                         |
| `user_agent`                  | string       | `Mozilla/5.0 (compatible; RierinoDiscover/1.0)`                             | User agent used for requests and `robots.txt` matching.                                                   |
| `respect_robots`              | bool         | `true`                                                                      | Obey `robots.txt`.                                                                                        |
| `delay`                       | float        | `1.0`                                                                       | Minimum seconds between requests to one host.                                                             |
| `max_crawl_delay`             | float        | `10`                                                                        | Maximum accepted `Crawl-delay` from `robots.txt`.                                                         |
| `timeout` / `render_timeout`  | float        | `30` / `60`                                                                 | Seconds allowed per request or rendered page.                                                             |
| `retries`                     | int          | `1`                                                                         | Retries for timeouts and 5xx responses.                                                                   |
| `max_requests`                | int          | `1000`                                                                      | Maximum requests per run.                                                                                 |
| `time_budget`                 | float        | `540`                                                                       | Maximum seconds per run. Keep this below the API keep-alive limit.                                        |
| `max_file_size`               | int          | `104857600`                                                                 | Maximum bytes downloaded for each file.                                                                   |
| `proxy`                       | string       | —                                                                           | HTTP(S) proxy for every request.                                                                          |
| `verify_ssl`                  | bool         | `true`                                                                      | Verify TLS certificates.                                                                                  |
| `accept_language`             | string       | `"ar,en;q=0.8"`                                                             | `Accept-Language` request header.                                                                         |
| `curl_path` / `curl_max_time` | string / int | `curl` / `600`                                                              | Curl executable and time limit for `fetch: "curl"` sources.                                               |

#### Source options

Each entry in `sources` defines one part of a site.

| Parameter                                     | Type             | Default                        | Description                                                                               |
| --------------------------------------------- | ---------------- | ------------------------------ | ----------------------------------------------------------------------------------------- |
| `name`                                        | string           | —                              | **Required.** Item source name and storage subfolder.                                     |
| `mode`                                        | string           | `"listing"`                    | Source mode: `listing`, `sitemap`, `sharepoint`, or `crawl`.                              |
| `seeds`                                       | list             | —                              | **Required.** Start URLs. `{date:%Y-%m-%d}` expands once per date in `dates`.             |
| `dates`                                       | dict             | `{"days_back": 14, "step": 1}` | Date range for a date template in a seed URL.                                             |
| `pagination`                                  | dict             | —                              | Listing pagination. Use `param`, `start`, `step`, `max_pages`, and `stop_when_no_new`.    |
| `item_patterns`                               | list             | `[]`                           | Regular expressions for item-page URLs.                                                   |
| `document_patterns`                           | list             | `[]`                           | Regular expressions for document URLs without a file extension.                           |
| `include_patterns` / `exclude_patterns`       | list             | `[]`                           | Regular expressions items must match or must not match.                                   |
| `allowed_hosts`                               | list             | `[]`                           | Additional hosts allowed for items, such as a content-delivery host.                      |
| `follow_items`                                | bool             | `true` with `item_patterns`    | Open item pages for metadata and linked documents.                                        |
| `refresh_known`                               | bool             | `false`                        | Re-open known item pages.                                                                 |
| `keywords`                                    | list             | `[]`                           | Keep items whose title, URL, or folder matches a keyword.                                 |
| `since`                                       | string           | —                              | ISO date. Older new items are returned as `skipped`.                                      |
| `render`                                      | bool / string    | `false`                        | Render in Chromium. Use `true`, `"listing"`, or `"items"`.                                |
| `render_wait_for` / `render_wait_ms`          | string / int     | — / `1500`                     | Selector to wait for and extra milliseconds after load.                                   |
| `fetch`                                       | string           | `"http"`                       | Request method: `http`, `browser`, or `curl`. Use `curl` only with site-owner permission. |
| `user_agent`                                  | string           | run's                          | Per-source user agent override.                                                           |
| `validators`                                  | list             | run's                          | Per-source validator override.                                                            |
| `save_pages`                                  | bool / string    | `false`                        | Save new or changed item pages. `true` saves content only; `"raw"` saves the response.    |
| `content_selector`                            | string / list    | automatic                      | CSS selectors for page content. The selected text is hashed for change detection.         |
| `libraries` / `skip_folders`                  | list             | all / `["Forms"]`              | SharePoint libraries to walk and folders to skip.                                         |
| `max_depth` / `max_pages` / `follow_patterns` | int / int / list | `2` / `100` / site             | Crawl-mode depth, page, and link limits.                                                  |
| `max_sitemaps` / `sitemap_patterns`           | int / list       | `50` / all                     | Sitemap-mode limits and filters.                                                          |
| `max_items`                                   | int              | `500`                          | Maximum items evaluated for one source.                                                   |

#### Target (`args.target`)

Set `path` and optionally `connection`. Omit `connection` for the local file system. Files are written to `<path>/<source name>/<url hash>_<file name>`.

#### Output

| Field            | Description                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| `items[]`        | Items with `url`, `source`, `kind`, status, metadata, validators, hash, saved `path`, and any `error`.   |
| `items[].status` | `new`, `changed`, `unchanged`, `gone`, `error`, `skipped`, or `pending`. Do not save `pending` as known. |
| `summary`        | Counts grouped by source and status.                                                                     |
| `errors[]`       | Failed requests as `{url, error}`.                                                                       |
| `stats`          | Request, elapsed-time, and download counts.                                                              |
| `truncated`      | `true` when a request or time budget ended the run early.                                                |

{% hint style="info" %}
**Typical flow:** Upsert every item except `pending` into a registry by `url`. Pass that registry as `known` on the next run. Send `new` and `changed` documents with a `path` to OCR or Docling. Repeat while `truncated` is `true`.
{% endhint %}

#### Examples

##### Paginated listing

```json
{
  "args": {
    "parameters": {
      "sources": [
        {
          "name": "agency-regulations",
          "seeds": ["https://agency.example.gov/regulations"],
          "pagination": { "param": "page", "start": 1, "max_pages": 20 },
          "validators": ["size"]
        }
      ],
      "known": []
    },
    "target": { "connection": "local_fs", "path": "discovered" }
  }
}
```

##### Newest-first item pages

```json
{
  "args": {
    "parameters": {
      "sources": [
        {
          "name": "gazette-regulations",
          "seeds": ["https://gazette.example.gov/decisions"],
          "item_patterns": ["/decisions/\\d+$"],
          "pagination": {
            "param": "pgno",
            "start": 2,
            "max_pages": 10,
            "stop_when_no_new": true
          },
          "save_pages": true,
          "content_selector": [".article-body"]
        }
      ]
    },
    "target": { "path": "discovered" }
  }
}
```

##### SharePoint document library

```json
{
  "args": {
    "parameters": {
      "sources": [
        {
          "name": "center-library",
          "mode": "sharepoint",
          "seeds": [
            "https://center.example.gov/Library/Guidelines/Pages/default.aspx"
          ]
        }
      ]
    },
    "target": { "path": "discovered" }
  }
}
```

##### Sitemap section

```json
{
  "args": {
    "parameters": {
      "sources": [
        {
          "name": "fund-documents",
          "mode": "sitemap",
          "seeds": ["https://fund.example.gov/sitemap.xml"],
          "include_patterns": ["/en/governance/"],
          "follow_items": true
        }
      ]
    },
    "target": { "path": "discovered" }
  }
}
```
