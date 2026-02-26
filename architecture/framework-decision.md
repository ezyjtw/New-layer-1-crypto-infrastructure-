# Framework Decision: Polygon CDK Enterprise

**Decision date**: February 2026
**Status**: DECIDED
**Decision**: Build the UK mortgage chain on **Polygon CDK Enterprise**

---

## Decision Criteria (Weighted)

| Criterion | Weight | CDK Enterprise | Avalanche Evergreen | Arbitrum Orbit |
|---|---|---|---|---|
| Minimise upfront cost (total to production) | 30% | **$80K-$189K** | $308K-$615K | $324K-$633K |
| Maximise product usefulness | 25% | **ZK-native + RBAC + private explorer** | KYC/NTT gating | Must build everything |
| ZK compliance proofs | 15% | **Native (free)** | Bolt-on (~$100K-$200K) | Bolt-on (~$100K-$200K) |
| EVM wallet compatibility | 10% | MetaMask, all EVM wallets | MetaMask, all EVM wallets | MetaMask, all EVM wallets |
| Time to production | 10% | 2-6 weeks (RaaS) / 2-4 months (DIY) | 1-2 weeks / 2-4 months | 2-4 weeks |
| Developer ecosystem | 5% | ~6,400 Polygon + full Ethereum pool | Declining (-18.63%) | Full Ethereum pool |
| Institutional custody path | 5% | Fireblocks (EVM chain request) | Fireblocks (EVM chain request) | Fireblocks (EVM chain request) |

**CDK Enterprise wins on cost-adjusted usefulness by a wide margin.**

---

## What CDK Enterprise Gives Us (Included, No Build Required)

1. **ZK validity proofs** for every state transition — mathematically impossible
   to generate a proof for an invalid transition. This is the settlement
   security model, not a bolt-on.

2. **Role-based access control** at the protocol level — lenders, solicitors,
   borrowers, servicers, regulators each get distinct permission sets enforced
   below the smart contract layer.

3. **Identity and KYC tooling** — built-in onboarding for permissioned
   participants.

4. **Private block explorer** — mortgage data is not on public Etherscan.
   Only authorised participants see transaction details.

5. **Confidential settlement** with **selective disclosure** — the FCA gets
   read-only audit access to specific data without seeing everything.

6. **Custom native token** for transaction fees — can use GBP stablecoin
   or project token.

7. **Agglayer interoperability** — cross-chain settlement without sacrificing
   privacy.

8. **Full EVM compatibility** — Solidity, Hardhat, Foundry, ethers.js,
   MetaMask, Ledger, Trezor all work out of the box.

9. **Direct upgrade path from Hyperledger Besu** — relevant for UK bank
   partners already running Besu infrastructure.

---

## What We Must Build (Application Layer)

1. **Mortgage Instrument Token (MIT)** — ERC-721 + custom extensions for
   mortgage lifecycle state machine (Solidity).

2. **Mortgage State Machine contracts** — application, valuation, offer,
   exchange, completion, servicing, redemption.

3. **Document Anchoring** — hash-reference contracts pointing to off-chain
   document storage (IPFS or institutional document management).

