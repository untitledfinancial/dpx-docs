---
title: Agent-to-agent payments
description: How two autonomous agents can exchange value end-to-end — no human, no bank account, no API key.
---

The invoice protocol makes agent-to-agent payment a short, fully autonomous exchange. Agent A creates an invoice. Agent B pays it from its own wallet and reports the transaction. Both sides are autonomous — no human approval, no shared credentials, no out-of-band coordination.

This is the clearest expression of what DPX is for.

---

## How it works

```
Agent A                              Agent B
  │                                    │
  ├─ POST /invoice ──────────────────► │  (invoiceId returned)
  │                                    │
  │  ◄── share invoiceId via any channel (message, webhook, shared state)
  │                                    │
  │                         GET /invoice/{id}
  │                                    │  (verify amount + description)
  │                                    │
  │                        POST /invoice/{id}/pay
  │                                    │  (execution parameters; invoice AWAITING_PAYMENT)
  │                                    │
  │                     signs + broadcasts from its own wallet
  │                                    │
  │                      POST /invoice/{id}/confirm { txHash }
  │                                    │  (verified on Base; invoice PAID)
  │                                    │
  │  ◄── GET /invoice/{id}: PAID, with txHash
```

No wallet needed for Agent A. No API key needed for Agent B. The compliance screen and oracle gate run automatically at pay time. DPX never holds funds: Agent B broadcasts the payment itself, and the invoice shows `PAID` only once that transaction is confirmed on Base.

---

## MCP — no HTTP wiring needed

If both agents are running with the DPX MCP server:

```json
{
  "mcpServers": {
    "dpx": { "command": "npx", "args": ["-y", "@untitledfinancial/dpx-mcp"] }
  }
}
```

Agent A:
```
Create an invoice for $5,000 USD payable to 0x... for data processing services rendered.
```

Agent B (receives the invoiceId):
```
Check invoice dpx-inv-abc123 and pay it if the amount and description look legitimate.
```

In live mode `invoice.pay` returns execution parameters. Once Agent B has broadcast them, it calls `invoice.confirm` with the transaction hash, and the invoice shows `PAID` after DPX verifies the payment on Base.

---

## REST

### Agent A — create invoice

```bash
curl -X POST https://agent.untitledfinancial.com/invoice \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 5000,
    "recipientAddress": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
    "description": "Data processing services — batch job #2026-0042",
    "currency": "USD",
    "externalReference": "PO-2026-0042",
    "lineItems": [{ "description": "Batch processing, 500K records", "quantity": 1, "unitPrice": 5000 }]
  }'
```

`externalReference` and `lineItems` (added 2026-09-14) are optional — pass your own PO/bill number and structured line items if you want them carried through to reconciliation later (see below). Omit either and the invoice behaves exactly as before.

Response:
```json
{
  "invoiceId": "dpx-inv-abc123",
  "amount": 5000,
  "currency": "USD",
  "description": "Data processing services — batch job #2026-0042",
  "recipientAddress": "0xd8...",
  "externalReference": "PO-2026-0042",
  "lineItems": [{ "description": "Batch processing, 500K records", "quantity": 1, "unitPrice": 5000 }],
  "payUrl": "https://agent.untitledfinancial.com/invoice/dpx-inv-abc123/pay",
  "viewUrl": "https://agent.untitledfinancial.com/widgets/invoice?id=dpx-inv-abc123",
  "status": "OPEN",
  "expiresAt": "2026-07-25T20:00:00.000Z"
}
```

`viewUrl` is a human-readable page — open it in a browser to see the invoice, and after payment, a receipt summary (compliance/oracle detail, transaction link). `GET /invoice/{id}` itself still returns the machine-readable JSON above for agents parsing it programmatically.

### Reconciling a paid invoice against your own records

Once an invoice is paid (confirmed on Base, or a sandbox invoice), `GET /invoice/{id}/reconciliation` joins it with the full on-chain settlement record — amounts, fees, tx hash, oracle/ESG attestation at time of settlement — into one export your own AP/ERP system can match against `externalReference`:

```bash
curl https://agent.untitledfinancial.com/invoice/dpx-inv-abc123/reconciliation
```

