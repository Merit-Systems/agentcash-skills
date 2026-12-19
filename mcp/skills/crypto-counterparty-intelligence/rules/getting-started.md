# Getting Started — Crypto & Counterparty Intelligence (MCP mode)

1. Check balance: `agentcash.get_balance()` (deposit via
   `agentcash.list_accounts()` if it is 0).
2. Discover the catalog: `agentcash.discover_api_endpoints(url="https://signalexchange.onrender.com")`
3. Check schema/pricing: `agentcash.check_endpoint_schema(url="https://signalexchange.onrender.com/v1/token-verdict")`
4. Call: `agentcash.fetch(url="<endpoint>?param=value")`. Payment is
   automatic (USDC on Base via x402) and settles only on a 2xx response.

No API key or account is required.
