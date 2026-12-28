---
title: "Get daily EU and UK public tender alerts without paying for a tender service"
author: Register Well
tags: [procurement, tenders, automation, python, open-data]
---

# Get daily EU and UK public tender alerts without paying for a tender service

*By Register Well*

Public buyers in the EU and the UK have to publish their larger contracts on official portals, and those portals are free to read. Tender alert services charge a subscription mainly for three things: searching several portals at once, putting the results in one format, and emailing you only what's new.

You can do those three things yourself. This guide shows how, starting with the free alerts the portals already offer, then a small script that covers the EU and the UK in one daily email.

## Where the tenders are

| Portal | Covers | Notes |
|---|---|---|
| **TED** (Tenders Electronic Daily) | EU, EEA and some other countries, above the EU thresholds | Notices are mostly in the buyer's own language |
| **Find a Tender** | UK, larger contracts | The main UK portal for contracts above the thresholds |
| **Contracts Finder** | UK (mainly England), smaller contracts | Lower-value contracts that don't reach Find a Tender |

Many countries also run national portals for contracts below the EU thresholds. Those are not covered here.

## Option 1: The portals' own alerts (free, one portal at a time)

If you only bid in one market, start here.

- **TED**: sign in with an EU Login account, save a search (up to 25), and turn on an email alert or RSS feed for it, daily, weekly, fortnightly or monthly.
- **Find a Tender**: create a supplier account, save a search, and choose how often you get an email when a matching notice is posted.
- **Contracts Finder** has its own separate search and registration.

The downside shows up once you cover more than one market: separate accounts, separate search syntaxes, different email formats, and no shared list of what you've already seen.

## Option 2: One search across all three, emailed daily

Step by step: one query for TED, Find a Tender and Contracts Finder, results in the same fields, filtered to notices you haven't seen, sent as one email.

