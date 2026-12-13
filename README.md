# Pan-African Share Trading Platform

> One account to buy and sell shares on any stock exchange in Africa.

**Status:** Idea stage (concept with research). No company name yet.
**Founder:** Frankline Gitonga Jamlick, Nairobi, Kenya

---

## The problem

Africa has more than two dozen stock exchanges, but they work as isolated islands.

An investor in Nairobi who wants to own shares listed in Lagos, Johannesburg or Casablanca today usually has to:

- open an account with a separate licensed broker in each country,
- repeat KYC (identity checks) for every one of them,
- move money across borders through banks, paying FX spreads and transfer fees,
- wait days for funds and trades to settle,
- track holdings across several apps and statements.

Most retail investors give up and stay in their home market. The result is that African savings rarely flow to the best African companies, and many African exchanges stay small and illiquid.

**Who feels it most**

- Retail investors and young professionals in African cities who want to diversify beyond their home exchange
- The African diaspora who want to invest back home, across more than one country
- Small asset managers, SACCOs and investment clubs without the scale to set up brokerage relationships in many markets

## The solution

A single web and mobile platform where an investor:

1. **Signs up and does KYC once.**
2. **Funds the account locally:** mobile money (e.g. M-Pesa), bank transfer or card, in their own currency.
3. **Buys and sells shares on exchanges across Africa** from one app.
4. **Sees one portfolio** with prices, holdings and returns in their home currency.

We do **not** try to become a broker in every country. We **partner with licensed local brokers** in each market and connect to them through one integration layer. Orders placed on the platform are routed to the right local broker and exchange.

**Why it's 10x better:** accessing five African markets today means five accounts, five KYC processes and many FX transfers. With us it is one account, one sign-up and one dashboard.

## Why now

- **AfCFTA** (the African Continental Free Trade Area) is pushing for deeper integration of African markets, including capital markets.
- **The exchanges are already moving:** the African Exchanges Linkage Project (an initiative of the African Securities Exchanges Association and the African Development Bank) links brokers across several African exchanges.
- **Payments rails exist:** mobile money is widespread, and the Pan-African Payment and Settlement System (PAPSS) is built for cross-border payments in local currencies.
- **Digital KYC and open APIs** make onboarding investors across countries cheaper than ever.
- **A young, mobile-first population** is looking for ways to grow its savings.

**Our insight:** the plumbing to link African markets is being built at the exchange and payments level, but no one has built the simple front door on top of it. We aim to be that layer, aggregating licensed brokers rather than replacing them, so we can expand market by market within each country's rules.

## Launch markets (proposed)

| Phase | Markets | Why |
|---|---|---|
| 1 | Kenya (NSE) | Home market; strong mobile money; founder's network |
| 2 | Nigeria (NGX), South Africa (JSE) | Largest and most liquid markets investors ask about |
| 3 | Ghana (GSE), Morocco (Casablanca SE), Egypt (EGX), BRVM (West Africa) | Broaden regional coverage |

## Roadmap

- [ ] **Research:** interview retail investors, diaspora investors and brokers in Kenya, Nigeria and South Africa
- [ ] **Regulatory mapping:** confirm the licence or partnership model needed in each launch market
- [ ] **Clickable prototype:** onboarding, funding, buying a foreign-listed share, portfolio view
- [ ] **Broker partnership:** sign a first partner broker outside Kenya
- [ ] **Pilot:** small group of Kenyan investors buying shares on one foreign exchange
- [ ] **Expand:** add markets, fractional shares, research content, and an API for asset managers and SACCOs

## Repository contents

| File | What it covers |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | System design, components and proposed tech stack |
| [`docs/research.md`](docs/research.md) | Customer segments, research plan and open questions |
| [`docs/regulation.md`](docs/regulation.md) | Regulators, licensing approach and key risks |

## Contact

Frankline Gitonga Jamlick · Nairobi, Kenya
