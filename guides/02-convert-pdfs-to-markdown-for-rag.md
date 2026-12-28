---
title: "Convert PDFs to Markdown for RAG without running your own parser"
author: Register Well
tags: [rag, pdf, markdown, python, llm]
---

# Convert PDFs to Markdown for RAG without running your own parser

*By Register Well*

Most retrieval (RAG) pipelines start with the same unglamorous step: turn a pile of PDFs into text you can split and embed. How well you do that step decides a lot of what comes later. If your chunks contain page numbers, repeated running headers and paragraphs broken mid-sentence at every line end, retrieval gets noisier and answers get worse.

This guide shows why Markdown is a good target format, how to get it from a list of PDF links with one API call, how to split it into chunks, and what to do with the PDFs that this approach can't handle.

## Why Markdown and not plain text

Plain text extracted from a PDF keeps the PDF's line breaks. A paragraph becomes eight short lines, and nothing tells you which line was a heading.

Markdown gives you two things a chunker can use:

1. **Headings (`#`, `##`, `###`)**, so you can split at section boundaries instead of every N characters, and store the heading path ("2. Specification > 2.2 Access method") as metadata with each chunk.
2. **Joined paragraphs**, so a sentence isn't cut in the middle by the PDF's layout.

If you also drop the running headers, footers and page numbers, you remove text that repeats on every page and pollutes every chunk.

## Your options

**Run a parser yourself.** This is a fine choice if you already run Python services. `pdfplumber` and `pypdf` give you text but not structure. `pymupdf4llm` gives Markdown directly (note that PyMuPDF is AGPL-licensed unless you buy a commercial licence). Layout-model tools such as `marker` or `docling` handle complex layouts better, but they pull in large models and run best with a GPU. Either way you own the dependencies, the memory limits, and the odd files that crash a worker.

**Call a hosted converter.** You send links, you get Markdown back, and the parsing runs somewhere else. That's what the rest of this guide uses: an Apify Actor I built, [PDF to Text & Markdown Converter](https://apify.com/registerwell/pdf-to-text).

## Step 1: Put your PDFs where a link can reach them

The converter reads public links, not uploads. If your files are on your computer, put them in cloud storage that can give a direct link (an S3 or R2 bucket, or a signed URL that stays valid for a few minutes). Links behind a login don't work.

## Step 2: Send the links

The input:

```json
{
  "pdfUrls": [
    "https://www.rfc-editor.org/rfc/rfc9309.pdf",
    "https://www.irs.gov/pub/irs-pdf/fw9.pdf"
  ],
  "output": "markdown",
  "maxPages": 100
}
```

| Field | What it does |
|---|---|
| `pdfUrls` | Up to 1,000 public PDF links per run |
| `output` | `markdown`, `text` or `both` (default) |
| `includePages` | Also return the text page by page, if you need page numbers for citations |
| `firstPage`, `maxPages` | Read a range. At most 200 pages per PDF per run. |
| `maxFileSizeMb` | Default 25, at most 50 |
| `removeContacts` | Replace email addresses and phone numbers with placeholders |

With curl (you need an Apify account and API token; the free plan includes $5 of usage a month):

```bash
export APIFY_TOKEN=your_token_here

curl -s -X POST \
  "https://api.apify.com/v2/acts/registerwell~pdf-to-text/run-sync-get-dataset-items?timeout=300" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pdfUrls": ["https://www.rfc-editor.org/rfc/rfc9309.pdf"], "output": "markdown"}' \
  > docs.json
```

The synchronous endpoint waits up to 300 seconds. For large batches, start a normal run (`POST /v2/acts/registerwell~pdf-to-text/runs`) and read its dataset when it finishes.

## Step 3: Read the result

You get one record per PDF. This is a real record for RFC 9309, read on 25 December 2026, with the Markdown shortened:

```json
{
  "recordType": "document",
  "url": "https://www.rfc-editor.org/rfc/rfc9309.pdf",
  "fileName": "rfc9309.pdf",
  "title": "RFC 9309: Robots Exclusion Protocol",
  "pageCount": 12,
  "firstPageRead": 1,
  "pagesRead": 12,
  "isTruncated": false,
  "pagesWithoutText": [],
  "wordCount": 3021,
  "markdown": "# RFC 9309 Robots Exclusion Protocol\n\n## Abstract\n\nThis document specifies and extends the \"Robots Exclusion Protocol\" method originally defined by Martijn Koster in 1994 for service owners to control how content served by their services may be accessed, if at all, by automatic clients known as craw […]",
  "fileSizeBytes": 177688,
  "createdAt": "2022-09-10T00:39:45.000Z",
  "fetchedAt": "2026-12-25T09:01:10.067Z"
}
```