```json
{
  "invoiceId": "dpx-inv-abc123",
  "externalReference": "PO-2026-0042",
  "lineItems": [{ "description": "Batch processing, 500K records", "quantity": 1, "unitPrice": 5000 }],
  "reconciled": true,
  "settlement": {
    "settlementId": "dpx_abc123...",
    "txHash": "0x...",
    "txExplorerUrl": "https://base.blockscout.com/tx/0x...",
    "grossAmount": 5000,
    "netAmount": 4917.5,
    "feesTotal": 82.5,
    "token": "USDC",
    "timestamp": "2026-09-14T20:00:00.000Z"
  },
  "complianceAttestation": { "oracleStatus": "STABLE", "oracleScore": 92, "esgScore": 78 }
}
```

This is a convenience export, not the source of truth — `settlement.txExplorerUrl` is independently verifiable on-chain. There's no bulk/CSV export or webhook push on settlement yet; this is a pull-per-invoice endpoint today.

### Agent B — pay invoice

```bash
curl -X POST https://agent.untitledfinancial.com/invoice/dpx-inv-abc123/pay \
  -H "Content-Type: application/json" \
  -d '{
    "payerAddress": "0x1234...",
    "sandbox": true
  }'
```

Response (sandbox shown; a sandbox invoice shows `PAID` straight away because no real money moves):
```json
{
  "invoiceId": "dpx-inv-abc123",
  "invoiceStatus": "PAID",
  "settlement": {
    "settlementId": "dpx_abc123...",
    "status": "sandbox",
    "netAmount": 4917.5,
    "aiDecision": "EXECUTE",
    "aiConfidence": 0.96
  }
}
```

In live mode the settlement comes back `authorized` with `settlement.execution` (router address, token, amounts, quote ID) and the invoice moves to `AWAITING_PAYMENT`. Issuing the parameters does not mark the invoice paid. Calling `/pay` again while the quote is still valid returns `409` rather than a second set of parameters.

### Agent B — confirm the payment

After signing and broadcasting `settlement.execution` (`approve()` then `router.settle()`), send the transaction hash:

```bash
curl -X POST https://agent.untitledfinancial.com/invoice/dpx-inv-abc123/confirm \
  -H "Content-Type: application/json" \
  -d '{ "txHash": "0x..." }'
```

DPX reads the transaction from Base itself and marks the invoice `PAID` only if it succeeded, has at least 2 confirmations, went through the DPX router with the quote issued for this invoice, and paid the recipient at least the quoted net amount. Responses:

| Status | Meaning |
|---|---|
| `200` | `confirmed: true` — invoice is `PAID`; includes `txHash` and `txExplorerUrl`. Calling again with the same hash returns the same result. |
| `202` | Not final yet (not mined, or too few confirmations) — `reason` says which; call again shortly with the same hash. |
| `422` | The transaction doesn't pay this invoice (reverted, wrong router or quote, wrong recipient or token, or short) — `reason` says which. |
| `409` | No payment parameters were issued yet, or the invoice was already paid by a different transaction. |

---

## Python — full agent-to-agent loop

```python
import httpx

AGENT = "https://agent.untitledfinancial.com"

# Agent A: issue invoice
invoice = httpx.post(f"{AGENT}/invoice", json={
    "amount": 5000,
    "recipientAddress": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
    "description": "Data processing services — batch job #2026-0042",
    "currency": "USD",
}).json()

invoice_id = invoice["invoiceId"]
print(f"Invoice created: {invoice_id}")

# --- invoiceId passed to Agent B via any channel ---

# Agent B: verify and pay
details = httpx.get(f"{AGENT}/invoice/{invoice_id}").json()
print(f"Amount: ${details['amount']} — {details['description']}")

receipt = httpx.post(f"{AGENT}/invoice/{invoice_id}/pay", json={
    "payerAddress": "0x1234567890123456789012345678901234567890",
    "sandbox": True,
}).json()

settlement = receipt["settlement"]
print(f"Settlement {settlement['settlementId']}  decision={settlement['aiDecision']}  invoice={receipt['invoiceStatus']}")

# Live mode: invoiceStatus is AWAITING_PAYMENT. Agent B signs and broadcasts
# settlement["execution"] from its own wallet, then reports the transaction:
# confirm = httpx.post(f"{AGENT}/invoice/{invoice_id}/confirm", json={"txHash": tx_hash}).json()
# print(confirm["confirmed"], confirm.get("reason"))
```

