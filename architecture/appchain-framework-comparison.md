# Appchain Framework Comparison for Mortgage-Focused Chain

## Requirements Checklist (What the Mortgage Chain Needs)

| Requirement | Priority | Why |
|---|---|---|
| **Permissioned/semi-permissioned** | CRITICAL | Regulated participants only (lenders, solicitors, servicers) |
| **Role-based access control** | CRITICAL | Different roles have different permissions on mortgage state |
| **Wallet/custody integration** | CRITICAL | Institutional custody (Fireblocks, Copper) must work day 1 |
| **Consumer wallet support** | HIGH | Borrowers need easy onboarding (MetaMask, WalletConnect, mobile) |
| **EVM compatibility** | HIGH | Largest developer pool, tooling, auditor coverage |
| **ZK proof verification** | HIGH (Phase 2) | Privacy-preserving compliance (KYC, affordability) |
| **Deterministic finality** | HIGH | Mortgages need instant confirmation, no reorgs |
| **Document anchoring** | MEDIUM | Hash references to off-chain storage |
| **Custom state machine** | MEDIUM | Mortgage lifecycle transitions as native protocol logic |
| **Interoperability** | MEDIUM | Bridge to Ethereum for DeFi/liquidity |
| **Hardware wallet support** | MEDIUM | Ledger/Trezor for institutional key management |
| **Account abstraction** | MEDIUM | Multi-sig, approval workflows, social recovery |
| **Low infrastructure cost** | LOW | Institutional participants can absorb reasonable costs |

---

## Framework-by-Framework Analysis

### 1. Cosmos SDK + CometBFT

**What it is**: Modular blockchain framework. Build sovereign appchains with
custom modules. Tendermint/CometBFT consensus gives instant BFT finality.
IBC (Inter-Blockchain Communication) for cross-chain interoperability.

**Proven for mortgages**: Figure/Provenance runs on Cosmos SDK and has
originated $21B+ in home equity. This is the only framework with a
production-proven mortgage use case.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Excellent** | Fully customisable — you control the validator set, can add permissioned modules, and Provenance demonstrates this works for regulated finance. Custom RBAC via SDK modules. |
| Wallet (Consumer) | **Weak** | Keplr and Leap are the main wallets. No MetaMask support natively. Borrowers won't know what Keplr is. |
| Wallet (Institutional) | **Good** | Fireblocks added Provenance support in 2025. Cosmos Hub also supported. Custom Cosmos appchains need Fireblocks engagement to add. |
| EVM Compatibility | **Partial** | Not native EVM. Would need Ethermint/Evmos-style EVM module, which adds complexity. Or use CosmWASM (Rust-based smart contracts). |
| ZK Proof Support | **Moderate** | No native ZK verification. Would need custom module with Groth16/PLONK verifier. Possible but requires engineering effort. |
| Finality | **Excellent** | CometBFT gives deterministic BFT finality in 1-3 seconds. No reorgs. |
| Custom State Machine | **Excellent** | This is Cosmos SDK's core strength. You define custom modules in Go/Rust with full control over state transitions. Perfect for the Mortgage Instrument Token lifecycle. |
| Interoperability | **Good** | IBC connects to 50+ Cosmos chains. Ethereum bridge via Gravity Bridge or Axelar. |
| Time to Launch | **6-9 months** | Mature framework, but requires Go/Rust expertise. |
| Infrastructure Cost | **$2K-$5K/month** | Self-hosted validators. No protocol tax. |
| Developer Ecosystem | **Medium** | ~1,200 monthly active devs (Cosmos ecosystem). Smaller than EVM but experienced. |

**Verdict**: Strong on permissioning, finality, and custom state machines. Weak
on consumer wallet UX and EVM tooling. The Figure/Provenance precedent is
powerful for institutional credibility. But borrowers would struggle with the
wallet experience.

---

### 2. OP Stack (Optimism Superchain)

