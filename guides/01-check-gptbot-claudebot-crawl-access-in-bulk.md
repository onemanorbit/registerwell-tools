---
title: "How to check if GPTBot and ClaudeBot can crawl your site (in bulk)"
author: Register Well
tags: [seo, robots-txt, ai-crawlers, python]
---

# How to check if GPTBot and ClaudeBot can crawl your site (in bulk)

*By Register Well*

You may have a reason to let AI crawlers in (you want to show up in ChatGPT or Claude answers) or a reason to keep them out (you don't want your content used for training). Either way, the first step is the same: find out what your `robots.txt` actually says to each of them, on the pages that matter.

That sounds like a one-minute job. It is, for one page of one site. It isn't for 300 client pages, or 50 competitor domains, or a site whose `robots.txt` was last touched by three different plugins. This guide covers the manual check first, then a way to do it in bulk.

## 1. Know which crawler does what

"AI crawler" covers several different bots, and blocking one is not the same as blocking another. The ones most people care about:

| Owner | Name in robots.txt | What it is for |
|---|---|---|
| OpenAI | `GPTBot` | Collecting data for model training |
| OpenAI | `OAI-SearchBot` | Search results inside ChatGPT |
| OpenAI | `ChatGPT-User` | Pages fetched when a user asks ChatGPT to open them |
| Anthropic | `ClaudeBot` | Collecting data for model training |
| Anthropic | `Claude-SearchBot` | Search results inside Claude |
| Anthropic | `Claude-User` | Pages fetched when a user asks Claude to open them |
| Perplexity | `PerplexityBot`, `Perplexity-User` | Search index, and fetches on a user's request |
| Google | `Google-Extended` | Not a separate crawler. A robots.txt token that controls whether content Googlebot already fetches may be used for Gemini. Blocking it does not affect Google Search. |
| Apple | `Applebot-Extended` | Same idea as Google-Extended, for Apple's AI training |
| Common Crawl | `CCBot` | Open web archive that many AI datasets are built from |

The practical point: a common policy is "block training, allow search and user requests". In robots.txt that means blocking `GPTBot` and `ClaudeBot` while leaving `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot` and `Claude-User` alone. Many sites that wanted that result block all of them by accident with a `User-agent: *` rule, or allow all of them by accident because a plugin regenerated the file.

## 2. Check one page by hand

Fetch the file:

```bash
curl -s https://www.example.com/robots.txt
```

Then read it with two rules from the robots.txt standard (RFC 9309) in mind:

1. **A crawler obeys only the most specific group that names it.** If there is a `User-agent: GPTBot` group, GPTBot ignores the `User-agent: *` group completely, including any `Disallow` lines in it. If there is no group naming it, it follows `*`.
2. **Within that group, the longest matching path wins.** `Allow: /blog/` beats `Disallow: /` for `/blog/post-1`.

Two less known rules that cause real surprises:

- If `/robots.txt` returns a **5xx error** or can't be reached, the standard says crawlers should treat the whole site as **disallowed**. A broken robots.txt can quietly block everyone.
- If it returns a **4xx** (for example 404), crawlers may treat the site as **fully allowed**.

For a quick script, Python's standard library has a parser:

```python
from urllib.robotparser import RobotFileParser

rp = RobotFileParser("https://www.example.com/robots.txt")
rp.read()
for bot in ["GPTBot", "OAI-SearchBot", "ChatGPT-User", "ClaudeBot", "Claude-SearchBot", "Claude-User"]:
    print(bot, rp.can_fetch(bot, "https://www.example.com/pricing"))
```

Be careful with it. `urllib.robotparser` is older and simpler than RFC 9309: it applies the first matching rule in file order rather than the longest one, and it does not understand `*` and `$` wildcards inside paths. On files that use wildcards or mix `Allow` and `Disallow`, it can give the wrong answer.

## 3. Check hundreds of pages at once

Once you need more than a few sites, the work is: download every robots.txt, parse it correctly for 15+ user agents, apply it to each page path, and put the answers in one table. I packaged that as an Apify Actor, [AI Crawler Checker: GPTBot, ClaudeBot + SEO Audit](https://apify.com/registerwell/website-seo-ai-check). It takes a list of page addresses and returns one record per page with the verdict for 17 crawlers, plus whether the site has an `llms.txt` file and a basic on-page SEO check.

It applies the RFC 9309 rules from step 2: the most specific group, the longest matching path, and `*` and `$` wildcards. If a site's robots.txt returns a server error, you get an error item for that site's pages rather than a guess.

### The input

One field, `urls`, with up to 5,000 page addresses per run:

```json
{
  "urls": [
    "www.python.org",
    "https://www.w3.org/standards/",
    "https://www.example.com/pricing"
  ]
}
```

Each line is one page. It does not follow links, so if you want a whole site, paste the URLs from its sitemap.

### Run it with curl

You need an Apify account (the free plan includes $5 of usage a month) and your API token from Apify Console > Settings > API & Integrations.

```bash
export APIFY_TOKEN=your_token_here

curl -s -X POST \
  "https://api.apify.com/v2/acts/registerwell~website-seo-ai-check/run-sync-get-dataset-items?timeout=300" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["www.python.org", "https://www.w3.org/standards/"]}' \
  > results.json
```

`run-sync-get-dataset-items` starts the run, waits for it and returns the results in one call. The synchronous endpoint waits at most 300 seconds, so for thousands of pages start a normal run instead (`POST /v2/acts/registerwell~website-seo-ai-check/runs`) and fetch the dataset when it finishes.

### The output

This is a real record for python.org, read on 25 December 2026, shortened to the crawler fields:

```json
{
  "recordType": "page",
  "url": "https://www.python.org/",
  "isIndexable": true,
  "crawlersAllowed": [
    "Googlebot", "Bingbot", "OAI-SearchBot", "ChatGPT-User", "GPTBot",
    "Claude-SearchBot", "Claude-User", "ClaudeBot", "PerplexityBot",
    "Perplexity-User", "Google-Extended", "Applebot-Extended",
    "meta-externalagent", "Amazonbot", "DuckAssistBot", "Bytespider", "CCBot"
  ],
  "crawlersBlocked": [],
  "crawlers": [
    { "name": "Googlebot", "owner": "Google", "use": "search", "allowed": true, "namedInRobotsTxt": false },
    { "name": "Bingbot", "owner": "Microsoft", "use": "search", "allowed": true, "namedInRobotsTxt": false }
  ],
  "hasLlmsTxt": false,
  "sitemaps": [],
  "findings": [
    { "code": "H1_SEVERAL", "severity": "notice", "message": "The page has 5 main headings (H1)." },
    { "code": "CANONICAL_MISSING", "severity": "notice", "message": "The page names no canonical address." },
    { "code": "SITEMAP_MISSING", "severity": "notice", "message": "No sitemap was found in robots.txt or at /sitemap.xml." }
  ]
}
```

The fields to look at:

- `crawlersBlocked`: which of the 17 crawlers robots.txt keeps away from this page.
- `crawlers[].use`: `search`, `ai_search`, `ai_user_request` or `ai_training`, so you can tell a training block from a search block.
- `crawlers[].namedInRobotsTxt`: `true` when the file has a group for that bot by name, `false` when the verdict comes from the `*` group. This is how you spot an accidental block.

Blocking a training crawler is reported only as a notice, because it is a reasonable choice. Blocking an AI search crawler is reported as a warning, because the page may then be missing from AI answers.

### Turn it into a table

```bash
jq -r '.[] | select(.recordType == "page")
  | [.url, (.crawlersBlocked | join(" ")), .hasLlmsTxt]
  | @csv' results.json
```

Or in Python, with a filter for the case most people want to catch, AI search crawlers blocked:

```python
import os
import requests

ACTOR = "registerwell~website-seo-ai-check"
resp = requests.post(
    f"https://api.apify.com/v2/acts/{ACTOR}/run-sync-get-dataset-items",
    params={"timeout": 300},
    headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
    json={"urls": [line.strip() for line in open("pages.txt") if line.strip()]},
    timeout=320,
)
resp.raise_for_status()

for page in resp.json():
    if page["recordType"] != "page":
        print("could not check", page.get("id"), page.get("errorCode"))
        continue
    search_blocked = [c["name"] for c in page["crawlers"] if c["use"] == "ai_search" and not c["allowed"]]
    if search_blocked:
        print(page["url"], "blocks AI search:", ", ".join(search_blocked))
```

## 4. Fixing what you find

To block training but keep AI search and user requests, put named groups in robots.txt:

```
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: *
Allow: /
```

Because each bot obeys only its own group, the `*` group no longer applies to the four named ones, and everything else, including `OAI-SearchBot` and `Claude-SearchBot`, follows `*`. Run the check again after you deploy the change.

## Honest limits

- **It reads robots.txt rules, nothing else.** A firewall or CDN setting (for example a "block AI bots" switch) can still block a crawler that robots.txt allows, and some crawlers don't follow the rules. To see what really reached you, check your server logs.
- **No JavaScript.** Pages whose content is loaded by scripts come back with `CONTENT_NEEDS_BROWSER` and no SEO findings. The robots.txt verdict doesn't depend on that, but the SEO part does.
- **Pages that robots.txt closes to general crawlers are not read.** The tool follows robots.txt itself.
- **No proxies, no captcha solving.** Sites that refuse automated visitors return an error item.
- **`llms.txt` is only detected, not judged.** It is a proposed convention, and whether any given AI system reads it is up to that system.
- **It doesn't crawl.** It checks the pages you list, up to 5,000 per run.

## Price

You pay per page checked: $3.00 per 1,000 pages on Apify's free plan, less on paid plans ($2.10 per 1,000 at the lowest tier), plus a start fee of $0.00005 per run. Pages that fail are not charged. A check of 200 pages costs about $0.60.

---

I built this tool.
