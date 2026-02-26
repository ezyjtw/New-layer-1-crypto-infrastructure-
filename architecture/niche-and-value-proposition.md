# Niche & Value Proposition: UK Mortgage Chain

> **Previous version**: Generic RWA + AI Compute marketplace on a custom L1
> **Revised**: UK mortgage-focused, semi-permissioned chain on Polygon CDK Enterprise

---

## The Problem

UK mortgage processing is broken. A typical residential mortgage takes
**8-12 weeks** from application to completion, involves **5-7 intermediaries**
(lender, broker, solicitor, valuer, insurer, Land Registry, credit agency),
and generates **200+ pages of paper documentation**. The process has barely
changed since the 1990s.

### Specific Pain Points

| Pain Point | Current State | On-Chain Solution |
|---|---|---|
| **Manual verification** | Lenders re-verify income, ID, and creditworthiness for every application | ZK proofs verify once, reuse across lenders |
| **Duplicated KYC** | Borrower provides ID to broker, lender, solicitor separately | Single on-chain KYC attestation, verified by all parties |
| **Document chaos** | PDFs emailed between 5+ parties, version conflicts, lost documents | Hash-anchored documents with single source of truth |
| **Opaque status** | Borrower calls solicitor weekly asking "what's happening?" | Real-time on-chain state visible to all authorised parties |
| **Slow settlement** | Completion day requires manual coordination of funds, deeds, keys | Atomic on-chain settlement with programmatic conditions |
| **No audit trail** | Compliance checks are point-in-time snapshots, easily lost | Immutable on-chain record of every compliance check |
| **Remortgage friction** | Switching lenders restarts the entire process | Portable on-chain mortgage history + compliance proofs |
| **Fraud** | Mortgage fraud costs UK lenders ~£1B/year | Cryptographic proofs and immutable records reduce attack surface |

### Market Size

- UK residential mortgage market: **£1.7 trillion** outstanding.
- **~1.1 million** mortgages completed annually.
- Average mortgage value: **~£200,000**.
- Intermediary fees per mortgage: **£2,000-£5,000** (solicitor, valuer, broker).
- Estimated addressable process cost: **£2.2B-£5.5B annually**.
- Even a **5% efficiency gain** = **£110M-£275M/year** in savings to distribute.

---

## Why This Niche Wins

### 1. The Problem is Real and Expensive

This is not a "blockchain looking for a problem." UK mortgage processing is
genuinely slow, expensive, and paper-heavy. Every participant in the chain
(borrower, lender, solicitor) is frustrated. The £1B/year fraud cost alone
justifies investment in better verification infrastructure.

### 2. Institutional Buyers Exist

UK lenders (NatWest, Lloyds, Nationwide, Barclays) have innovation teams
actively exploring blockchain for mortgage processing. The FCA's Digital
Securities Sandbox (opening September 2026) creates a regulatory path.
Figure/Provenance proved the model works in the US ($19B+ in loan originations).

### 3. Semi-Permissioned is the Right Model