**What it is**: Open-source framework for building Ethereum L2 optimistic
rollups. Powers Base (Coinbase), Worldchain, Zora, Mode, and 50+ chains.
MIT-licensed.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Weak** | Not designed for permissioned chains. No built-in RBAC. You'd need to build permissioning at the smart contract level, not the protocol level. The sequencer is centralised (you run it), which gives some control over transaction inclusion. |
| Wallet (Consumer) | **Excellent** | Full MetaMask, WalletConnect, Rainbow, Coinbase Wallet support out of the box. Any EVM wallet works. Borrowers add a network in one click. |
| Wallet (Institutional) | **Excellent** | Fireblocks supports Optimism and Base natively. Custom OP Stack chains need Fireblocks engagement but EVM compatibility makes it straightforward. |
| EVM Compatibility | **Excellent** | 100% EVM-equivalent. All Solidity tooling works. Hardhat, Foundry, Remix, all auditors. |
| ZK Proof Support | **Good** | EVM precompiles for elliptic curve operations. Solidity ZK verifier contracts (Groth16, PLONK) work out of the box. |
| Finality | **Mixed** | Soft finality from sequencer is instant (~2s). Hard finality depends on L1 (Ethereum) — 7-day challenge window for withdrawals. For your use case, soft finality is sufficient since participants trust the sequencer (you). |
| Custom State Machine | **Poor** | No custom protocol-level modules. Everything is smart contracts. Mortgage state machine would be a Solidity contract, not a native protocol feature. |
| Interoperability | **Excellent** | Native bridge to Ethereum. Part of Superchain — cross-chain messaging with other OP Stack chains. |
| Time to Launch | **2-4 weeks** (via RaaS) | Conduit, Caldera, or Gelato can deploy in days. Self-hosted takes 1-2 months. |
| Infrastructure Cost | **$3K-$5K/month** + **2.5% revenue or 15% profit** (Superchain tax) | RaaS (Conduit mainnet from $3K/mo + 7.5% sequencer profit). Plus DA costs (Ethereum expensive, alt-DA 10-100x cheaper). |
| Developer Ecosystem | **Massive** | 16K+ EVM developers. Largest talent pool by far. |

**Verdict**: Best wallet/custody experience and fastest time to market. The
consumer wallet story is unmatched — MetaMask works immediately. But no native
permissioning is a real problem for a regulated mortgage chain. You'd have to
build all access control in Solidity, which is less secure and harder to audit
than protocol-level enforcement. The Superchain tax (2.5% revenue) is also an
ongoing cost.

---

### 3. Arbitrum Orbit

**What it is**: Framework for building L2/L3 chains using Arbitrum's tech stack.
Powers chains like Xai (gaming), Degen Chain, Sanko, and Robinhood's upcoming
tokenised assets chain.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Moderate** | Supports "AnyTrust" chains with a permissioned Data Availability Committee (DAC). You control who's on the DAC. But transaction-level permissioning still needs smart contract logic. |
| Wallet (Consumer) | **Excellent** | Full EVM wallet support. MetaMask, WalletConnect, etc. |
| Wallet (Institutional) | **Good** | Fireblocks supports Arbitrum One. Custom Orbit chains need direct engagement with Fireblocks team. |
| EVM Compatibility | **Excellent** | EVM+ (superset of EVM with some extras like Stylus WASM support). |
| ZK Proof Support | **Good** | Same as OP Stack — EVM precompiles work. Plus Stylus allows Rust-based ZK verifiers (faster than Solidity). |
| Finality | **Mixed** | Similar to OP Stack. Soft finality from sequencer is fast. Hard finality depends on L1. |
| Custom State Machine | **Moderate** | Stylus allows WASM-based smart contracts (Rust, C++). This is closer to custom modules than pure Solidity but still not protocol-level. |
| Interoperability | **Good** | Bridge to Ethereum. Orbit-to-Orbit messaging. |
| Time to Launch | **2-4 weeks** (via RaaS) | Similar to OP Stack. |
| Infrastructure Cost | **$3K-$5K/month** + **10% profit share** (for independent chains; free if L3 on Arbitrum) | BSL license is more restrictive than OP Stack's MIT. |
| Developer Ecosystem | **Large** | EVM + Stylus (Rust) developers. |

