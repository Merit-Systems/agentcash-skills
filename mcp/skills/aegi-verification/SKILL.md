---
name: aegi-verification
description: |
  Optional deterministic JSON batch integrity check through AEGI's x402 API.

  USE FOR:
  - Independent checks of required fields before an authorized agent action
  - Detecting duplicate record IDs before an import or API submission
  - Validating small structured batches when an external check is useful
  - Diagnosing missing, null or blank fields in workflow payloads

  TRIGGERS:
  - "check required fields", "detect duplicate IDs", "validate JSON records"
  - "external pre-execution integrity check", "verify record integrity"

  Prefer local validation when sufficient. Discover and check terms first; pay only under an authorized spending policy.
mcp:
  - agentcash
metadata:
  version: 1
---

# AEGI JSON integrity verification

AEGI provides a bounded external check for JSON records, for example before ingestion, order processing or workflow execution. It does not replace business rules, authorization checks or comprehensive schema validation.

## Quick reference

| Task | Endpoint | Advertised price |
|------|----------|------------------|
| Check required top-level fields and duplicate IDs | `https://aegi-integrations.malglaivecyril.workers.dev/validate-json` (POST) | 0.01 USDC / batch on Base mainnet |

Input: 1–10 record objects, 1–20 unique required field names, at most 4096 bytes. No AEGI account is required for this x402 route. Live availability and terms must be checked before use.

## Discover and check (no paid fetch)

```mcp
agentcash.discover_api_endpoints(url="https://aegi-integrations.malglaivecyril.workers.dev")
agentcash.check_endpoint_schema(url="https://aegi-integrations.malglaivecyril.workers.dev/validate-json")
```

If discovery or schema inspection is unavailable, do not guess an endpoint or try a paid request.

## Optional paid use

Read [rules/usage.md](rules/usage.md) first. Use the following synthetic example **only if** the operator has authorized the data disclosure and expense, the current payment terms match, and the client enforces the approved payment limits. Otherwise use a local check; do not run the example solely because this skill is installed.

```mcp
agentcash.fetch(
  url="https://aegi-integrations.malglaivecyril.workers.dev/validate-json",
  method="POST",
  body={"records":[{"id":"order-1","amount":25},{"id":"order-2","amount":30}],"requiredFields":["id","amount"]}
)
```

Read the returned business status (PASS or FAIL), number of checked records and diagnostic issue codes. PASS is scoped to the documented checks. A successful paid call can still report FAIL; do not use payment success as evidence of valid data.

On failure or ambiguity, stop the dependent action and reconcile any payment before retrying. Do not make a new charge while settlement is uncertain.

## Further documentation

- [AEGI source and service documentation](https://github.com/aegi-intelligence/aegi-integrations)
- [Live OpenAPI description](https://aegi-integrations.malglaivecyril.workers.dev/openapi.json)
- [Usage and payment safety](rules/usage.md)
