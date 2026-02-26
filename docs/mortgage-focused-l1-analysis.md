# Mortgage-Focused Layer 1: Competitive Analysis & Honest Assessment

## Executive Summary

**The short answer: This niche is NOT densely populated, but it is NOT empty either.**

There is exactly one serious player (Figure/Provenance) and a handful of partial
entrants. However, none of them are doing what you described — a purpose-built L1
with a native mortgage state machine, ZK-based compliance, and full lifecycle
coverage from origination to discharge. Your concept occupies a genuinely
differentiated position, but it has specific risks and hard problems that need
clear-eyed assessment.

---

## 1. Who Is Already Here? (Competitive Landscape)

### Tier 1: Direct Competitors

#### Figure Technologies / Provenance Blockchain
- **What they do**: Built the DART registry (Digital Asset Registration
  Technology) on Provenance Blockchain (Cosmos SDK-based, now public PoS chain).
  DART replaces MERS for digital mortgage tracking. Figure Lending is the #1
  non-bank HELOC provider in the US. IPO completed September 2025 on Nasdaq.
- **Scale**: **$21B+ in cumulative home equity** originated on-chain. Q4 2025:
  $2.705B in origination volume (131% YoY growth). January 2026: $816M monthly
  volume. 2024 revenue: $339M adjusted net revenue.
- **Partners**: Goldman Sachs, Jefferies, Deutsche Bank, Texas Capital, and
  more than half of the top 20 independent mortgage banks. Sixth Street committed
  $200M in equity to Figure Connect (Feb 2025).
- **Focus**: Secondary market and securitisation. They digitalise the loan-as-asset
  for trading, pledging, and settlement — not the full borrower origination journey.
  Also launched $YLDS (first SEC-approved yield-bearing stablecoin) on Solana.
- **Model**: Public PoS chain (Cosmos SDK + CometBFT). ~20 validators (growing
  to 125+). 1–3 second finality. ProvWASM for smart contracts.