**Verdict**: Similar to OP Stack but with two advantages: AnyTrust gives you a
permissioned DA committee, and Stylus gives you WASM/Rust smart contracts
(better for complex mortgage logic). The 10% profit share and BSL license are
downsides. Robinhood choosing Orbit for tokenised assets is a positive signal
for institutional use cases.

---

### 4. Avalanche Subnets (Evergreen)

**What it is**: Custom blockchains on the Avalanche network. Evergreen subnets
are specifically designed for institutional/regulated use cases with built-in
permissioning.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Excellent** | Evergreen subnets are purpose-built for institutional use. Native validator permissioning, allowlisted transactors, configurable privacy. Spruce testnet (institutional subnet) was the first — Fireblocks supported it. |
| Wallet (Consumer) | **Good** | Core Wallet (Avalanche native). MetaMask works for EVM subnets. |
| Wallet (Institutional) | **Good** | Fireblocks supports Avalanche C-chain and the Spruce subnet. Custom subnets need engagement but there's precedent. |
| EVM Compatibility | **Excellent** | EVM subnets are fully EVM-compatible. Can also build custom VMs. |
| ZK Proof Support | **Good** | EVM precompiles work. Custom VM could add native ZK verification. |
| Finality | **Excellent** | Avalanche consensus gives sub-second finality (~500ms). Deterministic for subnets. |
| Custom State Machine | **Good** | Custom VMs are supported (HyperSDK for high-performance custom VMs). Not as mature as Cosmos SDK modules but capable. |
| Interoperability | **Good** | Avalanche Warp Messaging (AWM) for cross-subnet communication. Bridges to Ethereum. |
| Time to Launch | **3-6 months** | More involved than OP Stack/Orbit. Validator coordination needed. |
| Infrastructure Cost | **$3K-$8K/month** | Subnet validators need hardware. No protocol tax. |
| Developer Ecosystem | **Medium** | ~2,000 active developers. |

**Verdict**: Evergreen subnets are the only framework explicitly designed for
institutional/regulated use cases. Built-in permissioning, Fireblocks support
via Spruce, and sub-second finality. The main weakness is slower time-to-market
and a smaller developer community than EVM L2s. But for a mortgage chain
targeting UK institutions, this is architecturally the best fit.

---

### 5. Polygon CDK

**What it is**: Chain Development Kit for building ZK-powered L2s connected via
the AggLayer. Powers Polygon zkEVM, Astar zkEVM, and others.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Moderate** | Validium mode allows permissioned data availability. Transaction-level permissioning via smart contracts. |
| Wallet (Consumer) | **Excellent** | Full EVM wallet support. |
| Wallet (Institutional) | **Moderate** | Fireblocks supports Polygon but custom CDK chains need direct engagement. Community posts show people struggling with this. |
| EVM Compatibility | **Excellent** | zkEVM — full EVM compatibility with ZK proofs built in. |
| ZK Proof Support | **Excellent** | ZK is the core architecture. ZK proofs for state validity are built in. Could potentially be extended for application-level ZK (KYC/compliance proofs). |
| Finality | **Good** | ZK proofs provide cryptographic finality once verified on L1. Faster than optimistic rollups. |
| Custom State Machine | **Poor** | Smart contracts only. No custom protocol modules. |
| Interoperability | **Good** | AggLayer for cross-chain liquidity. Bridge to Ethereum. |
| Time to Launch | **1-3 months** | CDK tooling is improving but ZK infrastructure is complex. |
| Infrastructure Cost | **$5K-$15K/month** | ZK proving costs are higher than optimistic rollups. Prover infrastructure is expensive. |
| Developer Ecosystem | **Large** | EVM developers + ZK specialists. |

