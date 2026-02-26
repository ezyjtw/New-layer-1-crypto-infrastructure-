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

### 4. Avalanche L1s / Evergreen (post-Avalanche9000)

**What it is**: Custom blockchains on Avalanche. Now called "Avalanche L1s"
(rebranded from subnets). Avalanche9000 (December 2024) was the biggest upgrade
in Avalanche history — 500+ L1s in development. Evergreen variant is specifically
for institutional/regulated use cases.

**Critical change**: Post-Avalanche9000, validators **no longer need to validate
the permissionless Primary Network**. This was a blocker for regulated entities
and is now removed. Costs also dropped dramatically.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Excellent** | Evergreen: KYC/KYB-gated access via non-transferable tokens (NTTs), wallet allowlisting at chain level, permissioned validators, geofencing (jurisdictional restrictions), configurable privacy. Purpose-built for regulated finance. |
| Wallet (Consumer) | **Good** | Core Wallet (Avalanche native). MetaMask works for EVM L1s. |
| Wallet (Institutional) | **Good** | Fireblocks supports C-chain + Spruce subnet. Qredo partnered for Evergreen custody. Custom L1s need engagement but institutional precedent exists. |
| EVM Compatibility | **Excellent** | EVM L1s fully EVM-compatible. Can also build custom VMs via HyperSDK. |
| ZK Proof Support | **Good** | EVM precompiles work. Custom VM (HyperSDK) could add native ZK verification. |
| Finality | **Excellent** | Sub-second finality (~500ms). Deterministic for L1s. |
| Custom State Machine | **Good** | HyperSDK for high-performance custom VMs. Not as mature as Cosmos SDK modules but capable. |
| Interoperability | **Good** | Interchain Messaging (ICM, formerly AWM) for cross-L1 communication. Bridges to Ethereum. |
| Time to Launch | **1-2 weeks** (with Ava Labs/Zeeve) to **2-4 months** (custom build) | Faster post-Avalanche9000. |
| Infrastructure Cost | **$560-$3K/month** for 5 validators | Dramatically cheaper post-Avalanche9000: $12-100/month subscription per validator + $100-500/month hosting. Was $50K-$100K upfront pre-upgrade. No protocol tax. |
| Developer Ecosystem | **Medium (declining)** | Developer events -18.63%. Smaller than EVM L2 ecosystem. |

**Institutional participants already on Avalanche Evergreen:**
- T. Rowe Price, WisdomTree, Wellington Management, Cumberland
- BlackRock (BUIDL), J.P. Morgan (Project Guardian), KKR, Citi