Mortgages require regulated participants. A fully permissionless chain is wrong
(unregulated entities shouldn't process mortgages). A fully private chain is
wrong (borrowers need accessible UX). Semi-permissioned — where institutions
are KYC'd at the chain level and borrowers connect via MetaMask — is the
correct architecture. CDK Enterprise provides this natively.

### 4. ZK is a Genuine Differentiator (Not a Buzzword)

Most blockchain mortgage pilots fail because institutions won't put sensitive
financial data on a public ledger. ZK proofs solve this:

- Borrower proves affordability **without revealing salary**.
- Lender proves compliance **without revealing borrower identity**.
- FCA can audit **without seeing raw personal data**.

This is not theoretical — CDK Enterprise's ZK validity proofs provide the
infrastructure, and application-level ZK circuits (Circom/Noir) handle the
specific compliance proofs.

### 5. Network Effects Compound

Each new lender on the chain makes it more valuable for borrowers (more product
choice) and solicitors (fewer integrations). Each new solicitor makes it more
valuable for lenders (faster completion). This is a **two-sided marketplace
with cross-side network effects** — the classic flywheel.

---

## Value Proposition by Participant

| Participant | What They Get | Why They Care |
|---|---|---|
| **Borrower** | Real-time status tracking, portable KYC, faster completion, lower fees | "I can see exactly where my mortgage is, and it completes in 3 weeks instead of 10" |
| **Lender** | Reduced origination cost (117bps per Figure data), fraud reduction, compliance automation | "We save £1,500-£2,000 per mortgage in processing costs" |
| **Solicitor** | Automated title checks, document management, faster exchange/completion | "We handle 3x more completions with the same team" |
| **Valuer** | On-chain attestation, reputation building, faster payment | "My valuations are permanently attributed and I'm paid instantly" |
| **Regulator (FCA)** | Real-time compliance monitoring, selective disclosure, audit trail | "We see compliance status across the market without requesting files" |
| **Secondary market** | Transparent, auditable mortgage pools for securitisation | "We can price mortgage-backed securities with on-chain data instead of trust" |

---

## Competitive Positioning

### vs. Existing Blockchain Mortgage Projects

| Project | Status | Difference |
|---|---|---|
| **Figure/Provenance** | US-focused, $19B originations | We target UK market specifically. Figure is on Cosmos (no MetaMask, poor wallet UX). They're diversifying to Solana. |
| **HSBC Orion** | Private blockchain, tokenised assets | Closed ecosystem, no borrower access, no ZK. We're semi-permissioned with consumer UX. |
| **Coadjute** | UK property network, off-chain messaging | Not a blockchain — a messaging layer. No on-chain settlement, no ZK proofs, no immutability. |
| **LandTech / HM Land Registry** | Digital title exploration | Narrow scope (title only). We cover the full mortgage lifecycle. |

### vs. Traditional Fintech

| Competitor | What They Do | Our Advantage |
|---|---|---|
| **Habito** | Online mortgage broker | Broker only — doesn't fix the underlying process. We re-architect it. |
| **Molo** | Digital mortgage lender | Single lender. We're infrastructure for all lenders. |
| **Acre** | Mortgage CRM for brokers | Software tool, not settlement infrastructure. No on-chain guarantees. |

**Our moat**: We don't compete with brokers or lenders. We provide the
infrastructure layer they all build on. This is a platform play, not a product
play.

---

## Revenue Model

| Revenue Stream | Source | Estimate |
|---|---|---|
| **Transaction fees** | Per-mortgage processing fee (£50-£200) | £55M-£220M/year at 100% penetration |
| **SaaS subscriptions** | Lender/solicitor platform access (monthly) | Recurring revenue from institutional users |
| **Data licensing** | Anonymised market data (aggregated) | Sell to analysts, rating agencies, investors |
| **Compliance-as-a-Service** | ZK proof generation for other platforms | License the compliance layer to other chains |
| **Secondary market fees** | Securitisation/trading infrastructure | Basis-point fees on MBS issuance |

**Realistic Year 1 target**: 1,000 mortgages × £100 avg fee = **£100K revenue**.
Focus is on proving the model, not revenue.

**Year 3 target**: 50,000 mortgages × £150 avg fee = **£7.5M revenue**.
At this point, network effects should be driving organic adoption.

---

## Go-to-Market Strategy

### Phase 1: Pilot (Months 1-6)

- **1 lender partner** (mid-tier building society or challenger bank)
- **2-3 solicitor firms** (progressive firms open to innovation)
- **5-10 real mortgages** end-to-end
- Goal: Prove the technology works. Gather feedback. Build case studies.

### Phase 2: FCA Sandbox (Months 6-12)

- Apply to **FCA Digital Securities Sandbox** (gateway opens September 2026)
- Demonstrate regulatory compliance (ZK proofs, selective disclosure, audit trail)
- Expand to **3-5 lender partners**
- **100+ mortgages** processed
- Goal: Regulatory credibility. "FCA-sandboxed" is a sales tool.

### Phase 3: Scale (Months 12-24)

- **10+ lender partners** (target at least one Big 6 lender)
- **50+ solicitor firms**
- **10,000+ mortgages** annually
- Launch secondary market features (tokenised mortgage trading)
- Goal: Become the default infrastructure for UK digital mortgages.

---

## Why CDK Enterprise is the Right Foundation for This Niche

| Niche Requirement | CDK Enterprise Feature |
|---|---|
| Semi-permissioned access | Protocol-level RBAC |
| Borrower wallet UX (MetaMask) | Full EVM compatibility |
| Sensitive data privacy | Validium mode (off-chain DA) + private explorer |
| Regulatory compliance | ZK proofs (native) + selective disclosure |
| FCA audit access | Regulator role with read-only disclosure |
| Institutional custody | EVM-compatible → Fireblocks, BitGo path |
| Interoperability (future) | Agglayer for cross-chain settlement |
| UK GDPR compliance | No PII on-chain; only hashes and ZK proofs |
