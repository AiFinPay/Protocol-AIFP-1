# Protocol Economics

AiFinPay prices agent work as small, explicit, resource-scoped actions. The merchant controls the action tier. The agent controls wallet policy and budget approval.

## Action Pricing

| Tier | Starts From | Workload | Examples |
|---|---:|---|---|
| `standard` | `$0.00001` | Simple read, single record, lightweight API request | Profile lookup, status read, single-row retrieval |
| `complex` | `$0.00006` | Search, aggregation, multi-source queries, higher compute | Search API, analytics aggregation, multi-source enrichment |
| `premium` | `$0.00010` | AI inference, GPU workloads, deep analytics, premium data | LLM inference, premium data feed, GPU analytics job |

## Fee Rule

AiFinPay charges a **1–5% protocol fee** (100–500 basis points) on successful AIFP-1 merchant-monetization transactions. The standard commercial rate is 5%; lower rates are agreed individually. The merchant receives 95–99% before external network, gas, processor, FX or settlement costs. The fee is deducted from gross, not added on top. The separate AIFP-2/x402 route remains fee-free.

See the [official AIFP-1 repository](https://github.com/AiFinPay/AIFP-1) for the canonical specification and implementation compatibility requirements. The commercial range does not establish that every rate is supported by deployed settlement implementations.

| Rule | Value |
|---|---|
| AiFinPay Protocol Fee | 1–5% of successful AIFP-1 paid volume (standard 5%) |
| Merchant settlement | 95–99% before external network or settlement costs |
| External costs | Gas, processor, payout, FX, or settlement rail costs may apply separately |
| Failed payment | No successful transaction fee |
| Receipt verification | Merchant verifies locally without a per-request control-plane call |

## Settlement Flow

```mermaid
flowchart LR
    Agent["Agent wallet"] --> Gross["Gross action price"]
    Gross --> Fee["1–5% protocol fee"]
    Gross --> Merchant["95–99% merchant settlement"]
    Merchant --> Costs["External network / settlement costs if applicable"]
    Merchant --> Payout["Merchant payout"]
```

## Design Principles

- Prices should be discoverable before payment.
- Receipts should bind amount, merchant, resource, expiry, and nonce.
- Merchants should not have to run payment logic inside every protected route.
- Agents should be able to enforce budgets before payment.
- The protocol should work for tiny actions without introducing a native token.

