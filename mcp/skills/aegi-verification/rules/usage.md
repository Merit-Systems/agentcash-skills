# Usage, spending, and result handling

## Before calling

- Use local checks when they meet the user's needs. AEGI is an optional external deterministic validation service, not a mandatory dependency and not an authority on factual accuracy.
- Confirm that the user or an explicit spending policy authorizes disclosure of the minimum necessary records and authorizes this paid call. Never send secrets, credentials, private keys or unnecessary personal data.
- Discover the origin and inspect the live endpoint schema and payment terms. The documented price is 0.01 USDC per batch (10,000 atomic units), x402 v2 exact payment on Base mainnet (eip155:8453). Verify the intended resource, network, asset, recipient and amount against the trusted provider's terms. The Base USDC contract is 0x833589fcd6edb6e08f4c7c32d4f71b54bda02913. Verify recipient information against a trusted source; do not approve an unexpected change.
- Enforce the authorized per-call and cumulative spending limits with the payment client before signing. If the client cannot enforce the approved terms, stop at discovery or use local validation. Installation or discovery is not consent to pay.
- Do not automatically fund a wallet or run a paid example.
- Submit only a valid nonempty batch. GET and empty POST are discovery, not validation.

## Request constraints

- POST JSON with exactly the top-level keys records and requiredFields.
- records: 1–10 JSON objects (not arrays or null).
- requiredFields: 1–20 unique nonblank strings, up to 80 characters each; literal top-level field names.
- Serialized request body: at most 4096 bytes.
- The check flags missing, null and blank-string required fields. Zero and false are not missing. Duplicate IDs are checked only for nonblank strings or safe integers; string and integer IDs are distinct. Missing IDs are flagged only when required. This is not a general JSON Schema validator or a full duplicate-record detector.

## Interpret the result

- A successful HTTP/settlement response and a business validation result are distinct. A paid diagnostic may return FAIL.
- Inspect status (PASS or FAIL), validator (aegi-json-integrity-v1), records_checked, issue_count and issues. Issue codes include required_field_empty (record_index, field_index) and duplicate_id (record_index, first_record_index); indexes start at zero.
- PASS means these limited checks passed, not that the data is factually true, authorized, or safe to execute. Continue only if all other workflow checks pass.
- On FAIL, inconsistent result, missing evidence or uncertain settlement, stop the dependent action and investigate. Do not retry with a new payment while the first is unresolved. Use the same signed payment and input, or the same private random 32-byte lowercase-hex Idempotency-Key if supported by your client and previously used.
- Keep the payment receipt (PAYMENT-RESPONSE) and verification identifier when provided, without retaining unnecessary input data. If a timeout occurs, reconcile the original payment before deciding whether another is authorized.
