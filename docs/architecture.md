# Architecture (draft)

This is the planned design for the first version. Nothing here is built yet.

## Overview

```mermaid
flowchart LR
    U[Investor<br/>mobile / web app] --> API[Platform API]
    API --> KYC[Identity & KYC service]
    API --> W[Wallet & ledger]
    API --> O[Order router]
    API --> P[Portfolio service]
    W --> PAY[Payments gateway<br/>M-Pesa, cards, bank]
    W --> FX[FX service]
    O --> B1[Broker connector<br/>Kenya - NSE]
    O --> B2[Broker connector<br/>Nigeria - NGX]
    O --> B3[Broker connector<br/>South Africa - JSE]
    B1 --> P
    B2 --> P
    B3 --> P
    MD[Market data feeds] --> P
```

## Components

| Component | Job |
|---|---|
| **Mobile / web app** | Sign-up, KYC, funding, search listed companies, place orders, view portfolio |
| **Platform API** | Single entry point; authentication, rate limiting, audit logging |
| **Identity & KYC** | Collects documents once; uses a third-party KYC provider; shares verified data with partner brokers as each market allows |
| **Wallet & ledger** | Double-entry ledger of each investor's cash in each currency; client money held in segregated accounts with licensed partners |
| **Payments gateway** | Deposits and withdrawals via mobile money, cards and bank transfer |
| **FX service** | Gets quotes and converts between currencies when an investor buys in another market |
| **Order router** | Validates orders and sends them to the right broker connector for that exchange |
| **Broker connectors** | One adapter per partner broker (API, FIX or file-based), translating our standard order format into theirs and returning fills |
| **Portfolio service** | Consolidates holdings, prices and returns, shown in the investor's home currency |
| **Market data** | Delayed or real-time prices per exchange, depending on data licences |

## Order flow (example)

1. An investor in Nairobi funds their wallet with KES via M-Pesa.
2. They choose a company listed on the NGX (Lagos) and enter an amount.
3. The FX service quotes KES → NGN; the investor confirms.
4. The order router sends the order to the Nigerian partner broker's connector.
5. The broker executes on the NGX and reports the fill.
6. The ledger and portfolio update; the investor sees the position in KES and NGN.

## Proposed tech stack

| Layer | Choice |
|---|---|
| Mobile app | React Native |
| Web app | React / Next.js |
| Backend services | Node.js (TypeScript) or Python (FastAPI) |
| Database | PostgreSQL (ledger and accounts), Redis (caching, queues) |
| Messaging | Message queue for order events (e.g. RabbitMQ or Kafka later) |
| Infrastructure | AWS or GCP, region chosen per data-residency rules |
| Payments | Mobile money and card APIs via a payments aggregator |
| KYC | Third-party identity verification provider |

## Design principles

- **Broker-agnostic:** adding a new market means writing one new connector, not changing the core.
- **Ledger first:** every shilling, naira and rand is tracked with double-entry accounting.
- **Compliance by design:** audit logs, data residency and client-money segregation from day one.
- **Mobile-first and low-bandwidth friendly.**
