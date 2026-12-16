---
name: x402-accept
description: Use this skill WHENEVER the user wants to ADD x402 payments to THEIR OWN API / server / app — i.e. to CHARGE callers for an endpoint. Treat "monetize my API", "add a paywall to this route", "charge for this endpoint", "accept x402/USDC payments", "make this endpoint paid", "put payment behind this route", "integrate the x402 merchant SDK", "gate this API with payment" as matches. This is the MERCHANT (seller) integration — you WRITE code that adds the `@cryptoapis-io/x402-merchant-sdk` middleware to their Express/Hono/Next app. NOT for PAYING for someone else's endpoint (that is the buyer side — the `x402-pay` skill + `x402_pay` tool).
disable-model-invocation: false
---

# Add x402 payments to an API (merchant side)

The user wants **their own** API to charge callers per request with x402, settled on-chain by the
CryptoAPIs facilitator. Your job is to **write the integration** using
**`@cryptoapis-io/x402-merchant-sdk`** — this is a code change, not a runtime action.

The SDK is **non-custodial** (it never holds keys or signs) and has **zero runtime dependencies**. It
returns a `402 Payment Required` with the price, verifies the buyer's payment via the facilitator, settles
it, then runs the handler.

## Steps

1. **Detect the framework** — check `package.json` / imports for `express`, `hono`, or `next`. The SDK
   ships an adapter for each (`/express`, `/hono`, `/next`) over the same core.
2. **Install:** `npm install @cryptoapis-io/x402-merchant-sdk`.
3. **Gather the two required inputs from the user** (ask if not provided):
   - a **CryptoAPIs API key with the x402 product enabled** → use via `process.env.CRYPTOAPIS_API_KEY`.
   - the **receiving address** (`payTo`) where funds land.
4. **Decide the price** per route: `network` (CAIP-2, e.g. `eip155:8453` = Base), `asset` (token
   contract — Base USDC is `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`), `amount` in **atomic units**
   (USDC 6-decimals → `"10000"` = $0.01). Confirm the price with the user.
5. **Wire the middleware** (patterns below), matching the codebase's existing style.
6. **Guide env setup + testing** — set `CRYPTOAPIS_API_KEY`; a caller with no payment gets a 402 + terms.

## Patterns (use the one matching the framework)

**Express**
```js
import { paymentMiddleware } from '@cryptoapis-io/x402-merchant-sdk/express';
const pay = paymentMiddleware({ apiKey: process.env.CRYPTOAPIS_API_KEY, payTo: '0xMerchant' });
const USDC_BASE = '0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913';
app.get('/premium',
  pay({ network: 'eip155:8453', asset: USDC_BASE, amount: '10000' }),
  (req, res) => res.json({ data: '…', paidBy: req.x402.payer }));  // req.x402 = { payer, settlement }
```

**Hono**
```js
import { paymentMiddleware } from '@cryptoapis-io/x402-merchant-sdk/hono';
const pay = paymentMiddleware({ apiKey: process.env.CRYPTOAPIS_API_KEY, payTo: '0xMerchant' });
app.get('/premium', pay({ network: 'eip155:8453', asset: USDC_BASE, amount: '10000' }),
  (c) => c.json({ paidBy: c.get('x402').payer }));
```

**Next.js (App Router)**
```js
import { withX402 } from '@cryptoapis-io/x402-merchant-sdk/next';
const pay = withX402({ apiKey: process.env.CRYPTOAPIS_API_KEY, payTo: '0xMerchant' });
export const GET = pay(
  { network: 'eip155:8453', asset: USDC_BASE, amount: '10000' },
  async (req, x402) => Response.json({ paidBy: x402.payer }));
```

**An MCP tool** (charging an AI agent, not an HTTP caller) — use the `/mcp` adapter:
```js
import { paymentTool } from '@cryptoapis-io/x402-merchant-sdk/mcp';
const pay = paymentTool({ apiKey, payTo });
server.registerTool('financial_analysis', schema, pay(
  'financial_analysis',
  { network: 'eip155:8453', asset: USDC_BASE, amount: '10000' },
  async (args) => ({ content: [{ type: 'text', text: analyse(args.ticker) }] })
));
```
Unpaid calls return a tool result with `isError: true` carrying the price; the agent pays and retries
with `_meta["x402/payment"]`, and the paid result carries the receipt in `_meta["x402/payment-response"]`.
**Reach for this whenever the thing being monetised is an MCP TOOL** — wrapping it in the Express
adapter instead would be wrong, since an agent never makes an HTTP request to it.