The searching part uses an Apify Actor I built, [TED & Find a Tender Scraper: EU and UK Public Tenders](https://apify.com/registerwell/eu-uk-public-tenders). It reads the three portals' official open data live on each run and returns one record per notice, newest first.

### Step 1: Write the search

```json
{
  "countries": ["DE", "FR", "IE", "NL", "GB"],
  "keywords": ["software", "Softwareentwicklung", "logiciel"],
  "cpvCodes": ["72"],
  "dateFrom": "3 days",
  "maxResults": 200
}
```

| Field | What it does |
|---|---|
| `countries` | Two-letter codes of the buyer's country. `GB` reads the two UK portals; every other code reads TED. Empty means all. |
| `keywords` | Any of these words or phrases in the title, description, lots or category names |
| `cpvCodes` | EU procurement category codes, 2 to 8 digits. A short code includes everything below it: `72` is all IT services, `48` software packages, `79` business services, `45` construction work. |
| `dateFrom`, `dateTo` | A date (`2026-12-01`) or a period (`3 days`). Up to 92 days per run. |
| `minValue`, `maxValue`, `currency` | Value filters, in the notice's own currency. Notices without a value are dropped when you use these. |
| `sources` | `ted`, `find-a-tender`, `contracts-finder`. Empty means all that fit your countries. |

Two things that trip people up:

1. **Every filter narrows the search.** Keywords, CPV codes and countries must all match. If you get nothing, drop the CPV codes or the keywords first.
2. **TED notices are in the buyer's language.** A German hospital writes "Softwareentwicklung", not "software development". Add the local words for the markets you want.

Looking back 3 days instead of 1 is deliberate: it covers weekends and late publications. The script below remembers what it has already sent, so you won't get repeats.

### Step 2: Try it once with curl

You need an Apify account and API token (the free plan includes $5 of usage a month).

```bash
export APIFY_TOKEN=your_token_here

curl -s -X POST \
  "https://api.apify.com/v2/acts/registerwell~eu-uk-public-tenders/run-sync-get-dataset-items?timeout=300" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"countries": ["DE", "FR", "GB"], "keywords": ["software"], "dateFrom": "7 days", "maxResults": 20}'
```

### Step 3: Read a record

A real record, returned on 25 December 2026 (description shortened):

```json
{
  "recordType": "tender",
  "id": "ted:902800-2026",
  "source": "ted",
  "noticeType": "cn-standard",
  "title": "Projektcontrolling",
  "titleLanguage": "de",
  "englishHeading": "Germany – IT services: consulting, software development, Internet and support – Projektcontrolling",
  "description": "Das Universitätsklinikum Essen (UKE) beabsichtigt im Rahmen einer strategischen Gesamtentwicklung Beratungsleistungen im Bereich Projektcontrolling zu vergeben.",
  "buyerName": "Universitätsklinikum Essen Anstalt des öffentlichen Rechts",
  "buyerCountry": "DE",
  "buyerCity": "Essen",
  "contractNature": "services",
  "procedureType": "open",
  "cpvCodes": ["72000000"],
  "publishedDate": "2026-12-24",
  "deadlineDate": "2027-01-22",
  "deadlineAt": "2027-01-22T10:00:00+01:00",
  "valueAmount": null,
  "valueCurrency": null,
  "sourceUrl": "https://ted.europa.eu/en/notice/-/detail/902800-2026",
  "attribution": "Source: TED (Tenders Electronic Daily), Publications Office of the European Union, © European Union. Reused under Commission Decision 2011/833/EU. Data has been restructured."
}
```

Records from the UK portals have the same field names. `id` is stable (source plus notice number), which is what makes "only new ones" easy. `englishHeading` helps when the title is in a language you don't read.

### Step 4: The daily script

This keeps a small file of IDs it has already emailed, and sends one HTML email per day with only new tenders, earliest deadline first. It uses only `requests` and the standard library.

```python
import json
import os
import pathlib
import smtplib
from email.message import EmailMessage
from html import escape

import requests

SEARCH = {
    "countries": ["DE", "FR", "IE", "NL", "GB"],
    "keywords": ["software", "Softwareentwicklung", "logiciel"],
    "dateFrom": "3 days",
    "maxResults": 200,
}
SEEN_FILE = pathlib.Path("seen_tenders.json")

resp = requests.post(
    "https://api.apify.com/v2/acts/registerwell~eu-uk-public-tenders/run-sync-get-dataset-items",
    params={"timeout": 300},
    headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
    json=SEARCH,
    timeout=320,
)
resp.raise_for_status()
items = resp.json()

for item in items:
    if item["recordType"] == "error":
        print("source problem:", item.get("errorMessage"))

seen = set(json.loads(SEEN_FILE.read_text())) if SEEN_FILE.exists() else set()
new = [t for t in items if t["recordType"] == "tender" and t["id"] not in seen]
new.sort(key=lambda t: t.get("deadlineDate") or "9999")

if new:
    rows = "".join(
        f"<tr><td><a href='{escape(t['sourceUrl'] or '')}'>{escape(t['title'] or '')}</a></td>"
        f"<td>{escape(t['buyerName'] or '')} ({t['buyerCountry']})</td>"
        f"<td>{t['valueAmount'] or 'not stated'} {t['valueCurrency'] or ''}</td>"
        f"<td>{t['deadlineDate'] or 'not stated'}</td></tr>"
        for t in new
    )
    credits = "<br>".join(sorted({escape(t["attribution"]) for t in new if t.get("attribution")}))
    msg = EmailMessage()
    msg["Subject"] = f"{len(new)} new public tenders"
    msg["From"] = os.environ["MAIL_FROM"]
    msg["To"] = os.environ["MAIL_TO"]
    msg.set_content(f"{len(new)} new tenders. Open this email as HTML to see the table.")
    msg.add_alternative(
        f"<table><tr><th>Tender</th><th>Buyer</th><th>Value</th><th>Deadline</th></tr>{rows}</table>"
        f"<p style='color:#666;font-size:12px'>{credits}</p>",
        subtype="html",
    )
    with smtplib.SMTP_SSL(os.environ["SMTP_HOST"], 465) as smtp:
        smtp.login(os.environ["SMTP_USER"], os.environ["SMTP_PASSWORD"])
        smtp.send_message(msg)

SEEN_FILE.write_text(json.dumps(sorted(seen | {t["id"] for t in new})))
print(f"{len(new)} new of {len(items)} returned")
```

### Step 5: Run it every morning

Any scheduler works. With cron on a server:

```
0 7 * * * cd /opt/tenders && APIFY_TOKEN=... MAIL_FROM=... MAIL_TO=... SMTP_HOST=... SMTP_USER=... SMTP_PASSWORD=... /usr/bin/python3 tenders.py
```

A scheduled GitHub Actions workflow also works if you commit `seen_tenders.json` back, or store it as a cache.

If you'd rather not run anything, save the search as a task in Apify Console and give it a schedule there. You then get the results in Apify's dataset each day instead of by email. If you use n8n, the same flow is Schedule, HTTP Request (the URL above), a Remove Duplicates node set to "items processed in previous executions" on `id`, then a Send Email node.

## Honest limits

- **Open tenders only.** Contract awards, planning notices and cancellations are left out, so this is not a tool for spend analysis.
- **No translation.** Titles and descriptions come as published. Use local-language keywords.
- **Keyword matching differs by source.** TED uses its own word search. For the UK, whole words are matched.
- **Values are often missing.** Many notices state no value, amounts are shown as published and never converted, and some buyers enter placeholders such as 1.
- **UK searches over long date ranges are slow.** The UK portals can't be searched by keyword, so the tool reads through their notices. A daily 3-day window is fast; a 90-day backfill with rare keywords can take several minutes, which is longer than the 300-second synchronous endpoint waits. Use a normal run for backfills.
- **UK duplicates.** A tender posted on both UK portals is returned once, usually in its Find a Tender version, when the buyer, a shared reference number or a close match on deadline, value and title shows it's the same notice. Copies that differ in one of these come through twice.
- **If a portal is down**, you get the other portals' results plus an error item naming the missing source. The script above prints it.
- **Below-threshold national portals** are not included.
- **Licence:** TED data is © European Union, reused under Commission Decision 2011/833/EU; the UK data is under the Open Government Licence v3.0. Each record carries an `attribution` line. Keep it if you republish the data.

## Price

You pay per tender returned: $0.95 per 1,000 tenders on Apify's free plan, less on paid plans ($0.665 per 1,000 at the lowest tier), plus a start fee of $0.00005 per run. Error items are not charged. A daily run that returns 50 tenders costs about $0.05, or about $1.50 a month.

---

I built this tool.