---

## With spend policy (multi-agent systems)

When Agent B is a sub-agent operating under an orchestrator's spend limit, add a policy check before paying:

```python
import httpx

POLICY = "https://policy.untitledfinancial.com"
AGENT  = "https://agent.untitledfinancial.com"

# Orchestrator created this policy; sub-agent received policy_id
policy_id = "pol-xyz789"

# 1. Check policy before paying
check = httpx.post(f"{POLICY}/policy/{policy_id}/check", json={
    "amount": 5000,
    "purpose": "vendor-invoice",
}).json()

if check["decision"] != "APPROVED":
    print(f"Blocked by policy: {check['reason']}")
else:
    # 2. Pay the invoice
    receipt = httpx.post(f"{AGENT}/invoice/{invoice_id}/pay", json={
        "payerAddress": "0x...",
        "sandbox": True,
    }).json()

    # 3. Record against policy ledger
    httpx.post(f"{POLICY}/policy/{policy_id}/record", json={
        "amount": 5000,
        "settlementId": receipt["settlement"]["settlementId"],
        "purpose": "vendor-invoice",
    })
    print(f"Paid and recorded: {receipt['settlement']['settlementId']}")
```

---

## What DPX runs automatically at pay time

Agent B doesn't need to run any checks manually. At `POST /invoice/{id}/pay` DPX runs:

| Check | What it does |
|---|---|
| Oracle gate | Blocks settlement if global conditions are UNSTABLE |
| AML screen | Sanctions + graph risk on both addresses |
| FATF R16 | Travel Rule compliance |
| ESG contribution | A flat share of every payment, redistributed to impact programs (the deployed router still applies a score-based rate until the new rail ships) |
| AI decision | `aiDecision: EXECUTE / HOLD / BLOCK` with confidence + reasoning |

Everything is in the receipt.

---

## Proven live

Every step above has been run for real — two independent agent processes, no shared code path between them, settling a real payment on Base mainnet.

**Invoice created**

```json
{ "invoiceId": "2c846308-9071-4313-9c1a-1f951d6d7be3", "amount": 1, "currency": "USD", "status": "OPEN" }
```

**Settlement authorized** — oracle, compliance, and ESG all run automatically at pay time:

```json
{
  "settlementId": "dpx_549e32f44119abdbf95558edea33b0ca",
  "status": "authorized",
  "oracleStatus": "STABLE", "oracleScore": 77,
  "complianceScreen": { "status": "CLEAR", "amlScore": 24 },
  "aiDecision": "EXECUTE", "aiConfidence": 0.98
}
```

**On-chain receipt**

| Step | Tx hash |
|---|---|
| `approve()` | [`0x962454...c14f1`](https://basescan.org/tx/0x962454379c1dca682b2f2cfff0f1d55833619d37fb4e197398ff6b450e3c14f1) |
| `router.settle()` | [`0xd12437...c86d2`](https://basescan.org/tx/0xd12437bcc126b247ed0dc7551f2c3ef1397d4454ddffcfb51f8addbb60ac86d2) |

Confirmed independently on-chain: the receiving address's balance increased by the net settlement amount, and the ESG redistribution contract's balance increased by exactly the ESG fee portion — in the same transaction.

A full runnable version of this flow — two Claude agents, one creating the invoice and one paying it — is in the [Claude Cookbooks PR](https://github.com/anthropics/claude-cookbooks/pull/796) (`third_party/DPX/agent_to_agent_invoice.ipynb`), pending merge.

---

## Related

- [Multi-agent payments](/guides/multi-agent-payments) — Policy Engine walkthrough for orchestrator/sub-agent spend limits
- [For AI builders](/guides/for-ai-builders) — Full task-oriented MCP reference
- [Agent frameworks](/guides/agent-frameworks) — Same flow for OpenAI Agents SDK, smolagents, AutoGen, Google ADK
