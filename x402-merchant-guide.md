# x402 Canton — Merchant Integration Guide

## What this is

x402 is an HTTP payment protocol built on Canton Network. You add middleware to your existing Express or Next.js API — any gated endpoint will respond with `402 Payment Required` until the caller pays CC on Canton. Payment is verified and settled on-chain before your handler runs.

**You are a merchant if:** you have an HTTP API and want to charge CC per request.

**Your caller is a payer/agent:** any client that holds CC on Canton mainnet and uses an x402-compatible wallet.

The settlement method is **`transfer-factory`** (CIP-56 Token Standard transfer instruction): the payer signs a `TransferFactory_Transfer` naming you as receiver but does **not** submit it. The facilitator relays the payer-signed transfer and pays the network traffic fee. Because you hold a standing `TransferPreapproval`, the transfer resolves directly — CC lands on your party in a single facilitator-submitted transaction. No escrow, no lock step, no facilitator custody.

---

## How it works

```
Payer                    Your API                 Facilitator (Canton)
  │                          │                           │
  ├─ POST /api/data ────────►│                           │
  │                          │◄── 402 + PAYMENT-REQUIRED ─┤
  │  (reads amount, payTo,   │    header (base64 JSON)    │
  │   feePayer, instrument…) │                           │
  │                          │                           │
  │  [signs TransferFactory_Transfer off-ledger,         │
  │   receiver = you, specific inputHoldingCids —        │
  │   does NOT submit it]                                │
  │                          │                           │
  ├─ POST /api/data ────────►│                           │
  │  PAYMENT-SIGNATURE header │                           │
  │                          ├─ POST /verify ───────────►│
  │                          ├─ POST /settle ───────────►│
  │                          │  [facilitator RELAYS the   │
  │                          │   signed transfer + pays   │
  │                          │   traffic; CC lands on YOUR │
  │                          │   party in 1 tx]           │
  │◄── 200 + your response ──┤   PAYMENT-RESPONSE         │
```

This is a single settlement transaction: the payer signs the transfer off-ledger, and the facilitator submits it. Replay protection is native — the signed transfer names the payer's specific input holdings, so a resubmission references already-spent holdings and the ledger rejects it.

---

## Prerequisites

- A Canton party ID (your receiver identity on Canton mainnet)
- CC balance is NOT required on your side — you are receiving, not sending
- A live **`TransferPreapproval`** for the Canton Coin instrument, with your party as receiver (see Step 1). Without it, an incoming transfer resolves to a two-step pending instruction and `/settle` refuses it — your callers see a 502.

---

## Step 1 — Provision your `TransferPreapproval` (one-time, renewable)

Before any agent can pay you, your party needs a live **`TransferPreapproval`** for the Canton Coin instrument. It is what lets an incoming `TransferFactory_Transfer` resolve **direct** — accepted automatically and settled in one transaction. It **moves no funds** and is not per-request; you provision it once and reuse it for all payers.

Install the wallet CLI:

```bash
npm i -g @ftptech/canton-agent-wallet@latest   # provides the `canton-agent-wallet` binary
```

Then provision the preapproval:

```bash
canton-agent-wallet preapproval \
  --admin DSO::1220b1431ef217342db44d516bb9befde802be7d8899637d290895fa58880f19accc \
  --days 30
```

```
TransferPreapproval self-provisioned for <YOUR_PARTY> (ready for transfer-factory payments)
  provider:  <YOUR_PARTY> (self)
  expiresAt: 2026-08-04T09:53:23.950Z
  updateId:  1220029f...
```

- `--admin` — the Canton Coin instrument admin (DSO party).
- `--days` — preapproval lifetime. A `TransferPreapproval` is time-bounded, so **renew it before expiry** to keep the one-transaction path available. The command is idempotent (checks first, creates only if missing), so it is safe to run on a renewal cron.
- Check the current state any time with `canton-agent-wallet preapproval --status`.

> This command provisions the preapproval for a **relay-managed (external-party) wallet** — the one you set up with `canton-agent-wallet create`. If your merchant party runs on its **own Canton node**, create the `TransferPreapproval` through that node's wallet / Ledger API instead.

---

## Step 2 — Get facilitator parameters

Call `/supported` on the facilitator to get the values you need:

```bash
curl https://facilitator.ftptech.xyz/supported
```

```json
{
  "kinds": [{
    "x402Version": 2,
    "scheme": "exact",
    "network": "canton:mainnet",
    "extra": {
      "transferMethods": ["transfer-factory"],
      "synchronizerId": "global-domain::1220b1431ef217342db44d516bb9befde802be7d8899637d290895fa58880f19accc"
    }
  }],
  "signers": {
    "canton:*": ["FTP-validator-1::1220c065ad977ae4e480b6ea5bcd96d6d73025a91ad27fa60d1385010ca01cdd39f9"]
  }
}
```

`signers["canton:*"][0]` → your `feePayer` (the facilitator party that relays the transfer and pays its traffic).

`extra.synchronizerId` → the Global Synchronizer the transfer settles on. Because `/supported` advertises it, your 402 `extra` MAY omit `synchronizerId` and clients will fall back to this value.

---

## Step 3 — Install

