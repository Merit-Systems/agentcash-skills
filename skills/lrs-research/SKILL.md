---
name: lrs-research
description: Extract native tables from public financial PDFs, find recent SEC filings by CIK, and collect source-linked evidence about public company domains and websites with LRS Interactive's x402 API.
---

# Financial PDF and public company research

Use this workflow when the buyer already has a public PDF URL, an SEC CIK, or a company domain. Ask for the missing identifier when it cannot be established from public sources. Keep the user's chosen provider and spending limits.

## Choose the smallest useful request

All routes are POST on `https://api.lrsinteractive.co`. These are reference prices in USDC on Base mainnet. Verify the live quote before paying.

| Buyer task | Route | Price | Input |
| --- | --- | ---: | --- |
| Extract native financial table rows | `/v1/document/tables` | 0.008 | `{"url":"https://www.federalreserve.gov/publications/files/balance_sheet_developments_report_202412.pdf"}` |
| Find recent SEC filings | `/v1/company/filings` | 0.006 | `{"cik":"320193","limit":3}` |
| Enrich a domain with DNS, RDAP and homepage evidence | `/v1/domain/report` | 0.009 | `{"domain":"example.com"}` |
| Read public homepage company metadata | `/v1/domain/company-site` | 0.005 | `{"domain":"example.com"}` |
| Inspect declared website technology hints | `/v1/domain/technology` | 0.004 | `{"domain":"example.com"}` |
| Capture or compare a homepage fingerprint | `/v1/domain/site-change` | 0.003 | `{"domain":"example.com"}` |

## Quote and authorize

Use the AgentCash check instructions for your environment. Confirm the request contract against [live OpenAPI](https://api.lrsinteractive.co/openapi.json). For an exact-input unsigned quote, POST the intended JSON without payment or recovery credentials. An HTTP 402 with a `PAYMENT-REQUIRED` header is expected. Check the decoded requirements for x402 v2, exact Base mainnet USDC, the intended resource and seller, and an amount within the buyer's budget. An unexpected quote needs review before any paid call.

```sh
curl -i https://api.lrsinteractive.co/v1/document/tables \
  -H 'Content-Type: application/json' \
  --data '{"url":"https://www.federalreserve.gov/publications/files/balance_sheet_developments_report_202412.pdf"}'
```

Use the paid AgentCash call only with explicit buyer authorization covering the requested work and the accepted quote. If the paid response is interrupted, reconcile the receipt or use the documented result-recovery procedure before attempting another payment. Keep recovery credentials private.

In CLI mode, inspect the route with `npx agentcash@latest check <url>` and, after authorization, use `npx agentcash@latest fetch <url> -m POST -b '<json>'`. In MCP mode, use `agentcash.check_endpoint_schema` to inspect the endpoint and `agentcash.fetch` with `method="POST"` and the JSON object as `body`. Use the unsigned request above to confirm exact-input payment terms.

## Use the evidence

- **Financial PDF:** Read `pages[].tables[].rows` and carry forward the page number, source URL, and document SHA-256. Verify units, signs, and totals against the original. Extraction is heuristic and covers the first ten pages and up to twenty tables. Scanned pages require OCR separately.
- **SEC due diligence:** Preserve form type, filed date, accession number, and SEC index link. The response is a recent feed of up to twenty filings, without form filtering or historical archive search. Follow the SEC link for original evidence. If an issuer publishes a public PDF with a relevant native table, confirm the document and budget before calling the PDF route.
- **Supplier or lead research:** Preserve source-specific statuses in the bundled report. Missing or unavailable sources require a partial result. Homepage metadata is site-declared, and headers and generator tags are hints. Avoid inferring verified company identity, personal contacts, or a complete technology inventory.
- **Homepage monitoring:** Save the returned fingerprint and version on the buyer's side. On later checks pass the saved value as `previous_fingerprint`. The initial `changed` value is null. Checks cover normalized static homepage content and provide no historical storage, visual diff, or JavaScript rendering.
