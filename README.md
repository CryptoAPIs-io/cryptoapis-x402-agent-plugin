# x402 — a Claude Code plugin

**[x402](https://x402.org) payments for AI agents — both sides of the transaction.**

One plugin, two roles:

- 💸 **BUY** — give your agent the **`x402_pay`** tool: fetch a URL, and if it responds `402 Payment
  Required`, pay it automatically (signing **locally**, non-custodially) and return the paid response.
- 🏷️ **SELL** — a skill that helps you **integrate the CryptoAPIs x402 merchant SDK** into your own
  Express/Hono/Next app, so your API can charge callers per request.

The plugin picks the right side from what you ask — "pay for this endpoint" (buyer) vs. "add payment to my
API" (merchant).

On **Solana** neither side has to deal with token accounts: an SPL token normally needs an associated
token account (ATA) on the recipient before it can arrive, and the CryptoAPIs facilitator creates that
account during settlement and pays its rent. A merchant can use a brand-new Solana address with no SOL
as `payTo`, and a buyer can pay one, with no setup step on either side.

> Built on standard MCP (`@cryptoapis-io/mcp-x402-pay`) + the merchant SDK
> (`@cryptoapis-io/x402-merchant-sdk`), so the capability works in any MCP-capable agent (Cursor, Codex, …)
> and any Node app too.

---

## Install

```
/plugin marketplace add CryptoAPIs-io/cryptoapis-x402-agent-plugin
/plugin install x402
```

---

## Buying — pay for x402 endpoints

Set your buyer credentials once (they stay out of chat + tool logs):

```bash
export CRYPTOAPIS_API_KEY="…"     # CryptoAPIs API key with the x402 product enabled
export X402_WALLET_ID="…"         # wallet RECORD id from POST /wallets (a registry _id, NOT the chain address)
export X402_PRIVATE_KEY="0x…"     # that wallet's EVM key — signs locally, never sent
```

Paying on a **non-EVM chain** (Solana / Tron / UTXO / Kaspa / XRP)? Set the matching secret the same way,
so it's read from the environment and never passed as a (logged) tool argument:

```bash
export X402_SVM_SECRET="…"        # Solana secret key (base58, 64-byte keypair secret)
export X402_TRON_KEY="…"          # Tron private key (hex; falls back to X402_PRIVATE_KEY — same curve)
export X402_UTXO_WIF="…"          # UTXO WIF (bitcoin/ltc/doge/dash/bch/zcash)
export X402_KASPA_KEY="…"         # Kaspa private key (hex, 32 bytes)
export X402_XRP_SEED="…"          # XRP seed (base58, s…)
```

You only need the secret(s) for the chain(s) you actually pay on — unset ones are simply ignored.

Then just ask:

> **You:** Fetch `https://api.example.com/premium` for me.
> **Agent:** That endpoint costs $0.01 USDC on Base — pay it? **You:** Yes. → *(pays, returns the data + tx)*

**Guardrails** (the `x402-pay` skill enforces): confirm before non-trivial payments, a `maxAmount` hard
cap, `allowedNetworks` restriction, never-loop, and a settlement receipt on every paid call. **Non-custodial** — your key signs locally; the CryptoAPIs facilitator settles.

The USDC payment comes from your wallet; a small flat fee per payment is taken from
your CryptoAPIs Crypto Balance — no plan needed, and testnets are free up to a daily limit.

---

## Selling — charge for your API

Ask the agent to add payment to your API and it writes the integration using
`@cryptoapis-io/x402-merchant-sdk` (Express / Hono / Next.js):

> **You:** Add a $0.01 USDC paywall to my `/premium` Express route.
> **Agent:** *(installs the SDK, wires `paymentMiddleware`, sets the price, guides env setup)*

The merchant SDK is **non-custodial** (never holds keys) and **zero-dependency**. You'll need a CryptoAPIs
API key with the x402 product enabled and a receiving address. Settlement fees are paid from your
Crypto Balance — no plan needed, and testnets are free up to a daily limit.

---

## Discovery — what the facilitator can do, before you commit

Two facilitator endpoints are **public** (no API key), so an agent can inspect capabilities before any
onboarding:

```bash
# What can it settle? kinds + implemented extensions + public signer addresses
curl https://ai.cryptoapis.io/x402/merchant/supported

# What is already for sale behind it? (the x402 "Bazaar", spec §8)
curl 'https://ai.cryptoapis.io/x402/merchant/discovery/resources?type=http&limit=20'
```

`signers` is keyed by CAIP-2 **namespace pattern** (`eip155:*`, `solana:*`) — one signer pool per family,
not per chain. A namespace with an empty array is served *broadcast-only*: the buyer signs and pays their
own fee.

Failure reasons from `/verify` and `/settle` are the
[x402 v2 §9](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) **standard codes**,
so an agent can branch on them portably. Refusals the spec does not model (AML, travel rule, a
not-enabled asset) still return a standard code, with the precise cause in `invalidDetail`/`errorDetail`.

---

## What's inside

| Component | Side | What it does |
|---|---|---|
| `x402_pay` tool (MCP) | buyer | fetch → on 402, authorize + sign locally + retry → paid response |
| `x402-pay` skill | buyer | when to pay, spending guardrails, wallet setup, safety model |
| `x402-accept` skill | merchant | integrate the merchant SDK into your app to charge for endpoints |

## Related

- [`@cryptoapis-io/mcp-x402-pay`](https://www.npmjs.com/package/@cryptoapis-io/mcp-x402-pay) — the MCP server (buyer tool).
- [`@cryptoapis-io/x402-buyer-sdk`](https://www.npmjs.com/package/@cryptoapis-io/x402-buyer-sdk) — buyer capability as an npm SDK (apps + other agent frameworks).
- [`@cryptoapis-io/x402-merchant-sdk`](https://www.npmjs.com/package/@cryptoapis-io/x402-merchant-sdk) — the merchant SDK the sell skill integrates.
- [CryptoAPIs docs](https://developers.cryptoapis.io) · [x402 protocol](https://x402.org)

## License

MIT © Crypto APIs, Inc.
