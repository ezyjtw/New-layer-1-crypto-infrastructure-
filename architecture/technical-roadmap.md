# Technical Architecture & Implementation Roadmap

> **Framework**: Polygon CDK Enterprise (ZK Rollup / Validium on Ethereum)
> **Previous version**: Custom L1 from scratch (18 months, 21-28 engineers)
> **Revised**: Build on CDK Enterprise (6 months, 4-8 engineers)

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    USER-FACING LAYER (WE BUILD)              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Borrower │  │ Lender   │  │Solicitor │  │ Regulator  │  │
│  │ Portal   │  │Dashboard │  │Interface │  │ Dashboard  │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
├───────┴──────────────┴────────────┴───────────────┴─────────┤
│                      SDK / API LAYER (WE BUILD)              │
│  TypeScript SDK (ethers.js-compatible)                       │
│  REST API for institutional systems · WebSocket feeds        │
├─────────────────────────────────────────────────────────────┤
│               SMART CONTRACT LAYER (WE BUILD — Solidity)     │
│  ┌─────────────────────┐  ┌──────────────────────────────┐  │
│  │ Mortgage Instrument  │  │   ZK Compliance Circuits     │  │
│  │ Token (ERC-721+)     │  │  (KYC, Affordability, AML)   │  │
│  └─────────┬───────────┘  └──────────────┬───────────────┘  │
│  ┌─────────────────────┐  ┌──────────────────────────────┐  │
│  │ Document Anchoring  │  │   Oracle Integration          │  │
│  │ (hash references)   │  │  (valuations, rates, GBP)     │  │
│  └─────────┬───────────┘  └──────────────┬───────────────┘  │
│  ┌─────────────────────┐  ┌──────────────────────────────┐  │
│  │ Role Registry       │  │   Mortgage State Machine      │  │
│  │ (address → role)    │  │  (lifecycle transitions)      │  │
│  └─────────────────────┘  └──────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│              CDK ENTERPRISE LAYER (INCLUDED — NO BUILD)      │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Protocol │  │ Identity  │  │ Private  │  │ Selective  │  │
│  │  RBAC    │  │ & KYC     │  │ Explorer │  │ Disclosure │  │
│  └──────────┘  └───────────┘  └──────────┘  └───────────┘  │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Custom   │  │ Confid.   │  │ Agglayer │  │ Ethereum   │  │
│  │ Gas Token│  │ Settlement│  │ Interop  │  │ Bridge     │  │
│  └──────────┘  └───────────┘  └──────────┘  └───────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    zkEVM EXECUTION (INHERITED)               │
│  Full Ethereum compatibility · ZK validity proofs            │
│  Solidity/Vyper · Hardhat/Foundry · ethers.js/web3.js        │
├─────────────────────────────────────────────────────────────┤
│                 DATA AVAILABILITY (CONFIGURABLE)             │
│  Validium mode (permissioned DAC — recommended for MVP)      │
│  Ethereum DA or Celestia/EigenDA available as upgrades       │
├─────────────────────────────────────────────────────────────┤
│                SETTLEMENT TO ETHEREUM L1 (INHERITED)         │
│  ZK proofs posted to Ethereum mainnet for finality           │
└─────────────────────────────────────────────────────────────┘
```

---

## Implementation Language & Stack

| Component | Language | Rationale |
|---|---|---|
| Smart contracts | Solidity | Standard for zkEVM, full tooling/auditor coverage |
| ZK compliance circuits | Circom or Noir | ZK DSLs with CDK-compatible proof systems |
| TypeScript SDK | TypeScript | ethers.js pattern, broadest developer reach |
| REST API | TypeScript (Node.js) | Fast iteration, easy hiring |
| Frontend (portals) | TypeScript (Next.js) | SSR, rapid development, React ecosystem |
| Off-chain services | TypeScript or Go | Oracle relayers, event indexers |
| Infrastructure | Terraform + Docker | Reproducible deployments |

**Note**: No Rust, no custom consensus, no custom VM, no custom networking.
CDK Enterprise handles all infrastructure-layer concerns.

---

## Development Phases

### Phase 0: Chain Deployment & Configuration (Weeks 1–4)

**Goal**: Running CDK Enterprise chain on testnet with RBAC and identity
configured.

**Deliverables**:
- [ ] CDK Enterprise testnet deployment (via Zeeve RaaS or manual)
- [ ] Chain ID registration and RPC endpoint configuration
- [ ] RBAC role definitions: Lender, Solicitor, Borrower, Servicer, Regulator
- [ ] Identity/KYC onboarding flow configuration
- [ ] Private block explorer setup
- [ ] Selective disclosure rules for FCA regulator role
- [ ] Data availability committee setup (Validium mode)
- [ ] Custom gas token configuration (or ETH-denominated fees)
- [ ] MetaMask chain configuration (chainlist-compatible)
- [ ] Basic monitoring (Grafana + chain metrics)

**Team**: 2 engineers (1 DevOps/infra, 1 smart contract)

### Phase 1: Core Smart Contracts (Weeks 4–10)

**Goal**: Mortgage lifecycle fully representable on-chain.

**Deliverables**:
- [ ] **Role Registry contract** — maps addresses to roles, integrates with
      CDK Enterprise RBAC
- [ ] **Mortgage Instrument Token (MIT)** — ERC-721 with extended metadata:
      property address hash, LTV, term, rate type, status
- [ ] **Mortgage State Machine** — enforceable lifecycle transitions:
      `Application → Valuation → Offer → Exchange → Completion → Servicing → Redemption`
- [ ] **Document Anchoring contract** — stores (hash, URI, timestamp, signer)
      tuples. Off-chain documents in IPFS or institutional DMS
- [ ] **Access control modifiers** — function-level guards tied to Role Registry
      (e.g., only Lender can call `issueOffer()`, only Solicitor can call
      `confirmExchange()`)
- [ ] **Event emission** for all state transitions (for indexing and audit trail)
- [ ] Unit tests (Hardhat) with 90%+ coverage
- [ ] Foundry fuzz tests for state machine transitions

**Team**: 3 engineers (2 smart contract, 1 testing)

### Phase 2: ZK Compliance Layer (Weeks 8–14, overlaps with Phase 1)

**Goal**: Privacy-preserving compliance proofs working on-chain.

**Deliverables**:
- [ ] **ZK-KYC circuit** — Borrower proves "I have passed KYC with an
      FCA-authorised provider" without revealing identity. Proof verified
      on-chain by the Mortgage State Machine before `Application` state.
- [ ] **ZK-Affordability circuit** — Borrower proves "My income exceeds X
      multiple of the mortgage payment" without revealing exact salary.
      Used at `Offer` stage.
- [ ] **ZK-Sanctions circuit** — Proves address is not on OFAC/HMT sanctions
      list without revealing the list check details.
- [ ] **Verifier contracts** — On-chain Groth16 or PLONK verifiers deployed
      as Solidity contracts. Leverage CDK's native ZK infrastructure for
      proof generation efficiency.
- [ ] **Trusted setup** (if Groth16) or universal setup (if PLONK/Halo2)
- [ ] **Integration with CDK selective disclosure** — Regulator role can
      request full disclosure; other roles see only proof validity.
- [ ] Integration tests: full mortgage flow with ZK proofs at each gate

**Team**: 2 engineers (1 ZK specialist, 1 smart contract integration)

### Phase 3: Oracle & External Integrations (Weeks 10–16)

**Goal**: Off-chain data (property valuations, rates) available on-chain.

**Deliverables**:
- [ ] **Property valuation oracle** — Relayer pulls from UK Land Registry /
      RICS-certified valuers, posts on-chain with multi-sig attestation
- [ ] **Interest rate feed** — Bank of England base rate, SONIA, posted daily
- [ ] **GBP/ETH price feed** — For gas cost estimation in GBP terms
- [ ] **Land Registry integration** — Title verification hash comparison
      (off-chain service posts attestation on-chain)
- [ ] **Chainlink or custom oracle** — Evaluate Chainlink CCIP for CDK
      Enterprise compatibility vs. custom relayer
- [ ] Oracle data freshness and liveness checks in smart contracts

**Team**: 2 engineers (1 backend/oracle, 1 smart contract)

### Phase 4: SDK, API & Frontend (Weeks 12–20, parallel with Phase 3)

**Goal**: Usable interfaces for all participant roles.

**Deliverables**:
- [ ] **TypeScript SDK** — ethers.js-compatible, wraps all contract
      interactions with typed methods:
      `sdk.mortgage.apply()`, `sdk.mortgage.issueOffer()`,
      `sdk.document.anchor()`, `sdk.compliance.submitKYCProof()`
- [ ] **REST API** — For institutional systems that cannot run Web3 libraries.
      Standard HTTP endpoints, API key auth, webhook notifications.
- [ ] **Borrower Portal** (Next.js) — Apply for mortgage, upload documents,
      submit ZK proofs, track status, connect MetaMask
- [ ] **Lender Dashboard** (Next.js) — Review applications, issue offers,
      manage portfolio, view compliance status
- [ ] **Solicitor Interface** (Next.js) — Confirm exchanges, upload title
      documents, trigger completion
- [ ] **Regulator Dashboard** (Next.js) — FCA read-only view with selective
      disclosure, audit trail, compliance analytics
- [ ] **Event indexer** (SubGraph or custom) — Index all chain events for
      fast querying

**Team**: 4 engineers (1 SDK/API, 2 frontend, 1 indexer)

### Phase 5: Security & Audit (Weeks 18–22)

**Goal**: Production-ready security posture.

**Deliverables**:
- [ ] Internal security review (threat modelling for all contracts)
- [ ] External audit: Smart contracts (OpenZeppelin, Trail of Bits, or similar)
- [ ] External audit: ZK circuits (specialist ZK auditor)
- [ ] Penetration testing of API, frontend portals, RPC endpoints
- [ ] Fuzz testing campaign (Foundry + Echidna)
- [ ] Incident response playbook
- [ ] FCA Digital Securities Sandbox pre-application review

**Team**: 1 internal security + 2 external audit firms

**Estimated audit costs**: $80K-$150K (smart contracts + ZK circuits)

### Phase 6: Mainnet Launch (Week 22–24)

**Goal**: Production chain with first mortgage pilot.

**Deliverables**:
- [ ] CDK Enterprise mainnet deployment
- [ ] Fireblocks integration (begin CSM engagement in Phase 3)
- [ ] First lender partner onboarded (KYC'd, role assigned, wallet connected)
- [ ] First solicitor partner onboarded
- [ ] First borrower pilot (1-5 mortgages end-to-end)
- [ ] Monitoring dashboard (24/7 alerting)
- [ ] On-call rotation for first 30 days
- [ ] FCA Digital Securities Sandbox application submitted

### Phase 7: Post-Launch Growth (Months 6–12)

**Goal**: Scale from pilot to production volume.

**Deliverables**:
- [ ] 3+ lender partners onboarded
- [ ] 10+ solicitor firms onboarded
- [ ] 100+ mortgages processed end-to-end
- [ ] Secondary market contracts (mortgage-backed token trading)
- [ ] Securitisation contracts (pool mortgages into tranched instruments)
- [ ] Mobile-optimised borrower experience
- [ ] Institutional custody confirmation (Fireblocks, Copper, or similar)
- [ ] Cross-chain settlement via Agglayer (if needed)
- [ ] Performance optimisation based on production data

---

## Infrastructure Requirements

### CDK Enterprise Node (via Zeeve RaaS — Recommended for MVP)

| Component | Specification |
|---|---|
| RaaS provider | Zeeve or self-hosted |
| DA mode | Validium (permissioned DAC) |
| ZK prover | Shared (RaaS-managed) |
| RPC endpoints | 2+ geographic regions (UK + EU) |
| Block explorer | CDK Enterprise private explorer |
| Monitoring | Grafana + PagerDuty |

### Self-Hosted Alternative

| Component | Specification |
|---|---|
| Sequencer node | 16 cores, 64 GB RAM, 1 TB NVMe |
| Aggregator node | 16 cores, 64 GB RAM, 500 GB NVMe |
| ZK prover | 32+ cores, 128 GB RAM (GPU optional) |
| RPC nodes (x2) | 8 cores, 32 GB RAM, 500 GB NVMe |
| DAC nodes (x3-5) | 4 cores, 16 GB RAM, 200 GB SSD |

### Cloud Deployment Options

| Provider | Sequencer + Aggregator | Monthly Cost |
|---|---|---|
| AWS (London) | m6i.4xlarge + r6i.4xlarge | ~$1,500 |
| GCP (London) | n2-standard-16 + n2-highmem-16 | ~$1,400 |
| Hetzner (EU) | AX102 dedicated | ~$150 |

---

## Engineering Team Structure

| Role | Count | Phase Needed |
|---|---|---|
| Smart Contract Engineer (Solidity) | 2 | Phase 0+ |
| ZK Engineer (Circom/Noir) | 1 | Phase 2+ |
| Backend Engineer (TypeScript/Node) | 1–2 | Phase 3+ |
| Frontend Engineer (React/Next.js) | 2 | Phase 4+ |
| DevOps/Infra | 1 | Phase 0+ |
| Security Engineer | 1 (part-time) | Phase 5 |
| **Total** | **4–8** | |

**Previous plan**: 21–28 engineers for custom L1.
**Revised**: 4–8 engineers for CDK Enterprise application layer.
**Savings**: 13–20 engineer-years of effort eliminated.

---

## Timeline Comparison

| Milestone | Custom L1 (old plan) | CDK Enterprise (new plan) |
|---|---|---|
| First transaction on testnet | Month 4 | **Week 2** |
| Smart contracts deployed | Month 12 | **Week 8** |
| ZK proofs working | Month 15 | **Week 14** |
| Security audit complete | Month 18 | **Week 22** |
| First mortgage on mainnet | Month 20+ | **Week 24 (Month 6)** |
| Production volume | Month 24+ | **Month 9–12** |

**Time saving: 12–14 months.**

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Smart contract exploit | Critical | 2 external audits + fuzz testing + formal verification of state machine |
| ZK circuit bug | Critical | Specialist ZK audit + extensive test vectors + trusted setup ceremony |
| CDK Enterprise limitation | High | EVM portability → fallback to Avalanche Evergreen (weeks, not months) |
| Fireblocks onboarding delay | Medium | Begin CSM engagement in Phase 3; backup plan with BitGo or Copper |
| FCA sandbox rejection | High | Legal counsel + pre-application review + alignment with DSS criteria |
| ZK prover downtime | Medium | Redundant prover setup; Validium mode tolerates prover delays |
| Zeeve RaaS reliability | Medium | Self-hosted fallback ready; CDK is open source |
| Key person risk | Medium | Documentation + bus factor ≥ 2 for all components |