- **What they DON'T do**:
  - No full borrower-facing origination lifecycle (they focus on HELOCs and
    secondary market, not the end-to-end mortgage journey).
  - No ZK proofs for borrower privacy.
  - No protocol-level mortgage state machine (it's a registry + marketplace).
  - US-focused only — no UK/European presence.
  - No document segregation / multi-vault wallet concept.
  - No conveyancing, solicitor, or land registry integration.

**Threat level: MODERATE.** Figure is the 800-pound gorilla in "blockchain +
mortgages" — they're a public company with $21B+ originated and real
institutional adoption. But they're solving the institutional/capital-markets
side (HELOCs, secondary trading, securitisation), not the full lifecycle from
borrower origination to discharge. They could expand, but their architecture
and market focus (US HELOCs) are distant from a UK-focused full-lifecycle
mortgage chain.

#### MQube (UK-based, Guildford)
- **What they do**: Placed **£1.3 billion ($1.7B) in mortgage debt** onto an
  EVM-compatible blockchain — Europe's first mortgage debt tokenisation
  (October 2025). Operates through MPowered ("One Day Mortgage" lending arm).
- **Focus**: Mortgage securitisation infrastructure. Tokens embed loan data so
  investors can review payment history and collateral in real-time. Long-term
  vision is full blockchain-based mortgage securitisation market.
- **Model**: Not a standalone L1 — they use existing EVM-compatible DLT.
- **Acknowledged challenges**: Legal enforceability of tokens, regulatory clarity,
  privacy/cyber risk, capital treatment of tokenised holdings.
- **What they DON'T do**:
  - Not a purpose-built chain (they're a fintech using existing infra).
  - Focused on the investor/securitisation side, not borrower origination.
  - No ZK proofs, no identity layer, no state machine.
  - No on-chain conveyancing or land registry integration.
- **UK market**: Yes — this is directly in your target geography.

**Threat level: LOW-MODERATE.** MQube is a fintech, not a blockchain protocol.
They could become a customer/partner rather than a competitor if your chain
offered better infrastructure than what they've built themselves.

### Tier 2: Adjacent Players (Not Direct Competitors)

#### Beeline Holdings (US)
- First US platform to tokenise residential home equity at scale.
- Targeting $15 trillion in trapped US residential equity.
- Blockchain-recorded transactions, but not a purpose-built chain.
- **Threat level: LOW.** Different market (US home equity), different approach.

#### Liquid Mortgage + Redwood Trust (US)
- Used blockchain for a $431 million non-agency RMBS (residential mortgage-backed
  security) with daily loan-level payment reporting.
- **Threat level: LOW.** Point solution for MBS reporting, not a chain.

#### Centrifuge
- RWA protocol on Polkadot/Ethereum for tokenising real-world assets.
- Does credit markets (invoices, real estate debt, trade receivables) but NOT
  specific mortgage lifecycle management.
- **Threat level: LOW.** General-purpose RWA protocol, not mortgage-native.

#### Polymesh
- Institutional-grade blockchain for regulated securities (by Polymath).
- Could theoretically support tokenised mortgage securities, but not purpose-built
  for mortgages.
- **Threat level: LOW.** Security token infrastructure, not mortgage infrastructure.

#### Ondo Finance / RealT / Lofty
- These tokenise real estate for fractional ownership or yield, NOT mortgages.
- RealT and Lofty let you buy fractions of rental properties.
- Ondo focuses on tokenised treasuries and institutional credit.
- **Threat level: NEGLIGIBLE.** Different product entirely.

### Tier 3: Traditional Finance Initiatives

- **JPMorgan Kinexys** (formerly Onyx): Expanding rapidly — tokenised deposits
  (JPMD) on Base and Polygon, 24/7 settlement, Bitcoin/Ether as loan
  collateral. NOT doing mortgages on-chain.
- **HSBC**: Committed to 24/7 tokenised deposit transfers by H1 2026. NOT
  doing mortgages on-chain.
- **Rocket Mortgage**: No blockchain initiatives found whatsoever.
- **FHFA / Fannie Mae / Freddie Mac**: Directed to develop proposals for
  treating crypto holdings as assets in mortgage applications — but this is
  crypto-as-collateral for traditional mortgages, not mortgages on-chain.
- **HM Land Registry (UK)**: Has offered digital mortgage deeds since 2019,
  ran a PoC for blockchain-based property registration (with Consensys), backs
  tokenisation of property ownership. But no full blockchain migration.
- **UK FCA Digital Securities Sandbox**: Operational since late 2024. Testing
  tokenised equity, debt, fund shares. Separate stablecoin sandbox opened
  (applications by January 2026). Expected to lead to full legislative
  proposal in 2026. No mortgage-native L1 has entered yet.

---

## 2. Honest Assessment: What's Strong About Your Concept

### Genuinely Differentiated Features

1. **Full lifecycle coverage**: Nobody — not even Figure — covers origination →
   servicing → refinance → discharge as a native on-chain state machine. Everyone
   focuses on one slice (usually securitisation).

2. **ZK proofs for compliance**: This is cutting-edge. Using ZK to prove KYC,
   affordability, and sanctions compliance without exposing PII is exactly what
   regulators and institutions want but nobody has shipped at scale in mortgages.

3. **UK market focus**: The UK mortgage market is ~£1.6 trillion outstanding and
   deeply broken from a process perspective (solicitors, land registry delays,
   chain-dependent transactions). Nobody is building blockchain infrastructure
   specifically for UK mortgages.

4. **Multi-vault wallet / data segregation**: Novel UX concept. Mortgages are
   document-heavy; giving wallets structured storage with permission-gated access
   is a real innovation.

5. **Borrower-centric design**: Everyone else approaches from the
   lender/investor side. Your concept starts with the borrower and works outward.
   This is a moat — once borrowers are on your platform, lenders follow.

6. **The Mortgage Instrument Token (MIT) as a first-class object**: Making the
   mortgage a rich, stateful on-chain object (not just an NFT) with enforceable
   lifecycle transitions is architecturally superior to bolting mortgage logic
   onto a general-purpose chain.

### The TAM Is Enormous

- UK outstanding mortgage debt: ~£1.6 trillion.
- UK new mortgage lending per year: ~£250 billion.
- Global mortgage market: ~$12 trillion (US alone), ~$33 trillion globally.
- Mortgage origination fees alone (UK): ~£2–4 billion/year.
- Even capturing 0.1% of UK mortgage flow = £250 million on-chain annually.

---

## 3. Honest Assessment: What's Hard / Risky

### Risk 1: Regulatory Complexity (HIGH)

Mortgages are among the most heavily regulated financial products. In the UK:
- **FCA regulation**: Mortgage lending and advice are FCA-regulated activities.
  Your chain doesn't lend, but smart contracts that automate lending decisions
  could fall under regulation.
- **Consumer Duty**: The FCA's Consumer Duty (2023) requires firms to deliver
  good outcomes. If a smart contract makes a bad lending decision, who's liable?
- **GDPR**: Borrower data on any chain — even hashed — needs careful GDPR
  analysis. "Right to erasure" vs. blockchain immutability is a live legal debate.
- **Electronic signatures**: UK law (Electronic Communications Act 2000 + Law
  Commission reports) supports electronic deeds but there's no equivalent of the
  US UETA/ESIGN that Figure relies on for transferable records.

**Mitigation**: Start in the FCA sandbox. Get legal opinions early. Design the
chain so that personal data never touches the chain — only proofs and hashes.

### Risk 2: Institutional Adoption Inertia (HIGH)

- UK mortgage lenders (Halifax, Nationwide, Barclays, NatWest) are conservative
  and slow-moving.
- Integration requires connecting to existing systems: Equifax/Experian credit
  checks, Land Registry, conveyancing platforms, payment rails (Faster Payments,
  BACS).
- Selling to a bank's mortgage division takes 12–24 months minimum.

**Mitigation**: Don't sell to banks first. Start with specialist/challenger
lenders (Atom Bank, Kensington, Together Money, Landbay) who are more tech-forward.
Or start with the broker/intermediary layer, which is less regulated and more
fragmented.

### Risk 3: The "L1 vs. Appchain vs. L2" Question (MEDIUM)

Your concept could work as:
- A standalone L1 (what you described).
- A Cosmos SDK appchain (like Figure's Provenance).
- An Ethereum L2/rollup (like a mortgage-specific rollup).
- A Hyperledger Besu permissioned network.

**The case for L1**: Maximum control, native primitives, independent tokenomics.
**The case against L1**: Hardest to build, hardest to bootstrap validators,
no existing DeFi/liquidity to tap into.
**Pragmatic recommendation**: Build as an **appchain** (Cosmos SDK or sovereign
rollup on Ethereum) initially, with a migration path to sovereign L1 if traction
justifies it. This gives you:
- Faster time-to-market (6–9 months vs. 18 months for a custom L1).
- Interoperability with existing DeFi (via IBC or Ethereum bridging).
- Lower bootstrapping cost (fewer validators needed).
- Option value: if the concept works, upgrade to sovereign L1 later.

### Risk 4: ZK Proof Maturity (MEDIUM)

- ZK proofs for identity/compliance are still early. Projects like Polygon ID,
  Worldcoin, and Sismo are working on this, but production deployments at scale
  (millions of users, legally binding proofs) are rare.
- Proving affordability (DTI ratios, stress tests) via ZK requires the prover
  to have access to verified data (bank statements, payslips). Who runs the
  prover? How do you trust the input data?
- ZK circuit development is specialised and expensive.

**Mitigation**: Start with simple attestation-based compliance (signed statements
from approved verifiers) and layer ZK proofs in as a Phase 2 feature. Don't
make ZK a launch blocker.

### Risk 5: Why Would a Borrower Care? (MEDIUM)

- Borrowers don't choose their mortgage technology — they choose their rate and
  lender.
- The borrower UX benefits (faster completion, portable mortgage history,
  transparent process) are real but hard to market directly.
- B2B adoption (lenders/brokers using your infrastructure) is the realistic
  path — the borrower experience improves as a side effect.

**Mitigation**: Position as B2B infrastructure, not a consumer product. The
borrower benefits from better UX without knowing they're on a blockchain.

---

## 4. Revised Architecture Recommendations

Based on your detailed concept and the competitive landscape, here's what I'd
adjust from the generic L1 design:

### 4a. Consensus: Permissioned BFT (Not Open DPoS)

For a mortgage chain, you don't want anonymous validators. You want:
- **Permissioned validator set**: Lenders, servicers, solicitors, and approved
  infrastructure providers run validators.
- **IBFT or Tendermint BFT**: Proven, battle-tested, fast finality.
- **Validator requirements**: FCA-regulated entity or approved service provider.
- This matches the institutional trust model and avoids the "why should NatWest
  trust a random anonymous validator?" problem.

### 4b. Token Model: Utility-Only (Initially)

A speculative token makes institutional adoption harder. Instead:
- **Gas token**: Used only for transaction fees (state transitions, proof
  verification, document anchoring).
- **Staking**: Validators stake tokens as collateral (slashable for misbehaviour).
- **No trading incentive**: Don't launch on DEXes initially. This is infrastructure,
  not a trading token.
- **Revenue model**: Transaction fees paid by institutions, not retail speculators.
- **Later**: Once the platform has traction, introduce governance and broader
  tokenomics.

### 4c. Settlement: Off-Chain Rails First, On-Chain Stable Later

- UK mortgage payments happen via BACS/Faster Payments. Don't fight this.
- Record payment events on-chain (oracle attests that payment was received).
- mGBP stable token is a Phase 2 feature, pending regulatory clarity on
  GBP-denominated stablecoins (the UK Digital Securities Sandbox and potential
  stablecoin legislation may open this door).

### 4d. MVP Scope (What to Build First)

Phase 1 MVP (6–9 months):
1. Permissioned chain (Cosmos SDK or Hyperledger Besu).
2. Mortgage Instrument Token (MIT) with lifecycle state machine.
3. Role-based access control (borrower, broker, lender, solicitor, servicer).
4. Document anchoring (hash + reference to off-chain storage).
5. Simple attestation-based KYC (signed by approved verifiers).
6. Payment event ingestion (oracle records off-chain payments).
7. Lender dashboard + borrower portal.

Phase 2 (Months 9–15):
8. ZK proof integration for KYC/affordability.
9. Claims tokens for securitisation.
10. Multi-vault wallet with structured document storage.
11. Land Registry oracle integration.
12. API integrations with UK credit bureaus.

Phase 3 (Months 15–24):
13. Stable settlement token (mGBP or integration with existing GBP stablecoin).
14. Secondary market for mortgage-backed claims.
15. Cross-chain bridge (if moving to sovereign L1).
16. Regulator read-only access portal.

---

## 5. Competitive Moat Analysis

| Moat Type | Strength | Notes |
|---|---|---|
| **Network effects** | STRONG (if achieved) | Once lenders and borrowers are on-platform, switching costs are high |
| **Regulatory compliance** | STRONG | First to get FCA sandbox approval + production license wins |
| **Data moat** | STRONG | Canonical mortgage state history becomes irreplaceable |
| **Technical moat** | MODERATE | Smart contract logic is replicable, but the full system is complex |
| **Brand/trust** | MODERATE | Institutional trust takes years to build but is sticky |
| **Token economics** | LOW (initially) | Utility token doesn't create speculative moat |

---

## 6. The Bottom Line

### Is this niche populated?

**Partially.** Figure/Provenance owns the US secondary mortgage market niche.
MQube has made early moves in UK mortgage securitisation. But the **full
lifecycle, borrower-centric, ZK-private, UK-focused mortgage L1** you described?
**Nobody is building that.** The closest competitor (Figure) is architecturally
and geographically distant from your concept.

### Is it worth building?

**Yes, with caveats:**
1. Start as an appchain, not a custom L1 — faster to market, lower risk.
2. Start with one lender partner and one use case (e.g., buy-to-let or specialist
   lending, which is less regulated and more innovation-friendly).
3. Don't let ZK proofs block your MVP — use attestations first.
4. The regulatory path is the hardest part, not the technology. Budget 30% of
   your effort for legal/compliance.
5. B2B revenue model from day 1 — don't rely on token speculation for funding.

### What would make this a billion-dollar outcome?

If you achieve canonical mortgage state for even 5% of UK new mortgage
originations (~£12.5B/year), and charge 5-10 basis points for on-chain
lifecycle management, that's £6.25M–£12.5M in annual revenue from the UK alone.
Expand to Europe and the numbers multiply rapidly. The mortgage market is so
enormous that even tiny penetration rates produce significant outcomes.

---

## 7. Key Market Data (Reference)

| Metric | Value | Source |
|---|---|---|
| Figure total originations | $21B+ (cumulative) | HousingWire, Jan 2026 |
| Figure Q4 2025 volume | $2.705B (131% YoY growth) | Figure earnings |
| Figure 2024 revenue | $339M adjusted net revenue | Pantera Capital |
| MQube tokenised debt | £1.3B ($1.7B) | FinTech Weekly, Oct 2025 |
| Liquid Mortgage RMBS | $431M single deal | Ledger Insights |
| Beeline transactions | 5 completed, 25+ pipeline | GlobeNewsWire, Oct 2025 |
| US mortgage origination (annual) | ~$2 trillion | MBA |
| UK mortgage origination (annual) | ~£250-300 billion | UK Finance |
| UK outstanding mortgage debt | ~£1.6 trillion | Bank of England |
| Global mortgage market | ~$33 trillion | Various |
| Blockchain mortgage cost savings | 20-40% origination, 10-15% servicing | Accenture/MBA |
| MISMO estimated closing time reduction | 30%+ | MISMO |
| ZK-KYC market (2025→2032) | $83.6M → $903.5M (40.5% CAGR) | Industry reports |
| Deloitte tokenised real estate projection | $4 trillion by 2035 | Deloitte |
| Figure market share of US origination | ~0.5% | Calculated |

### ZK Proof Readiness for Mortgages

| Component | Readiness | Who's Doing It |
|---|---|---|
| ZK-KYC (identity verification) | Production-ready | zkMe, zkPass, Polygon ID |
| ZK income/asset verification | Prototype/early | zkTLS (DECO/Stanford), Humanity Protocol |
| ZK affordability proofs (DTI) | Theoretical | No production implementation found |
| ZK sanctions screening | Production-ready | zkMe non-membership proofs |
| ZK credit score verification | Prototype | Research-stage |
| Full ZK mortgage underwriting pipeline | **Does not exist** | **Open opportunity** |

### Regulatory Landscape

| Jurisdiction | Status | Key Frameworks |
|---|---|---|
| US | Accelerating | GENIUS Act (stablecoins), SEC Crypto Task Force, eSign/UETA (eNotes) |
| UK | Proactive | FCA Digital Securities Sandbox, FCA Stablecoin Sandbox, HMLR digital deeds |
| EU | Developing | MiCA (crypto assets), no mortgage-specific framework |

### ING Bank ZK Mortgage Precedent

ING Bank has used ZK proofs to verify mortgage applicants' financial status
without revealing exact account balances — this is the most direct production
use of ZK in mortgage underwriting found in the research. This validates
that the concept works at a basic level; the opportunity is to build it as a
protocol-level feature rather than a bank-internal tool.