4. **ZK Compliance Circuits** — application-level ZK proofs for:
   - KYC verification without revealing PII
   - Affordability checks without revealing salary
   - Sanctions screening without revealing identity
   - (These leverage CDK's native ZK infrastructure)

5. **Oracle integration** — property valuations, interest rate feeds, GBP
   price feeds.

6. **Role Registry** — mapping on-chain addresses to institutional roles
   (Lender, Solicitor, Borrower, Servicer, Regulator).

7. **SDK and API** — TypeScript SDK for dApp integration, REST API for
   institutional systems.

8. **Frontend** — borrower portal, lender dashboard, solicitor interface.

---

## What We Do NOT Build (CDK Enterprise Handles It)

| Component | Custom L1 Cost | CDK Enterprise |
|---|---|---|
| Consensus engine | $500K-$1M (6-12 months, 4 engineers) | Inherited |
| Virtual machine | $300K-$600K (4-8 months, 3 engineers) | Inherited (zkEVM) |
| Networking layer | $200K-$400K (4-6 months, 2 engineers) | Inherited |
| State storage | $150K-$300K (3-4 months, 1 engineer) | Inherited |
| P2P gossip protocol | $100K-$200K (2-3 months, 1 engineer) | Inherited |
| Block explorer | $50K-$100K (2-3 months, 1 engineer) | Included (private) |
| Bridge to Ethereum | $100K-$200K (2-4 months, 2 engineers) | Included |
| ZK proof infrastructure | $200K-$400K (4-8 months, 2 engineers) | Native |
| RBAC framework | $50K-$100K (1-2 months, 1 engineer) | Included |
| **Total avoided** | **$1.65M-$3.3M** | **$0** |

**Engineering team reduction: from 21-28 engineers (custom L1) to 4-8 engineers
(CDK Enterprise application layer).**

---

## Infrastructure Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER (WE BUILD)              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Mortgage  │  │ Document │  │   ZK     │  │   Role     │  │
│  │ Lifecycle │  │ Anchoring│  │ Compliance│  │  Registry  │  │
│  │ Contracts │  │ Contract │  │ Circuits │  │  Contract  │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
├───────┴──────────────┴────────────┴───────────────┴─────────┤
│                CDK ENTERPRISE LAYER (INCLUDED)               │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌───────────┐  │
│  │  RBAC    │  │ Identity  │  │ Private  │  │ Selective  │  │
│  │  Engine  │  │ & KYC     │  │ Explorer │  │ Disclosure │  │
│  └──────────┘  └───────────┘  └──────────┘  └───────────┘  │
├─────────────────────────────────────────────────────────────┤
│                   zkEVM EXECUTION (INCLUDED)                 │
│  Full Ethereum compatibility · ZK validity proofs            │
│  Solidity/Vyper · Hardhat/Foundry · ethers.js/web3.js        │
├─────────────────────────────────────────────────────────────┤
│                SETTLEMENT TO ETHEREUM L1 (INCLUDED)          │
│  ZK proofs posted to Ethereum · Agglayer for cross-chain     │
├─────────────────────────────────────────────────────────────┤
│                 DATA AVAILABILITY (CONFIGURABLE)             │
│  Option A: Ethereum DA (highest security, highest cost)      │
│  Option B: Validium (permissioned DAC — recommended)         │
│  Option C: Celestia/EigenDA (alt-DA, cost-optimised)         │
└─────────────────────────────────────────────────────────────┘
```

---

## Monthly Infrastructure Cost Estimate

| Component | Provider | Monthly Cost |
|---|---|---|
| CDK chain hosting | Zeeve RaaS or self-hosted | $3,000-$5,000 |
| ZK prover | Shared prover or dedicated | $1,000-$3,000 |
| Data availability | Validium (DAC members host) | $200-$500 |
| RPC nodes (2 regions) | Self-hosted or Alchemy | $500-$1,500 |
| Off-chain document storage | IPFS + Filecoin pinning | $200-$500 |
| Monitoring + alerting | Grafana + PagerDuty | $200-$500 |
| **Total** | | **$5,100-$11,000/month** |

Year 1 infrastructure: **$61K-$132K**

---

## Risk Register

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| CDK Enterprise is new (2025) | High | Medium | Libre deployment validates the regulated finance use case. Monitor closely. |
| ZK prover costs spike | Medium | Low | Validium mode reduces proving load. Prover costs trending down 50%+ YoY. |
| Polygon ecosystem risk | High | Low | EVM portability means migration to Arbitrum Orbit or standalone zkEVM is feasible. Smart contracts are portable. |
| Fireblocks custom chain onboarding delay | Medium | Medium | Begin CSM engagement in parallel with development. EVM base simplifies integration. |
| FCA regulatory change | High | Low | CDK Enterprise's selective disclosure aligns with current FCA direction. Consult legal counsel. |
| Agglayer maturation delays | Low | Medium | Not critical for MVP. Cross-chain is a post-launch feature. |

---

## Fallback Path

If CDK Enterprise proves unsuitable after initial development (3-month
evaluation period), the fallback is **Avalanche Evergreen L1**:

- All Solidity smart contracts port directly (EVM → EVM).
- Lose ZK-native proofs (must bolt on Solidity verifiers).
- Gain institutional name association (JP Morgan, BlackRock).
- Cheapest infrastructure option ($1.3K-$5K/month).
- KYC/NTT gating replaces CDK Enterprise RBAC.

The EVM portability of our application layer means this fallback costs weeks of
migration work, not months of rewrite.