```bash
# Express
npm i @ftptech/x402-canton-core @ftptech/x402-canton-express

# Next.js App Router
npm i @ftptech/x402-canton-core @ftptech/x402-canton-next
```

---

## Step 4 — Define PaymentRequirements

```typescript
import type { PaymentRequirements } from "@ftptech/x402-canton-core";

const paymentReq: PaymentRequirements = {
  scheme: "exact",
  network: "canton:mainnet",
  amount: "10000000000",        // 1 CC — atomic integer units (1 CC = 1e10)
  asset: "CC",
  payTo: "YOUR_PARTY::1220...", // your Canton party id — this is where CC lands
  maxTimeoutSeconds: 120,
  extra: {
    assetTransferMethod: "transfer-factory",
    feePayer: "FTP-validator-1::1220c065ad977ae4e480b6ea5bcd96d6d73025a91ad27fa60d1385010ca01cdd39f9",
    synchronizerId: "global-domain::1220b1431ef217342db44d516bb9befde802be7d8899637d290895fa58880f19accc",
    instrumentId: { admin: "DSO::1220b1431ef217342db44d516bb9befde802be7d8899637d290895fa58880f19accc", id: "Amulet" },
    executeBeforeSeconds: 120,
    // memo: "invoice-2024-001"  // optional, ≤256 bytes UTF-8
  },
};
```

**Amount format:** `amount` is an **atomic integer string** — `1 CC = 10^10` units. So `"10000000000"` = 1 CC, `"1000000000"` = 0.1 CC, `"100000000"` = 0.01 CC. The facilitator compares by value (BigInt atomic units), so a 10×/0.1× error provably never folds; a mismatch → `invalid_exact_canton_amount_mismatch`.

**Field notes:**
- `feePayer` — the facilitator party that relays the payer-signed transfer and pays its traffic fee. Clients MUST NOT alter it.
- `instrumentId` — Canton Coin is `{ admin: "<DSO-party>", id: "Amulet" }`. Settles Amulet/CC only.
- `executeBeforeSeconds` — relative deadline (seconds from request time) the client uses to compute the absolute `executeBefore` timestamp in the transfer; after it, the signed transfer is no longer executable.
- `memo` (optional) — seller-defined string the client stamps into the transfer's metadata; the facilitator does not validate it.

> Field names follow the x402-ENVELOPE convention: emit `assetTransferMethod` / `feePayer`.

---

## Step 5 — Add middleware

### Express

```typescript
import express from "express";
import { cantonPaymentMiddleware } from "@ftptech/x402-canton-express";

const app = express();
app.use(express.json());

app.use(
  cantonPaymentMiddleware({
    facilitatorUrl: "https://facilitator.ftptech.xyz",
    routes: {
      "POST /api/inference": { accepts: [paymentReq], description: "AI inference" },
      "GET /api/data":       { accepts: [paymentReq] },
    },
  })
);

// Your handler runs only after payment is settled
app.post("/api/inference", (req, res) => {
  res.json({ result: "..." });
});

app.listen(3000);
```

Route key format: `"METHOD /path"` — exact match against `${req.method} ${req.path}`. Unmatched routes pass through ungated.

### Next.js App Router

```typescript
// app/api/inference/route.ts
import { withCantonPayment } from "@ftptech/x402-canton-next";

export const POST = withCantonPayment(
  async (req) => Response.json({ result: "..." }),
  {
    accepts: [paymentReq],
    facilitatorUrl: "https://facilitator.ftptech.xyz",
  }
);
```

---

## Step 6 — Verify it works

Call your gated endpoint without payment:

```bash
curl -si https://your-api.com/api/inference \
  -H "Content-Type: application/json" \
  -d '{"prompt": "hello"}'
```

Expected response:
```
HTTP/2 402
PAYMENT-REQUIRED: <base64>
```

Decode the header to confirm your requirements are correct:

```bash
echo "<base64-value>" | base64 -d | jq '.accepts[0]'
```

You should see your `amount`, `payTo`, and `feePayer` values.

---

## Security notes

- **Your `accepts[]` is authoritative.** The middleware ignores any values the client claims — it pins requirements to your configured list (SEC-1 anti-tampering). A client cannot set `amount: "100000000"` to get a 1 CC resource for less.
- **The proven payer is on-ledger.** The facilitator binds the payer to the sender of the signed `TransferFactory_Transfer`, not to anything the client puts in the payload — a spoofed `payer` field cannot redirect or impersonate.
- **The facilitator cannot move your payer's funds.** It holds no payer keys and signs nothing for the payer; it can only relay the exact signed transfer (fixed sender/receiver/amount/holdings) and pay the traffic, or refuse. Any change breaks the signature and the ledger rejects it.
- **Settlement happens before your handler.** If your handler throws after settlement, the payer already paid. Handle errors gracefully.
- **Keep `payTo` correct.** If your party ID changes, update `paymentReq` AND provision a fresh `TransferPreapproval` (Step 1) for the new party. CC goes to whatever `payTo` says, and one-transaction settlement needs that party's live preapproval.

---

## What your caller needs

Your payer needs an x402-compatible Canton wallet or SDK. Reference implementation:

```
@ftptech/x402-canton-client   — agent-wallet SDK for the payer side
@ftptech/canton-agent-wallet  — CLI wallet (canton-agent-wallet create / pay …)
```
