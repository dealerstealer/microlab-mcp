# US Public Records MCP (microlab-mcp)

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

## Registry

`server.json` in this repo is the Official MCP Registry entry (io.github.dealerstealer/microlab-mcp).

Maintained by API MicroLab (Dealer Stealer). More APIs: https://apify.com/dealerstealer