**Any framework** — use the core directly:
<!-- Verified against @cryptoapis-io/x402-merchant-sdk 0.5.0 at commit 685b12aecc58cfb6f12db7a11be65a585813882b (src/paymentGate.js runPaymentGate). -->
```js
import { createFacilitatorClient, runPaymentGate, buildPaymentRequirements } from '@cryptoapis-io/x402-merchant-sdk';
const facilitator = createFacilitatorClient({ apiKey });
const accepts = [buildPaymentRequirements({ network, asset, amount, payTo })];
// per request (Node lower-cases incoming header names):
const result = await runPaymentGate({
  paymentHeader: req.headers['x-payment'],           // v1 buyers send X-PAYMENT
  signatureHeader: req.headers['payment-signature'], // v2 buyers send PAYMENT-SIGNATURE; it wins when both arrive
  resource: { url: `https://${req.headers.host}${req.url}` }, // REQUIRED (x402 v2 §5.1.2): the gate throws without it
  accepts,
  facilitator,
});
// Copy EVERY result.headers entry onto the response, whatever the outcome: a 402 carries the challenge in
// the PAYMENT-REQUIRED header beside result.body (where a v2 buyer looks for it); a paid response carries
// the receipt in PAYMENT-RESPONSE.
for (const [name, value] of Object.entries(result.headers ?? {})) res.setHeader(name, value);
// result.outcome: 'payment-required' | 'paid' | 'invalid'  → respond accordingly
//   not 'paid' → send result.status + JSON result.body; 'paid' → run your handler (result.payer, result.settlement)
```

## Options + gotchas (get these right)

- **`payTo`** can default at `paymentMiddleware({ payTo })` and be overridden per route (`pay({ …, payTo })`).
- **Offer multiple assets/networks:** pass an ARRAY to `pay([...])` — it becomes the 402 `accepts` list.
- **`amount` is ATOMIC units**, not dollars. Don't write `1` for $1 USDC — it's `1000000` (6 decimals).
- **A facilitator/transport error is surfaced as an error** (`next(err)` in Express), **NOT** a 402 — the
  buyer did nothing wrong; don't map dependency failures to payment-required.
- **`settle: false`** verifies only (advisory, rare); default `true` verifies AND settles on-chain.
- **Solana `payTo` needs NO token-account setup.** An SPL token normally cannot reach a wallet until an
  associated token account (ATA) exists for that mint, so the usual advice is "create the ATA and fund
  the rent first". Do NOT tell the user to do that: the CryptoAPIs facilitator creates the ATA inside
  the settlement tx and pays its rent (it is the fee payer). A brand-new Solana address with no SOL
  works as `payTo`. Creation is idempotent, so an existing ATA costs nothing extra. (Automatic for
  buyers paying via CryptoAPIs; a third-party buyer hand-building its own tx must include the
  instruction itself — the facilitator accepts and funds it either way.)
- Non-custodial: never add key handling or a signer on the merchant side — the SDK doesn't sign.
- **Check chain support BEFORE writing the integration** — `facilitator.supported()` needs NO api key
  (the endpoint is public). It returns `{kinds, extensions, signers}`; confirm the user's target network
  is in `kinds` rather than discovering at runtime that it is not settleable.
- **Failure reasons are x402 v2 §9 STANDARD codes** (`invalid_exact_evm_payload_signature`,
  `insufficient_funds`, `invalid_network`, `invalid_transaction_state`, …), so any error handling you
  write is portable across x402 facilitators. Refusals the spec does not model — AML, the travel-rule
  cap, a not-enabled asset — return the standard `invalid_payment_requirements` PLUS an
  `invalidDetail`/`errorDetail` naming the real cause. **Branch on the standard code; log the detail.**
  Never branch on the detail: it is diagnostic, not a contract.
- **Settlement fees are paid from your Crypto Balance**, and a payment can be refused at verify or
  settle with its own reasons. The merchant SDK reports these to you through the `onRefusal` option
  with `result.detail` (the buyer only sees the reason):
  - `insufficient_crypto_balance` — top up the Crypto Balance; the refusal carries the available,
    on-hold and minimum or fee amounts.
  - `crypto_balance_unavailable` — the balance service could not be reached; try again later.
  - `testnet_daily_limit_reached` — the daily free testnet limit is used up.
  - `settlement_in_progress` — retry shortly.
  - `price_unavailable` — retry shortly.
  - `sanctioned_address` — the payment is refused; do not retry.

## After integrating

- Tell the user to set `CRYPTOAPIS_API_KEY` (an API key with the x402 product enabled).
- Point them at the buyer side to test paying it: the `x402_pay` tool / `x402-pay` skill in this same
  plugin, or `@cryptoapis-io/x402-buyer-sdk`.
- Docs: https://developers.cryptoapis.io · x402: https://x402.org
