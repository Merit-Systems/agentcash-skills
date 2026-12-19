# Getting Started — Crypto & Counterparty Intelligence

1. Check your AgentCash wallet balance: `npx agentcash@latest balance`
   (fund with `npx agentcash@latest fund` if it is 0).
2. Discover the origin's full catalog (42 endpoints, live prices):
   `npx agentcash@latest discover https://signalexchange.onrender.com`
3. Check a specific endpoint's schema/pricing before calling:
   `npx agentcash@latest check 'https://signalexchange.onrender.com/v1/token-verdict'`
4. Call with `npx agentcash@latest fetch '<url>?param=value'`. Payment is
   automatic (USDC on Base via x402) and settles only on a 2xx response.

No API key or account is required. To persist this origin as a lightweight
skill in your own project: `npx agentcash@latest add https://signalexchange.onrender.com`