**Verdict**: The ZK-native architecture is very appealing for a mortgage chain
that needs privacy-preserving compliance. But ZK proving costs are high, the
custom state machine story is weak, and Fireblocks support for custom CDK chains
is unproven. Interesting for Phase 2 migration but risky for MVP.

---

### 6. Hyperledger Besu

**What it is**: Enterprise-grade Ethereum client supporting both public and
private/permissioned networks. Used by JPMorgan (Kinexys), and various
enterprise consortiums.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Excellent** | Built-in node permissioning, account permissioning, and privacy groups. IBFT2/QBFT consensus for permissioned networks. This is its core value proposition. |
| Wallet (Consumer) | **Moderate** | MetaMask works (it's EVM). But private Besu networks aren't publicly accessible, so consumer wallet UX is poor. |
| Wallet (Institutional) | **Moderate** | Not directly supported by Fireblocks (it's designed for private networks). Would need custom integration. |
| EVM Compatibility | **Excellent** | Full Ethereum compatibility (it's an Ethereum client). |
| ZK Proof Support | **Good** | EVM precompiles work. Enterprise ZK tooling available. |
| Finality | **Excellent** | IBFT2/QBFT give deterministic BFT finality in seconds. |
| Custom State Machine | **Poor** | Smart contracts only. No custom protocol modules. |
| Interoperability | **Poor** | Private network. No native bridges or cross-chain messaging. |
| Time to Launch | **2-4 months** | Mature tooling for enterprise. |
| Infrastructure Cost | **$2K-$5K/month** | Self-hosted. No protocol tax. |
| Developer Ecosystem | **Small (enterprise)** | Focused on enterprise Java developers. Small open-source community. |

**Verdict**: Best permissioning out of the box, but terrible for consumer
adoption and ecosystem connectivity. A Besu-based mortgage chain would be a
private network that institutions love but borrowers can't easily access. This
is the "old enterprise blockchain" approach that hasn't scaled.

---

### 7. Substrate / Polkadot

**What it is**: Framework for building custom blockchains (parachains) connected
via Polkadot's relay chain.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Good** | Pallet-based architecture allows custom permissioning. |
| Wallet (Consumer) | **Poor** | Polkadot.js wallet, Talisman. Not MetaMask-compatible natively. |
| Wallet (Institutional) | **Poor** | Limited Fireblocks support. Not a priority chain. |
| EVM Compatibility | **Partial** | Frontier pallet adds EVM compatibility, but it's a secondary citizen. |
| ZK Proof Support | **Moderate** | Custom pallets possible. Not native. |
| Finality | **Good** | Relay chain provides shared security and finality. |
| Custom State Machine | **Excellent** | Pallet architecture is powerful for custom logic. |
| Interoperability | **Good** | XCM for cross-parachain communication. |
| Time to Launch | **6-12 months** | Steeper learning curve (Rust + Substrate). |
| Infrastructure Cost | **$10K-$30K/month** | Parachain slot auctions or coretime costs. |
| Developer Ecosystem | **Declining** | Centrifuge migrated off Polkadot to EVM-native in July 2025. Developer count declining. |

**Verdict**: Powerful framework but declining ecosystem. Centrifuge (the most
relevant RWA project on Polkadot) left for EVM. This is not the right bet.

---

## Head-to-Head Comparison Matrix

| Criterion | Cosmos SDK | OP Stack | Arb Orbit | Avax Subnets | Polygon CDK | Besu | Substrate |
|---|---|---|---|---|---|---|---|
| **Permissioning** | A | D | C+ | A | B | A+ | B+ |
| **Consumer Wallet** | D | A+ | A+ | B+ | A+ | C | D |
| **Institutional Custody** | B+ | A | B+ | B+ | B | C | D |
| **EVM Compat** | C | A+ | A+ | A | A+ | A+ | C+ |
| **ZK Support** | C | B | B | B | A+ | B | C |
| **Finality** | A | C | C | A | B+ | A | B+ |
| **Custom State Machine** | A+ | D | C+ | B | D | D | A |
| **Interop** | B+ | A | B+ | B+ | B+ | D | B |
| **Time to Market** | C | A+ | A+ | C+ | B | B | D |
| **Infra Cost** | B+ | C+ | C | B | C | B+ | D |
| **Dev Ecosystem** | C | A+ | A | C+ | A | D | D |
| **Institutional Trust** | A (Figure) | B | B+ (Robinhood) | A (Evergreen) | B | A (JPM) | D |

---

## Recommendation: Two-Phase Approach

### Phase 1 MVP: Arbitrum Orbit with AnyTrust (Recommended)

**Why Orbit over the others for your MVP?**

1. **Best wallet experience in crypto.** MetaMask, WalletConnect, Coinbase Wallet,
   Rainbow — all work out of the box. Borrowers add your chain to MetaMask in one
   click. This is non-negotiable for user adoption.

2. **EVM = largest developer pool.** 16K+ Solidity developers. Every smart
   contract auditor knows EVM. You can hire anywhere.

3. **AnyTrust gives you semi-permissioning.** The Data Availability Committee is
   a permissioned set of institutional participants (lenders, servicers). This
   gives you institutional-grade control over data availability while keeping
   the execution layer open for borrowers.

4. **Stylus (WASM/Rust) for complex mortgage logic.** Your Mortgage Instrument
   Token state machine can be written in Rust via Stylus, giving you
   near-protocol-level performance and safety while staying on an EVM chain.
   This is a major differentiator vs. OP Stack (Solidity-only).

5. **Fireblocks path is clear.** Arbitrum One is supported. Custom Orbit chains
   need Fireblocks engagement, but the EVM foundation means it's a known
   process — provide chain ID + RPC URL + gas token info.

6. **Fastest time to market.** RaaS providers (Conduit, Caldera, Gelato) can
   deploy an Orbit chain in days. Self-hosted takes 1-2 months.

7. **Robinhood precedent.** Robinhood is building a tokenised assets chain on
   Arbitrum Orbit. This validates the framework for regulated financial products
   and creates a narrative parallel for your pitch.

**The downsides (and why they're acceptable for MVP):**

- **10% profit share** — Acceptable for MVP. Revenue will be minimal early on.
  Migrate to sovereign chain when this becomes material.
- **BSL license** — More restrictive than MIT, but functional for your use case.
- **No protocol-level permissioning** — Build RBAC in Solidity/Rust (Stylus).
  Less ideal than protocol-level, but faster to ship and auditable.
- **Optimistic finality** — Soft finality from your sequencer is instant. Hard
  finality (7-day challenge window) only matters for exits to Ethereum, which
  are rare for mortgage operations.

**Infrastructure setup:**

| Component | Provider | Cost |
|---|---|---|
| Orbit chain (RaaS) | Conduit or self-hosted | $3K-$5K/month |
| Data availability | AnyTrust DAC (permissioned committee) | Minimal (committee members host) |
| Sequencer | Self-hosted (you control tx ordering) | Included in infra |
| Bridge to Ethereum | Built into Orbit | Included |
| Block explorer | Blockscout (open source) | $200-$500/month |
| RPC nodes | Alchemy or self-hosted | $500-$2K/month |
| **Total** | | **$4K-$8K/month** |

### Phase 2 Migration: Avalanche Evergreen Subnet or Sovereign L1

Once the MVP proves traction (£100M+ in mortgage state on-chain, 3+ lender
partners), migrate to a sovereign chain:

**Option A: Avalanche Evergreen Subnet**
- Purpose-built institutional permissioning.
- Sub-second deterministic finality (no more optimistic rollup trade-offs).
- No protocol tax.
- Fireblocks support via Spruce precedent.
- HyperSDK for custom VM if needed.
- Interop via AWM to other Avalanche chains and Ethereum via Warp.

**Option B: Cosmos SDK Appchain**
- Maximum control over protocol-level modules.
- Custom mortgage state machine as native chain logic (not smart contracts).
- Figure/Provenance validates this for mortgages.
- IBC for cross-chain interoperability.
- No protocol tax, fully sovereign.

**Option C: Sovereign L1** (the original vision)
- Full control, custom consensus, custom VM.
- Highest cost and longest timeline.
- Only justified if the chain reaches $1B+ in on-chain mortgage state.

**Recommended Phase 2 target: Avalanche Evergreen Subnet.**

It gives you the institutional permissioning that Orbit lacks, deterministic
finality, no protocol tax, and a faster path than building a custom L1 from
scratch. The Cosmos SDK option is strong too (Figure precedent), but the wallet
UX gap (no MetaMask) is a real problem for borrowers.

---

## Wallet & Custody Integration Plan

### Day 1 (Orbit MVP)

| Wallet Type | Product | Status |
|---|---|---|
| Consumer (browser) | MetaMask | Works immediately (EVM) |
| Consumer (mobile) | Rainbow, Coinbase Wallet | Works immediately |
| Consumer (onboarding) | WalletConnect v2 + fiat on-ramp (Moonpay/Transak) | Integration needed |
| Institutional | Fireblocks | Contact CSM to add Orbit chain (provide chain ID + RPC + gas token) |
| Institutional (alt) | BitGo | Arbitrum One native; Orbit via EVM Keyring architecture |
| Hardware | Ledger, Trezor | Works via MetaMask (same Ethereum derivation path) |

### Institutional Custody: Platform-by-Platform Detail

| Provider | Signing Scheme | Orbit Support | Key Recovery | Open-Source Recovery Tool |
|---|---|---|---|---|
| **Fireblocks** | 3/3 MPC-CMP | Arbitrum One native; custom Orbit via CSM request | Social recovery + break-the-glass tool. Key shares backed up to Microsoft/IBM cloud. Device change requires video ID verification. | YES ([fireblocks-key-recovery-tool](https://github.com/nicovlabs/fireblocks-key-recovery-tool)) |
| **BitGo** | 2/3 multisig/MPC | Arbitrum One native; custom EVM chains via `AbstractEthLikeNewCoins` SDK architecture | Self-service wallet recovery guide. Requires backup of public key, BitGo public key, and wallet password. Offline vault disaster recovery. | YES ([wallet-recovery-wizard](https://github.com/BitGo/wallet-recovery-wizard)) |
| **Copper** | 2/3 MPC | Arbitrum listed; custom chains via account management (case-by-case) | Third shard held by trusted third party. **No publicly documented recovery process** — concern for mortgage chain. | NO |
| **Cobo** | Configurable M-of-N (2/2, 2/3, 3/3) | EVM chains via MPC WaaS | Hard Key Recovery via open-source kit. Recovery Group (2/3) can reconstruct MPC root key without Cobo. | YES ([cobo-mpc-recovery-kits](https://github.com/CoboCustody/cobo-mpc-recovery-kits)) |
| **Anchorage** | MPC + hardware enclaves + HSM | By request (OCC-chartered bank) | Federally chartered — fiduciary duty. Specific mechanisms not public. | NO (by design — they are the custodian) |

**Recommendation**: Fireblocks as primary (best Cosmos + EVM coverage, open-source
recovery, Spruce/Provenance precedent for institutional chains). BitGo as
secondary (strongest EVM tooling, EVM Keyring for multi-chain unification,
open-source recovery). Avoid Copper for mortgage use — no documented key recovery.

### Account Abstraction (ERC-4337) — Critical for Mortgage Workflows

ERC-4337 smart wallets enable features that map directly to mortgage operations:

| Feature | Mortgage Application |
|---|---|
| **Multi-sig approval** | Lender + solicitor + borrower must jointly approve state transitions |
| **Sponsored gas (Paymaster)** | Institutions pay gas; borrowers never need to hold the native token |
| **Session keys** | Servicer gets time-limited permission to process payments only |
| **Batched transactions** | Approve and execute multiple mortgage steps in a single tx |
| **Social/guardian recovery** | Lender + solicitor can jointly recover a borrower's account |

ERC-4337 is fully supported on Arbitrum Orbit. Infrastructure providers:
Alchemy Account Kit, Biconomy, Pimlico, ZeroDev, and Safe all deploy on
Arbitrum. 40M+ smart accounts deployed across EVM chains.

Additionally, **EIP-7702** (shipped with Ethereum Pectra, May 2025) allows
existing EOA wallets to temporarily execute smart contract code — meaning
existing accounts can gain AA features without deploying new wallets. This
is important for migration scenarios.

### Key Recovery (Critical for Mortgage Chain)

Losing keys on a mortgage chain is catastrophic — you can't lose property
records. The design uses four layers of defence:

**Layer 1: Smart Contract Wallets with Social Recovery (ERC-4337)**
- Borrowers deploy ERC-4337 smart wallets (via Safe, ZeroDev, or custom).
- Guardians are set: the borrower's **lender + solicitor** can jointly recover.
- This maps to existing mortgage trust relationships — no new parties needed.
- Works on any EVM chain including Orbit.

**Layer 2: Institutional Custody for Regulated Participants**
- Lenders, servicers, and solicitors use Fireblocks or BitGo.
- Both have open-source disaster recovery tools.
- Fireblocks: 3/3 MPC with break-the-glass recovery.
- BitGo: 2/3 with self-service wallet recovery guide.
- No individual key management — custody is organisational.

**Layer 3: Protocol-Level Recovery (Governance-Controlled)**
- A smart contract "Mortgage Account Recovery" function requiring multi-party
  authorisation: 3-of-5 signers (lender + solicitor + chain governance + verified
  identity + time delay).
- Time delay (e.g., 7 days) prevents abuse — all parties are notified.
- This is the last-resort on-chain mechanism.

**Layer 4: Off-Chain Legal Fallback**
- Every on-chain mortgage state transition is mirrored in traditional legal
  documentation.
- The chain is the primary source of truth, but legal contracts serve as
  fallback for catastrophic scenarios.
- A governance vote can reconstitute on-chain state from legal records if all
  other recovery mechanisms fail.

### Phase 2 Key Recovery Upgrade (Cosmos SDK / Avalanche Custom VM)

If the chain migrates to Cosmos SDK or Avalanche HyperSDK in Phase 2:
- **Cosmos SDK `x/accounts` module** enables protocol-level account abstraction
  and recovery logic — architecturally superior to ERC-4337 (protocol-level vs.
  smart contract-level).
- **Avalanche HyperSDK** allows custom VM-level recovery enforcement by the
  permissioned validator set.
- Either option lets you build "mortgage account recovery" as a native chain
  feature rather than a smart contract.

---

## Cost Comparison Summary

| Framework | Monthly Infra | Protocol Tax | Time to MVP | 3-Year Total Cost |
|---|---|---|---|---|
| **Arbitrum Orbit** | $4K-$8K | 10% profit | 2-4 weeks | $144K-$288K + 10% profits |
| **OP Stack** | $3K-$5K | 2.5% rev or 15% profit | 2-4 weeks | $108K-$180K + 2.5-15% |
| **Avalanche Subnet** | $3K-$8K | None | 3-6 months | $108K-$288K |
| **Cosmos SDK** | $2K-$5K | None | 6-9 months | $72K-$180K |
| **Polygon CDK** | $5K-$15K | None | 1-3 months | $180K-$540K |
| **Hyperledger Besu** | $2K-$5K | None | 2-4 months | $72K-$180K |
| **Substrate** | $10K-$30K | Coretime | 6-12 months | $360K-$1.08M |
