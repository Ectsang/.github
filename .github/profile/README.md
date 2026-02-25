# Good Meta

**x402 integrations for API infrastructure.**

We wire agent-native payments into APIs so autonomous agents can pay per-request — no accounts, no API keys, no humans in the loop.

```bash
# What a 402 looks like
curl -s https://demo.goodmeta.co/search | jq .
{
  "x402Version": 1,
  "error": "Payment Required",
  "accepts": [{
    "scheme": "exact",
    "network": "eip155:8453",
    "maxAmountRequired": "1000",
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
  }]
}
```

---

### What we ship

| Integration | Stack | Status |
|-------------|-------|--------|
| [Zuplo inbound policy](https://github.com/goodmeta/x402-integrations/tree/main/zuplo) | TypeScript · Cloudflare Workers | ✅ Production |
| [Tavily search x402](https://github.com/goodmeta/x402-integrations/tree/main/examples/tavily-search) | Cloudflare Workers | ✅ |
| [E2B sandbox x402](https://github.com/goodmeta/x402-integrations/tree/main/examples/e2b-sandbox) | Cloudflare Workers | ✅ |
| [Exa search x402](https://github.com/goodmeta/x402-integrations/tree/main/examples/exa-search) | Cloudflare Workers | ✅ |
| Cloudflare Worker middleware | TypeScript | 🔨 |
| MCP server payment gating | TypeScript | 🔨 |

---

### Live demo

[demo.goodmeta.co/search](https://demo.goodmeta.co/search) — a real x402-gated endpoint. Pay 0.001 USDC on Base, get search results. No account needed.

---

### The pattern

Every integration follows the same three steps:

1. **Check** for `X-PAYMENT` header — missing returns `402` with USDC payment requirements
2. **Verify** the signed authorization with an x402 facilitator
3. **Pass through** to the underlying API

The agent never creates an account. It sees the 402, signs an EIP-3009 authorization, retries. Done.

---

[goodmeta.co](https://goodmeta.co) · [hello@goodmeta.co](mailto:hello@goodmeta.co)
