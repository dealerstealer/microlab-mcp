# Micro-API Lab MCP servers (microlab-mcp)

Remote MCP servers that give AI agents clean JSON from official data and reliable computations. Nothing to install: connect by URL.

## 7 servers on MCPize (42 tools, free plan 50 calls/month, Pro $9/month)

Connect each as a remote MCP server (streamable HTTP) with header `Authorization: Bearer <your MCPize API key>`.

| Server | Tools | Endpoint |
|---|---|---|
| [US Public Records](https://mcpize.com/mcp/us-public-records-api-vin-recalls-sec-federal-register) | VIN decode, NHTSA/CPSC/FDA recalls, SEC filings, Federal Register | `https://us-public-records-api-vin-recalls-sec-federal-register.mcpize.run` |
| [AI Document Tools](https://mcpize.com/mcp/ai-document-tools-pdf-office-html-to-markdown-rag-chunking) | HTML/PDF/Office to Markdown, RAG chunking, language detection, near-duplicates | `https://ai-document-tools-pdf-office-html-to-markdown-rag-chunking.mcpize.run` |
| [Data Validation](https://mcpize.com/mcp/data-validation-toolkit-phone-vat-iban-tax-id-imei-barcode) | Phone, VAT, IBAN, tax ID, IMEI, barcode, US address, password strength | `https://data-validation-toolkit-phone-vat-iban-tax-id-imei-barcode.mcpize.run` |
| [Web & SEO Tools](https://mcpize.com/mcp/web-seo-tools-link-preview-url-status-rss-to-json-user-agent) | Page metadata / link preview, URL status, RSS to JSON, user-agent parser | `https://web-seo-tools-link-preview-url-status-rss-to-json-user-agent.mcpize.run` |
| [Auto Data Tools](https://mcpize.com/mcp/auto-data-tools-obd2-codes-car-shipping-cost-hail-history) | OBD2 trouble codes, US car shipping cost, hail storm history | `https://auto-data-tools-obd2-codes-car-shipping-cost-hail-history.mcpize.run` |
| [Geo & Time Tools](https://mcpize.com/mcp/geo-time-tools-zip-distance-cities-airports-business-days) | ZIP distance/radius, cities, reverse geocode, airports, business days, holidays, units | `https://geo-time-tools-zip-distance-cities-airports-business-days.mcpize.run` |
| [Text & Test Data](https://mcpize.com/mcp/text-test-data-tools-mock-data-cleaning-sentiment-profanity) | Mock data, CSV/JSON cleaning, company names, gender by name, sentiment, profanity, subtitles | `https://text-test-data-tools-mock-data-cleaning-sentiment-profanity.mcpize.run` |

All 8 entries (`server*.json`) are published to the Official MCP Registry under `io.github.dealerstealer/*` by the GitHub Action in this repo.

---

## Pay-per-result option on Apify (US Public Records)

Remote MCP server that gives AI agents clean JSON from official US government sources. No scraping fragility, nothing to install.

## Tools (one per Apify Actor)

**VIN Report** - decode a VIN with NHTSA vPIC: specs, open safety recalls and a complaints summary.

**SEC Company Report** - insider trades (Form 4), recent 8-K events and key financials for a company.

**Product Recalls Search** - CPSC and FDA (food, drugs, devices) recalls by keyword.

**NHTSA Recall Feed** - new US vehicle, tire and child-seat recalls since a date.

**Federal Register Watch** - new US rules and notices by keyword.

## Connect

Endpoint (streamable HTTP):

`https://mcp.apify.com/?tools=dealerstealer/vin-report-specs-recalls-complaints-nhtsa,dealerstealer/sec-company-report-insider-trades-8-k-events-financials,dealerstealer/product-recalls-search-cpsc-fda-food-drugs-devices,dealerstealer/nhtsa-recall-feed-new-us-vehicle-tire-child-seat-recalls,dealerstealer/federal-register-watch-new-us-rules-notices-by-keyword`

Header: `Authorization: Bearer <your Apify API token>` (free account at apify.com).

In Claude, Cursor or VS Code add it as a remote MCP server with that URL and header.

## Pricing

Pay per result through Apify, from $0.002 per record. Errors and bad input are free. No subscription.

## Use cases

Car dealers and buyers checking a used car before purchase. Compliance teams watching for new federal rules. Analysts tracking insider buying and 8-K events. Retailers monitoring product recalls.

Maintained by API MicroLab (Dealer Stealer). More APIs: https://apify.com/dealerstealer