**Verdict**: Best institutional pedigree of any framework. Evergreen's KYC/KYB
gating, NTT-based onboarding, and geofencing are purpose-built for regulated
finance. Post-Avalanche9000 costs are now competitive with L2 rollups. The
weakness is a smaller and declining developer community, and ZK is not native
(you'd deploy Solidity verifiers). But the institutional partner list is
unmatched — if UK lenders care about who else is using the infrastructure,
Avalanche has JP Morgan, BlackRock, and Citi.

---

### 5. Polygon CDK (including CDK Enterprise — launched 2025)

**What it is**: Chain Development Kit for building ZK-powered L2s connected via
the AggLayer. Powers Polygon zkEVM, Astar zkEVM, Libre (institutional), and
190+ dApps. Now a multistack toolkit (cdk-erigon for ZK-native, cdk-opgeth for
OP Stack compatibility). $420M combined TVL added in Q1 2025.

**Critical 2025 update: CDK Enterprise** — a purpose-built variant for regulated
financial institutions. This changes the calculus significantly.

| Criterion | Rating | Details |
|---|---|---|
| Permissioning | **Excellent (CDK Enterprise)** | Built-in **role-based access control**, identity/KYC tooling, permissioned transaction access, private block explorers, confidential settlement with **selective disclosure for auditors and regulators**. Direct upgrade path from Hyperledger Besu. |
| Wallet (Consumer) | **Excellent** | Full EVM wallet support. MetaMask, WalletConnect, all EVM wallets. |
| Wallet (Institutional) | **Good** | Fireblocks supports Polygon PoS natively. Custom CDK chains need CSM engagement. Institutional MATIC holdings on custodial platforms rose 19% YoY. |
| EVM Compatibility | **Excellent** | zkEVM — full EVM compatibility with ZK proofs built in. |
| ZK Proof Support | **Excellent (ZK-native)** | ZK proofs are **integral to settlement**, not a bolt-on. ZK validity proofs verify every state transition — mathematically impossible to generate a proof for an invalid transition. No separate ZK verification infrastructure needed. |
| Finality | **Good** | ZK proofs provide cryptographic finality once verified on L1. No 7-day withdrawal delay (unlike optimistic rollups). |
| Custom State Machine | **Moderate** | Smart contracts for application logic. CDK Enterprise adds protocol-level RBAC and compliance modules. |
| Interoperability | **Good** | AggLayer for cross-chain liquidity and settlement. Bridge to Ethereum. |
| Time to Launch | **2-6 weeks** (via Zeeve RaaS) to **2-4 months** (DIY) | Faster than previously assessed due to RaaS maturation. |
| Infrastructure Cost | **$3K-$8K/month** + ZK prover costs | RaaS pricing similar to OP Stack/Orbit. ZK prover is an additional variable cost. Validium mode significantly cheaper than full rollup. |
| Developer Ecosystem | **Large** | ~6,400 Polygon developers + full Ethereum/Solidity pool. |

**CDK Enterprise features directly relevant to mortgage chain:**
- Role-based access control at the protocol level (not just smart contracts)
- Identity and KYC tooling built in
- Private block explorers (sensitive mortgage data not publicly browsable)
- Confidential settlement for regulated financial flows
- Selective disclosure for auditors/regulators (FCA read-only access)
- Custom native token for transaction fees
- Direct migration path from Hyperledger Besu

**Production deployments:**
- **Libre**: Institutional alternative assets (validates the regulated finance use case)
- Immutable zkEVM (gaming), OKX X Layer, Astar zkEVM, Gnosis Pay, Palm Network

**Verdict**: CDK Enterprise fundamentally changes the assessment. It offers
ZK-native compliance proofs (your ZK requirement becomes Phase 1, not Phase 2),
built-in RBAC and compliance tooling, full EVM wallet compatibility, and the
largest developer hiring pool. The main risks are ZK prover infrastructure costs
and the relative newness of CDK Enterprise for financial services specifically
(vs. Cosmos SDK's multi-year track record via Provenance).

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

## Head-to-Head Comparison Matrix (Revised with 2025 Research)

| Criterion | Cosmos SDK | OP Stack | Arb Orbit | Avax Evergreen | Polygon CDK Ent. | Besu | Substrate |
|---|---|---|---|---|---|---|---|
| **Permissioning** | A | D | C+ | A+ | **A+** | A+ | B+ |
| **Consumer Wallet** | D | A+ | A+ | B+ | A+ | C | D |
| **Institutional Custody** | B+ | A | B+ | B+ | B+ | C | D |
| **EVM Compat** | C | A+ | A+ | A | A+ | A+ | C+ |
| **ZK Support** | C | B | B | B | **A++ (native)** | B | C |
| **Finality** | A | C | C | A+ | B+ | A | B+ |
| **Custom State Machine** | A+ | D | C+ | B | C+ | D | A |
| **Interop** | B+ | A | B+ | B+ | B+ | D | B |
| **Time to Market** | C | A+ | A+ | C+ | B | B | D |
| **Infra Cost** | B+ | C+ | C | B | C | B+ | D |
| **Dev Ecosystem** | C | A+ | A | C+ | A | D | D |
| **Institutional Trust** | A (Figure) | B | B+ (Robinhood) | A (Evergreen) | B | A (JPM) | D |

---

## Revised Recommendation (Updated with 2025-2026 Research)

The initial recommendation was Arbitrum Orbit. Deep research surfaced
**Polygon CDK Enterprise** (launched 2025), which changes the calculus.
Here are the three viable paths, ranked.

---

### Option 1 (Recommended): Polygon CDK Enterprise

**Why CDK Enterprise wins for a mortgage chain:**

1. **ZK-native from day 1.** ZK proofs are integral to settlement — every state
   transition is mathematically verified. Your ZK compliance requirement (KYC,
   affordability, sanctions) becomes a Phase 1 feature, not Phase 2. You don't
   need to bolt on separate ZK verification infrastructure.

2. **Built-in RBAC and compliance tooling.** CDK Enterprise ships with
   role-based access control, identity/KYC tooling, private block explorers,
   confidential settlement, and selective disclosure for auditors/regulators.
   These are exactly what the FCA sandbox requires.

3. **EVM = best wallet story.** MetaMask, WalletConnect, Coinbase Wallet,
   Ledger, Trezor — all work out of the box. Same as Orbit but with better
   compliance infrastructure underneath.

4. **No 7-day withdrawal delay.** ZK proofs provide cryptographic finality once
   verified on L1. Unlike Arbitrum Orbit (optimistic, 7-day challenge window
   for exits), CDK has faster finality for Ethereum settlement.

5. **Largest developer pool.** ~6,400 Polygon devs + full Ethereum/Solidity
   ecosystem. Every auditor knows EVM.

6. **Direct upgrade path from Hyperledger Besu.** If institutional partners
   already run Besu infrastructure (many UK banks do), they can migrate.

7. **Agglayer for interoperability.** Cross-chain liquidity without sacrificing
   privacy.

8. **Libre precedent.** Institutional alternative assets chain built on CDK
   Enterprise — validates the regulated finance use case.

**Downsides:**

- **ZK prover costs.** ZK proof generation requires significant compute. This
  adds $1K-$5K/month vs. optimistic rollups. Validium mode reduces this.
- **CDK Enterprise is new (2025).** Less battle-tested than Cosmos SDK for
  financial services. Fewer years of production data.
- **No Stylus equivalent.** Mortgage logic must be Solidity, not Rust. Solidity
  is fine for most logic but Rust would be safer for complex state machines.

**Infrastructure setup:**

| Component | Provider | Cost |
|---|---|---|
| CDK chain (RaaS) | Zeeve or self-hosted | $3K-$5K/month |
| ZK prover | Shared or dedicated | $1K-$5K/month |
| Data availability | Validium (permissioned DAC) or Ethereum | Minimal-$2K/month |
| Bridge to Ethereum | Built into CDK | Included |
| Block explorer | Private (CDK Enterprise feature) | Included |
| RPC nodes | Self-hosted or Alchemy | $500-$2K/month |
| **Total** | | **$5K-$14K/month** |

---

### Option 2 (Strong Alternative): Avalanche Evergreen L1

**Why Evergreen is compelling:**

1. **Best institutional pedigree in crypto.** T. Rowe Price, WisdomTree,
   Wellington, BlackRock, J.P. Morgan, KKR, Citi. If your pitch to UK lenders
   includes "the same infrastructure JP Morgan and BlackRock use," that matters.

2. **Purpose-built institutional permissioning.** KYC/KYB-gated access via
   NTTs, wallet allowlisting at chain level, geofencing, permissioned
   validators. No other framework matches this for regulated finance.

3. **Post-Avalanche9000 economics.** Costs dropped from $50K-$100K upfront to
   $560-$3K/month for 5 validators. No protocol tax. Validators no longer need
   to validate the permissionless Primary Network (was a regulatory blocker).

4. **Sub-500ms deterministic finality.** No reorgs, no challenge windows.
   Instant confirmation for mortgage state transitions.

5. **EVM + MetaMask.** Same wallet story as CDK and Orbit.

**Downsides:**

- **ZK is not native.** You'd deploy Solidity ZK verifiers. Works but it's
  a bolt-on, not integral.
- **Developer ecosystem is declining** (-18.63% in events). Harder to hire.
- **Smaller DeFi/liquidity ecosystem** than Ethereum L2s. Less relevant for
  mortgage chain but matters for future tokenised claims/securitisation.

**Infrastructure setup:**

| Component | Provider | Cost |
|---|---|---|
| L1 validators (5) | Self-hosted or Zeeve | $560-$3K/month |
| Subscription (AVAX) | On-chain | $60-$500/month |
| Block explorer | Blockscout | $200-$500/month |
| RPC nodes | Self-hosted | $500-$1K/month |
| **Total** | | **$1.3K-$5K/month** |

---

### Option 3 (Fastest to Market): Arbitrum Orbit + AnyTrust

**Still a valid MVP path if speed is the priority.**

1. **2-4 weeks to mainnet** via Conduit/Caldera. Fastest of all options.
2. **Stylus (Rust)** for mortgage state machine — safer than Solidity.
3. **AnyTrust** for semi-permissioned DA committee.
4. **Robinhood precedent** for regulated financial products.

**Downsides vs. CDK Enterprise:**
- No built-in RBAC (must build in smart contracts).
- No ZK-native (optimistic rollup, 7-day withdrawal delay).
- 10% profit share + BSL license.
- No private block explorer.

**Best for:** Launching a minimal testnet/pilot with one lender partner in
4-6 weeks while evaluating CDK Enterprise or Evergreen for production.

---

### What I Would NOT Recommend

- **Cosmos SDK**: Figure is diversifying to Solana (launched RWA consortium
  Dec 2025). Provenance dev activity is declining. No MetaMask = bad borrower
  UX. Strong architecture but wrong trajectory.
- **OP Stack**: No permissioning. Base departing for proprietary codebase
  (Feb 2026) raises ecosystem stability questions.
- **Hyperledger Besu**: No interoperability, no token economics, isolated.
  Fine for an internal consortium pilot but not for a production chain.
- **Substrate/Polkadot**: Declining ecosystem. Centrifuge left. Wrong bet.

---

### Decision Framework

| If you prioritise... | Choose... |
|---|---|
| ZK compliance from day 1 + RBAC | **Polygon CDK Enterprise** |
| Institutional name-dropping + permissioning | **Avalanche Evergreen** |
| Speed to first pilot (4-6 weeks) | **Arbitrum Orbit** |
| Maximum protocol control + sovereignty | Cosmos SDK (with trade-offs) |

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

## Cost Comparison Summary (Revised)

| Framework | Monthly Infra | Protocol Tax | Time to MVP | 3-Year Total Cost |
|---|---|---|---|---|
| **Polygon CDK Enterprise** | $5K-$14K | None | 2-6 weeks (RaaS) / 2-4 months (DIY) | $180K-$504K |
| **Avalanche Evergreen** | $1.3K-$5K | None | 1-2 weeks (Zeeve) / 2-4 months (DIY) | $47K-$180K |
| **Arbitrum Orbit** | $4K-$8K | 10% profit | 2-4 weeks | $144K-$288K + 10% profits |
| **OP Stack** | $3K-$5K | 2.5% rev or 15% profit | 2-4 weeks | $108K-$180K + 2.5-15% |
| **Cosmos SDK** | $5K-$15K | None | 1 week (Saga) / 3-6 months (custom) | $180K-$540K |
| **Hyperledger Besu** | $1K-$5K | None | 1-4 weeks | $36K-$180K |
| **Substrate** | Variable | Coretime | 3-6 months | $360K+ |

**Key cost insight**: Avalanche Evergreen is now the cheapest option post-
Avalanche9000 ($47K-$180K over 3 years). Polygon CDK Enterprise is more
expensive due to ZK prover costs but includes compliance tooling you'd
otherwise need to build or buy separately (RBAC, KYC, private explorer).
Arbitrum Orbit's 10% profit share becomes material at scale.
