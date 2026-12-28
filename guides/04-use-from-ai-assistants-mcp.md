# Use Register Well tools from AI assistants (MCP)

Five small data tools from Register Well can be used straight from an AI assistant (Claude, ChatGPT, Cursor, VS Code and other MCP clients). Each one is a remote MCP server hosted by Apify: paste the URL into your client as a custom connector and sign in with your Apify account when asked. You pay per result, with no subscription.

| Tool | What it does | MCP URL | Listing |
|---|---|---|---|
| Website Tech Stack Lookup | CMS, shop, analytics, ad pixels, payments, hosting, CDN and email provider of any website, with evidence | `https://mcp.apify.com/?tools=registerwell/website-tech-finder` | [Glama](https://glama.ai/mcp/connectors/io.github.onemanorbit/website-tech-finder) |
| AI Crawler Checker and SEO Audit | robots.txt rules for 17 search and AI crawlers (GPTBot, ClaudeBot, PerplexityBot and others), llms.txt and on-page SEO | `https://mcp.apify.com/?tools=registerwell/website-seo-ai-check` | [Glama](https://glama.ai/mcp/connectors/io.github.onemanorbit/website-seo-ai-check) |
| PDF to Text and Markdown | Clean Markdown or text from text-based PDFs, for RAG and AI pipelines | `https://mcp.apify.com/?tools=registerwell/pdf-to-text` | [Glama](https://glama.ai/mcp/connectors/io.github.onemanorbit/pdf-to-text) |
| Image to Text OCR | Text from images, screenshots and scanned PDFs in 14 languages, line by line with confidence | `https://mcp.apify.com/?tools=registerwell/image-to-text` | [Glama](https://glama.ai/mcp/connectors/io.github.onemanorbit/image-to-text) |
| EU and UK Public Tenders | Open tenders from TED, Find a Tender and Contracts Finder, filtered by country, keyword, CPV code, dates and value | `https://mcp.apify.com/?tools=registerwell/eu-uk-public-tenders` | [Glama](https://glama.ai/mcp/connectors/io.github.onemanorbit/eu-uk-public-tenders) |

## How to connect

1. In your AI client, add a custom connector (MCP server) and paste one of the URLs above. To load all five at once, use `https://mcp.apify.com/?tools=registerwell/website-tech-finder,registerwell/website-seo-ai-check,registerwell/pdf-to-text,registerwell/image-to-text,registerwell/eu-uk-public-tenders`.
2. Sign in to Apify when the client asks. Apify's free plan includes monthly usage credit.
3. Ask in plain words, for example "What CMS and analytics does example.com use?" or "Is GPTBot blocked on our pricing page?"

The tools are also in the official MCP Registry under `io.github.onemanorbit`, and their Apify Store pages are at [apify.com/registerwell](https://apify.com/registerwell). Code examples for the Apify API, Python and JavaScript are in the [GitHub repo](https://github.com/onemanorbit/registerwell-tools).

## Prices

Tech stack lookup $1.20 per 1,000 websites; AI crawler and SEO check $3 per 1,000 pages; PDF to text $2.40 per 1,000 PDFs; OCR $2.40 per 1,000 pages; tenders $0.95 per 1,000 tenders (Apify free-plan prices; paid plans are lower). Failed items are not charged.

I built these tools.