Check three fields before you embed anything:

- `recordType`: `document`, or `error` with an `errorCode` such as `NOT_FOUND`, `NOT_A_PDF`, `NO_TEXT`, `PASSWORD_PROTECTED` or `TOO_LARGE`.
- `pagesWithoutText`: page numbers with no text layer. These are usually scanned pages inside an otherwise normal PDF, and their content is missing from `markdown`.
- `isTruncated`: `true` when the PDF has more pages than you read. Read the rest with `firstPage`.

## Step 4: Split at headings

A small chunker that splits at headings, packs paragraphs up to a size limit, and keeps the heading path as metadata:

```python
import os
import re
import requests

def convert(urls):
    resp = requests.post(
        "https://api.apify.com/v2/acts/registerwell~pdf-to-text/run-sync-get-dataset-items",
        params={"timeout": 300},
        headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        json={"pdfUrls": urls, "output": "markdown"},
        timeout=320,
    )
    resp.raise_for_status()
    return resp.json()

def chunk(doc, max_chars=1500):
    path, buf, has_body, chunks = [], [], False, []

    def flush():
        nonlocal buf, has_body
        text = "\n\n".join(buf).strip()
        if text:
            chunks.append({
                "text": text,
                "metadata": {"source": doc["url"], "title": doc["title"], "heading": " > ".join(path)},
            })
        buf, has_body = [], False

    for block in (b.strip() for b in doc["markdown"].split("\n\n")):
        if not block:
            continue
        m = re.match(r"^(#{1,6})\s+(.+)$", block)
        if m:
            if has_body:
                flush()
            level = len(m.group(1))
            path[:] = path[: level - 1] + [m.group(2).strip()]
            buf.append(block)
            continue
        if has_body and sum(len(b) + 2 for b in buf) + len(block) > max_chars:
            flush()
        buf.append(block)
        has_body = True
    flush()
    return chunks

for record in convert(["https://www.rfc-editor.org/rfc/rfc9309.pdf"]):
    if record["recordType"] != "document":
        print("skipped", record.get("url"), record.get("errorCode"))
        continue
    for c in chunk(record):
        print(c["metadata"]["heading"], "|", len(c["text"]), "chars")
```

Each chunk carries its source link, the document title and its heading path. Pass `text` to your embedding model and store `metadata` next to the vector, so answers can cite where they came from. If you need page numbers for citations, set `includePages: true` and chunk the `pages` list instead.

## Step 5: Handle scanned PDFs separately

The converter reads the text layer of a PDF. It has **no OCR**. A scanned document is a stack of pictures, so it returns `NO_TEXT` (and isn't charged).

Send those to an OCR tool instead. I also built one, [Image to Text OCR](https://apify.com/registerwell/image-to-text), which reads pictures and scanned PDFs in 14 languages:

```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/registerwell~image-to-text/run-sync-get-dataset-items?timeout=300" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com/scanned-contract.pdf"], "languages": ["eng", "deu"], "maxPages": 10}'
```

It returns one record per picture or PDF page. A simple pipeline: send everything to the PDF converter first, then send the `NO_TEXT` failures to OCR. Text PDFs are faster and more exact without OCR, so don't OCR everything by default.

## Honest limits

- **No OCR** in the PDF converter, as above. Pages listed in `pagesWithoutText` are missing from the output.
- **Tables come out as lines of text**, not as table cells. If your documents are mostly tables, you'll want a table-aware tool.
- **Multi-column pages and forms** can come out in an unusual order.
- **Headings are detected by letter size**, so a few can be missed, or bold body text can become a heading.
- **At most 200 pages per PDF per run.** Read longer files in parts with `firstPage`. Each part counts as one result.
- **Password-protected PDFs** are not opened.
- **Records hold about 8 MB of text.** Longer texts are cut and `isTruncated` is set.
- **Public links only.** It follows each site's robots.txt and waits between requests to the same site.
- **Files are not stored.** Each PDF is held in memory while it is read. The text ends up only in your own run's dataset.

## Price

You pay per PDF whose text was delivered, not per page: $2.40 per 1,000 PDFs on Apify's free plan, less on paid plans ($1.68 per 1,000 at the lowest tier), plus a start fee of $0.0001 per run. Failed PDFs are not charged. The OCR tool is priced per page instead: $2.40 per 1,000 pages on the free plan.

---

I built this tool.
