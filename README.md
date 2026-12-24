# RecallGuard MCP Server (`recallguard-mcp`)

Deterministic North American product-recall and automotive VIN screening against **54,000+ records, rebuilt daily** (US CPSC, US FDA, and Health Canada/CFIA/Transport Canada), with native `x402 v2` micropayments on Base Mainnet (`USDC`) and Stripe human checkout.

[![Glama Grade A](https://glama.ai/mcp/connectors/com.nanoempireai/recallguard/badges/score.svg)](https://glama.ai/mcp/connectors/com.nanoempireai/recallguard)
[![ServerDex Grade A](https://img.shields.io/badge/ServerDex-Grade%20A-16a34a?style=flat-square)](https://serverdex.io/server/com-nanoempireai-recallguard)
[![License: MIT](https://img.shields.io/badge/license-MIT-64748b?style=flat-square)](LICENSE)

**Need a human-ready audit today?** [Order a Recall Compliance Report ($30 USD)](https://www.nanoempireai.com/guides/check-product-recall-by-upc?ref=github) · Continuous Merchant Shield (`$99 CAD/mo`) · Wholesale Data License (`$2,400 USD/yr`) · `rob@nanoempireai.com`

---

## 1. Connect Immediately (Hosted Streamable HTTP MCP)

No local build required. Connect Claude Desktop, Cursor, or any MCP client directly to our live Streamable HTTP endpoint (`11` tools, `v1.1.6`):

```json
{
  "mcpServers": {
    "recallguard": {
      "type": "streamable-http",
      "url": "https://www.nanoempireai.com/api/mcp"
    }
  }
}
```

### 10-Second Live Verification
```bash
# Free pre-purchase recall check (1-10 items, $0.00)
curl -s -X POST https://recallguard.nanoempireai.com/api/v1/guard \
  -H "Content-Type: application/json" \
  -d '{"items":[{"name":"Snuga Swing","brand":"Fisher-Price"}]}'
```

---

## 2. Live Pricing (`x402 v2` Base Mainnet USDC + Stripe)

- **Network:** Base Mainnet (`eip155:8453`) · **Asset:** USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Facilitators:** Coinbase CDP + PayAI (`https://facilitator.payai.network`)
- **Pay-To Treasury:** `0x90E23A7b6F6494A879d05DDC4278D0e55Dec1e01`

| Endpoint / Rail | Method | Price | Atomic Units (6 dec) | Description |
|---|---|---|---|---|
| `https://recallguard.nanoempireai.com/api/v1/guard` | `POST` | **Free (`$0.00`)** | `0` | Pre-checkout safety guardrail (1–10 items) + deterministic `spoken_summary` |
| `https://recallguard.nanoempireai.com/api/v1/feed` | `GET` | **`$0.005 USDC`** | `5000` | Normalized CPSC/FDA/Health Canada recall feed (`54,000+` records, rebuilt daily) |
| `https://recallguard.nanoempireai.com/api/v1/match` | `POST` | **`$0.01 USDC`** | `10000` | Exact SKU/UPC/GTIN & brand/model recall matching with SHA-256 receipts |
| `https://www.nanoempireai.com/api/vin/decode` | `POST` | **`$0.03 USDC`** | `30000` | 17-character NHTSA vPIC VIN decode + safety recall campaigns on record |

---

## 3. Machine-Readable Discovery Surfaces

- **LLM Index (`llms.txt`):** [`https://www.nanoempireai.com/llms.txt`](https://www.nanoempireai.com/llms.txt)
- **A2A Agent Card (`v1.9.1`) + JSON-RPC 2.0:** [`https://www.nanoempireai.com/.well-known/agent-card.json`](https://www.nanoempireai.com/.well-known/agent-card.json) · `POST https://www.nanoempireai.com/api/a2a`
- **Pinned Ed25519 JWKS:** [`https://www.nanoempireai.com/.well-known/jwks.json`](https://www.nanoempireai.com/.well-known/jwks.json)
- **Commercial Offers (`offers.json`):** [`https://www.nanoempireai.com/offers.json`](https://www.nanoempireai.com/offers.json)
- **OpenAPI 3.1 Spec:** [`https://www.nanoempireai.com/openapi.json`](https://www.nanoempireai.com/openapi.json)

---

## 4. Settlement Proof & Honest Volume Ledger

- **On-Chain Self-Test Proof (Base Mainnet Block `51961194`):** [`0x0581b819b2e5b481cbbcfb8fe81e6fe57a0d0ef9c6f8fc04952164761586da64`](https://basescan.org/tx/0x0581b819b2e5b481cbbcfb8fe81e6fe57a0d0ef9c6f8fc04952164761586da64)
- **Volume Disclosure:** `1` operator self-test settlement on Base Mainnet; `0` outside paying customers to date.
- **Safety Notice:** A no-match result indicates no active match in our 54,000+ record US/Canada corpus as of the daily build timestamp. It is not a safety clearance; always verify with the manufacturer.

---

## 5. License & Contact

- **License:** MIT · **100% non-custodial by design**
- **Contact:** Robert Lambert (`rob@nanoempireai.com`) · [`https://www.nanoempireai.com`](https://www.nanoempireai.com/?ref=github)
