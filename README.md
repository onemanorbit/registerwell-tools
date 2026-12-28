# Register Well Tools

Five pay-per-result data tools on [Apify](https://apify.com/registerwell). Call them from the Apify API, from Python or JavaScript, or plug them into an AI assistant (Claude, ChatGPT, Cursor, VS Code) as remote MCP servers.

| Tool | What it does | Price |
| --- | --- | --- |
| [Website Tech Stack Lookup](#1-website-tech-stack-lookup-wappalyzer-alternative) | CMS, shop, analytics, ad pixels, payment, chat, hosting, CDN and email provider of any website | $1.20 / 1,000 websites |
| [AI Crawler Checker + SEO Audit](#2-ai-crawler-checker-gptbot-claudebot--seo-audit) | robots.txt rules for 17 search and AI crawlers, llms.txt, on-page SEO | $3.00 / 1,000 pages |
| [PDF to Text and Markdown](#3-pdf-to-text-and-markdown) | Text and Markdown from text PDFs, up to 1,000 PDFs per run | $2.40 / 1,000 PDFs |
| [Image to Text OCR](#4-image-to-text-ocr) | OCR for photos, screenshots and scanned PDFs, 14 languages | $2.40 / 1,000 pages |
| [EU and UK Public Tenders](#5-eu-and-uk-public-tenders) | TED, Find a Tender and Contracts Finder in one feed | $0.95 / 1,000 tenders |

Prices are the Apify Free plan prices per result; paid Apify plans get lower rates. Each run also has a start fee of $0.00005 per GB of memory. Error records are not charged.

- [Quick start](#quick-start)
- [Use as an MCP server](#use-as-an-mcp-server-claude-chatgpt-cursor-vs-code)
- [The tools](#the-tools)
- [MCP Registry](#mcp-registry)

---

## Quick start

1. Create a free Apify account and copy your API token from **Settings > API & Integrations** in the [Apify Console](https://console.apify.com/settings/integrations).
2. Run any tool with one HTTP call. The call waits for the run and returns the results as JSON:

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~website-tech-finder/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites": ["wordpress.org"]}'
```

The sync endpoint waits up to 300 seconds. For big batches, start the run with the Python or JavaScript client below; they wait for as long as the run needs.

Install the clients:

```bash
pip install apify-client      # Python
npm install apify-client      # JavaScript / TypeScript
```

---

## Guides and n8n templates

- [How to check if GPTBot and ClaudeBot can crawl your site (in bulk)](guides/01-check-gptbot-claudebot-crawl-access-in-bulk.md)
- [Convert PDFs to Markdown for RAG without running your own parser](guides/02-convert-pdfs-to-markdown-for-rag.md)
- [Get daily EU and UK public tender alerts](guides/03-daily-eu-uk-public-tender-alerts.md)
- n8n workflows (import the JSON in n8n): [daily tender alert by email](n8n/), [PDF to Markdown chunks for RAG](n8n/), [competitor tech stack monitor from a Google Sheet](n8n/)

## Use as an MCP server (Claude, ChatGPT, Cursor, VS Code)

Every tool is a remote MCP server hosted by Apify (Streamable HTTP). You sign in with your Apify account over OAuth the first time you connect, so no token goes into the config.

| Tool | MCP server URL | Tool name in the assistant |
| --- | --- | --- |
| Website Tech Stack Lookup | `https://mcp.apify.com/?tools=registerwell/website-tech-finder` | `registerwell--website-tech-finder` |
| AI Crawler Checker + SEO Audit | `https://mcp.apify.com/?tools=registerwell/website-seo-ai-check` | `registerwell--website-seo-ai-check` |
| PDF to Text and Markdown | `https://mcp.apify.com/?tools=registerwell/pdf-to-text` | `registerwell--pdf-to-text` |
| Image to Text OCR | `https://mcp.apify.com/?tools=registerwell/image-to-text` | `registerwell--image-to-text` |
| EU and UK Public Tenders | `https://mcp.apify.com/?tools=registerwell/eu-uk-public-tenders` | `registerwell--eu-uk-public-tenders` |

All five in one server:

```
https://mcp.apify.com/?tools=registerwell/website-tech-finder,registerwell/website-seo-ai-check,registerwell/pdf-to-text,registerwell/image-to-text,registerwell/eu-uk-public-tenders
```

**Claude (claude.ai and Claude Desktop):** Settings > Connectors > Add custom connector. Paste a URL from the table, then sign in to Apify when asked.

**ChatGPT:** in Settings > Apps & Connectors, turn on developer mode under Advanced settings, create a connector, paste a URL from the table and choose OAuth.

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "registerwell-tools": {
      "url": "https://mcp.apify.com/?tools=registerwell/website-tech-finder,registerwell/website-seo-ai-check,registerwell/pdf-to-text,registerwell/image-to-text,registerwell/eu-uk-public-tenders"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "registerwell-tools": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=registerwell/pdf-to-text,registerwell/image-to-text"
    }
  }
}
```

**Clients without OAuth:** send your Apify token as a header instead:

```json
{
  "url": "https://mcp.apify.com/?tools=registerwell/pdf-to-text",
  "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
}
```

Example prompts:
- "What CMS, analytics and email provider do these 20 competitor sites use?"
- "Is GPTBot or ClaudeBot blocked on our pricing page, and do we have an llms.txt?"
- "Convert this PDF to Markdown and summarise section 3."
- "Read the text in this scanned German invoice."
- "Find IT services tenders in Germany and the UK published in the last 7 days worth over 100,000 EUR."

---

## The tools

### 1. Website Tech Stack Lookup: Wappalyzer Alternative

**Apify Store:** https://apify.com/registerwell/website-tech-finder
**Price:** $1.20 per 1,000 websites

Detects 211 technologies on any website: CMS, website builder, shop software, frameworks, analytics, tag managers, ad pixels, payment, chat and support, cookie banners, hosting, CDN and web server. With DNS on, it also finds the email provider (from MX records) and DNS provider. Every technology comes with the evidence that found it. Up to 5,000 websites per run.

**Input**

| Field | Type | Notes |
| --- | --- | --- |
| `websites` | array of strings | **Required.** Website addresses, with or without `https://`. Max 5,000 per run. |
| `checkDns` | boolean | Also find the email, DNS and hosting provider. Default `true`. |

```json
{
  "websites": ["wordpress.org", "www.python.org", "www.bruns.de"],
  "checkDns": true
}
```

**Output fields (one record per website):** `website`, `finalUrl`, `domain`, `cms`, `websiteBuilder`, `shopSoftware`, `frameworks`, `analytics`, `tagManagers`, `advertising`, `hosting`, `cdn`, `webServer`, `payment`, `chatAndSupport`, `marketing`, `cookieConsent`, `emailProvider`, `dnsProvider`, `technologyCount`, `technologies` (name, category, version, evidence), `fetchedAt`. Error records have `recordType: "error"`, `errorCode` and `errorMessage`.

<details>
<summary>curl, Python and JavaScript</summary>

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~website-tech-finder/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites": ["wordpress.org", "www.python.org"], "checkDns": true}'
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("registerwell/website-tech-finder").call(
    run_input={"websites": ["wordpress.org", "www.python.org"], "checkDns": True}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item.get("cms"), item.get("emailProvider"))
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('registerwell/website-tech-finder').call({
  websites: ['wordpress.org', 'www.python.org'],
  checkDns: true,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((i) => [i.domain, i.cms, i.emailProvider]));
```

</details>

**MCP:** `https://mcp.apify.com/?tools=registerwell/website-tech-finder`

---

### 2. AI Crawler Checker: GPTBot, ClaudeBot + SEO Audit

**Apify Store:** https://apify.com/registerwell/website-seo-ai-check
**Price:** $3.00 per 1,000 pages

Reads each site's robots.txt and tells you, page by page, which of 17 search and AI crawlers (GPTBot, ClaudeBot, Googlebot and others) may read it, and whether the site has an llms.txt. It also runs an on-page SEO audit: title, meta description, headings, canonical, indexability, hreflang, Open Graph, structured data, images without alt text, links, sitemaps, response time and page size, with coded findings by severity. Up to 5,000 pages per run.

**Input**

| Field | Type | Notes |
| --- | --- | --- |
| `urls` | array of strings | **Required.** Page addresses, with or without `https://`. Each line is one page. Max 5,000 per run. |

```json
{
  "urls": ["www.python.org", "www.w3.org", "wordpress.org"]
}
```

**Output fields (one record per page):** `url`, `finalUrl`, `errorCount`, `warningCount`, `findings` (code, severity, message), `title`, `titleLength`, `metaDescription`, `metaDescriptionLength`, `h1`, `headingCount`, `wordCount`, `canonicalUrl`, `language`, `hreflang`, `isIndexable`, `robotsMeta`, `isHttps`, `hasViewport`, `imageCount`, `imagesWithoutAlt`, `internalLinks`, `externalLinks`, `openGraph`, `twitterCard`, `structuredDataTypes`, `structuredDataErrors`, `crawlersAllowed`, `crawlersBlocked`, `crawlers` (name, owner, use, allowed, namedInRobotsTxt), `hasLlmsTxt`, `sitemaps`, `responseTimeMs`, `pageSizeBytes`, `fetchedAt`.

<details>
<summary>curl, Python and JavaScript</summary>

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~website-seo-ai-check/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["www.python.org", "wordpress.org"]}'
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("registerwell/website-seo-ai-check").call(
    run_input={"urls": ["www.python.org", "wordpress.org"]}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["url"], "blocked:", item.get("crawlersBlocked"), "llms.txt:", item.get("hasLlmsTxt"))
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('registerwell/website-seo-ai-check').call({
  urls: ['www.python.org', 'wordpress.org'],
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((i) => [i.url, i.crawlersBlocked, i.hasLlmsTxt]));
```

</details>

**MCP:** `https://mcp.apify.com/?tools=registerwell/website-seo-ai-check`

---

### 3. PDF to Text and Markdown

**Apify Store:** https://apify.com/registerwell/pdf-to-text
**Price:** $2.40 per 1,000 PDFs

Turns public PDF links into plain text and Markdown (headings, lists and joined paragraphs), optionally page by page for citations. For PDFs that contain real text; it does not run OCR (use [Image to Text OCR](#4-image-to-text-ocr) for scans). Up to 1,000 PDFs per run, up to 200 pages per PDF per run, read long files in parts with `firstPage`. Can remove emails and phone numbers from the text.

**Input**

| Field | Type | Notes |
| --- | --- | --- |
| `pdfUrls` | array of strings | **Required.** Public PDF links. Max 1,000 per run. |
| `output` | string | `both` (default), `text` or `markdown`. |
| `includePages` | boolean | Also return the text page by page. Default `false`. |
| `firstPage` | integer | First page to read. Default `1`. |
| `maxPages` | integer | Pages per PDF, 1 to 200. Default `100`. |
| `maxFileSizeMb` | integer | Skip larger files, 1 to 50. Default `25`. |
| `removeContacts` | boolean | Replace emails and phone numbers. Default `false`. |

```json
{
  "pdfUrls": ["https://www.rfc-editor.org/rfc/rfc9309.pdf"],
  "output": "markdown",
  "includePages": true,
  "maxPages": 100
}
```

**Output fields (one record per PDF):** `url`, `finalUrl`, `fileName`, `title`, `language`, `pageCount`, `firstPageRead`, `pagesRead`, `isTruncated`, `pagesWithoutText`, `wordCount`, `text`, `markdown`, `pages` (pageNumber, text), `contactsRemoved`, `fileSizeBytes`, `createdAt`, `modifiedAt`, `fetchedAt`. Error codes include `NOT_FOUND`, `NOT_A_PDF`, `NO_TEXT`, `PASSWORD_PROTECTED` and `TOO_LARGE`.

<details>
<summary>curl, Python and JavaScript</summary>

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~pdf-to-text/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pdfUrls": ["https://www.rfc-editor.org/rfc/rfc9309.pdf"], "output": "markdown"}'
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("registerwell/pdf-to-text").call(
    run_input={"pdfUrls": ["https://www.rfc-editor.org/rfc/rfc9309.pdf"], "output": "markdown"}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("title"), item.get("pageCount"))
    print(item.get("markdown", "")[:500])
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('registerwell/pdf-to-text').call({
  pdfUrls: ['https://www.rfc-editor.org/rfc/rfc9309.pdf'],
  output: 'markdown',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0].title, items[0].markdown?.slice(0, 500));
```

</details>

**MCP:** `https://mcp.apify.com/?tools=registerwell/pdf-to-text`

---

### 4. Image to Text OCR

**Apify Store:** https://apify.com/registerwell/image-to-text
**Price:** $2.40 per 1,000 pages (one picture or one PDF page = one page)

Reads text from photos, screenshots and scanned PDFs (PNG, JPEG, WebP, TIFF, PDF). 14 languages: English, German, French, Spanish, Italian, Dutch, Portuguese, Polish, Swedish, Danish, Norwegian, Finnish, Czech and Turkish, up to 3 per run. Returns the full text plus every line with a confidence score from 0 to 100. Up to 1,000 links per run.

**Input**

| Field | Type | Notes |
| --- | --- | --- |
| `urls` | array of strings | **Required.** Public links to pictures or scanned PDFs. Max 1,000 per run. |
| `languages` | array of strings | Up to 3 of `eng`, `deu`, `fra`, `spa`, `ita`, `nld`, `por`, `pol`, `swe`, `dan`, `nor`, `fin`, `ces`, `tur`. Default `["eng"]`. |
| `maxPages` | integer | Pages per PDF, 1 to 50. Default `10`. |
| `maxFileSizeMb` | integer | Skip larger files, 1 to 25. Default `15`. |
| `removeContacts` | boolean | Replace emails and phone numbers. Default `false`. |

```json
{
  "urls": [
    "https://raw.githubusercontent.com/tesseract-ocr/test/main/testing/phototest.tif",
    "https://raw.githubusercontent.com/tesseract-ocr/test/main/testing/eurotext.tif"
  ],
  "languages": ["eng", "deu"],
  "maxPages": 10
}
```

**Output fields (one record per picture or PDF page):** `url`, `finalUrl`, `fileType`, `pageNumber`, `pageCount`, `text`, `lines` (text, confidence), `confidence`, `wordCount`, `languages`, `imageWidth`, `imageHeight`, `contactsRemoved`, `fetchedAt`. Error codes include `NO_TEXT`, `NOT_AN_IMAGE`, `NOT_FOUND`, `TOO_LARGE` and `PAGE_LIMIT`.

<details>
<summary>curl, Python and JavaScript</summary>

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~image-to-text/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://raw.githubusercontent.com/tesseract-ocr/test/main/testing/phototest.tif"], "languages": ["eng"]}'
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("registerwell/image-to-text").call(
    run_input={
        "urls": ["https://raw.githubusercontent.com/tesseract-ocr/test/main/testing/phototest.tif"],
        "languages": ["eng"],
    }
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("confidence"), item.get("text"))
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('registerwell/image-to-text').call({
  urls: ['https://raw.githubusercontent.com/tesseract-ocr/test/main/testing/phototest.tif'],
  languages: ['eng'],
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((i) => [i.confidence, i.text]));
```

</details>

**MCP:** `https://mcp.apify.com/?tools=registerwell/image-to-text`

---

### 5. EU and UK Public Tenders

**Apify Store:** https://apify.com/registerwell/eu-uk-public-tenders
**Price:** $0.95 per 1,000 tenders

One feed for public tenders from TED (EU and other European countries), Find a Tender and Contracts Finder (UK). Filter by buyer country, keywords, CPV codes, publication dates, contract value and currency. Results come newest first, with buyer, deadlines, value, CPV codes, portal link and the source licence and attribution. Up to 10,000 tenders per run.

**Input** (every filter is optional)

| Field | Type | Notes |
| --- | --- | --- |
| `countries` | array of strings | Buyer countries as two-letter ISO codes. `GB` reads the UK portals, every other code reads TED. Empty = all. |
| `keywords` | array of strings | Any of these words in title, description, lots or category names. Max 50. Add local-language words too. |
| `cpvCodes` | array of strings | CPV codes, 2 to 8 digits. `72` or `72000000` finds all IT services. |
| `dateFrom` | string | `YYYY-MM-DD` or a period such as `7 days`. Default `7 days`. Range up to 92 days. |
| `dateTo` | string | `YYYY-MM-DD` or a period such as `1 day`. Empty = today. |
| `maxResults` | integer | 1 to 10,000. Default `100`. |
| `minValue` | integer | Minimum value in the notice's currency. |
| `maxValue` | integer | Maximum value in the notice's currency. |
| `currency` | string | Only tenders in this currency, for example `EUR` or `GBP`. |
| `sources` | array of strings | `ted`, `find-a-tender`, `contracts-finder`. Empty = all that fit your countries. |

```json
{
  "countries": ["DE", "FR", "GB"],
  "keywords": ["software"],
  "cpvCodes": ["72000000"],
  "dateFrom": "7 days",
  "minValue": 100000,
  "currency": "EUR",
  "maxResults": 200
}
```

**Output fields (one record per tender):** `id`, `source`, `noticeId`, `procedureId`, `noticeType`, `isUpdate`, `title`, `titleLanguage`, `englishHeading`, `description`, `buyerName`, `allBuyerNames`, `buyerCountry`, `buyerCity`, `performanceCountries`, `contractNature`, `procedureType`, `cpvCodes`, `lotCount`, `publishedDate`, `publishedAt`, `deadlineDate`, `deadlineAt`, `participationDeadlineDate`, `valueAmount`, `valueCurrency`, `valueBasis`, `valueMinAmount`, `valueAmountInclTax`, `tenderPortalUrl`, `sourceUrl`, `licence`, `attribution`, `fetchedAt`.

<details>
<summary>curl, Python and JavaScript</summary>

```bash
curl -X POST "https://api.apify.com/v2/acts/registerwell~eu-uk-public-tenders/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"countries": ["DE", "GB"], "cpvCodes": ["72"], "dateFrom": "7 days", "maxResults": 50}'
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("registerwell/eu-uk-public-tenders").call(
    run_input={"countries": ["DE", "GB"], "cpvCodes": ["72"], "dateFrom": "7 days", "maxResults": 50}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("publishedDate"), item.get("buyerCountry"), item.get("title"), item.get("deadlineDate"))
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('registerwell/eu-uk-public-tenders').call({
  countries: ['DE', 'GB'],
  cpvCodes: ['72'],
  dateFrom: '7 days',
  maxResults: 50,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((i) => [i.publishedDate, i.buyerCountry, i.title]));
```

</details>

**MCP:** `https://mcp.apify.com/?tools=registerwell/eu-uk-public-tenders`

---

## MCP Registry

Each tool is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as a remote server:

| Registry name | server.json |
| --- | --- |
| `io.github.onemanorbit/website-tech-finder` | [servers/website-tech-finder/server.json](servers/website-tech-finder/server.json) |
| `io.github.onemanorbit/website-seo-ai-check` | [servers/website-seo-ai-check/server.json](servers/website-seo-ai-check/server.json) |
| `io.github.onemanorbit/pdf-to-text` | [servers/pdf-to-text/server.json](servers/pdf-to-text/server.json) |
| `io.github.onemanorbit/image-to-text` | [servers/image-to-text/server.json](servers/image-to-text/server.json) |
| `io.github.onemanorbit/eu-uk-public-tenders` | [servers/eu-uk-public-tenders/server.json](servers/eu-uk-public-tenders/server.json) |

They are published by [.github/workflows/publish-mcp.yml](.github/workflows/publish-mcp.yml).

## Support

Questions or a missing feature? Open an issue in this repository or on the tool's Apify Store page.

## License

The content of this repository is under the [MIT License](LICENSE). The tools themselves run on Apify and are billed through your Apify account.

---

Made by Register Well
