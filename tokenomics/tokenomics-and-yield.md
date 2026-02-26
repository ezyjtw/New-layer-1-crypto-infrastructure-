# Tokenomics, Yield Generation & Owner Economics

## Token Overview

| Parameter | Value |
|---|---|
| Token name | NXS (placeholder — rebrand-ready) |
| Total supply | 1,000,000,000 (1 billion) |
| Type | Utility + governance |
| Inflation model | Disinflationary (declining emission) |
| Decimal places | 18 |

---

## 1. Token Allocation

| Category | % | Tokens | Vesting |
|---|---|---|---|
| **Founder / Core Team** | 15% | 150,000,000 | 1-year cliff, 3-year linear vest |
| **Foundation Treasury** | 20% | 200,000,000 | Governed by council, 5-year drawdown |
| **Ecosystem Fund (Grants/Incentives)** | 25% | 250,000,000 | Released per-epoch based on KPIs |
| **Private Sale (Seed + Series A)** | 12% | 120,000,000 | 6-month cliff, 2-year linear vest |
| **Public Sale / Launch Event** | 5% | 50,000,000 | Fully unlocked at TGE |
| **Validator Rewards Reserve** | 15% | 150,000,000 | Emitted over 10 years (declining) |
| **Airdrop / Community** | 5% | 50,000,000 | Tiered unlock (25% TGE, 75% over 6 months) |
| **Liquidity Provision** | 3% | 30,000,000 | Deployed at TGE for DEX/CEX liquidity |

### Circulating Supply at TGE

- Public sale: 50M
- Airdrop (25% tranche): 12.5M
- Liquidity: 30M
- **Total circulating at TGE: ~92.5M (9.25% of supply)**

Low initial float creates scarcity and price support while avoiding the
"massive unlock dump" problem common with high-FDV launches.

---

## 2. Token Utility (What Creates Demand)

Tokens must have **structural demand** — reasons people *need* to buy and hold,
not just speculate.

### Primary Utility Sinks

| Utility | Mechanism | Demand Type |
|---|---|---|
| **Gas fees** | All transactions require NXS for gas | Continuous buy pressure |
| **Staking / Delegation** | Validators and delegators lock NXS for rewards | Supply reduction |
| **Compute payments** | GPU marketplace payments settled in NXS | Continuous buy pressure |
| **RWA issuance fees** | Tokenising an asset costs NXS (flat fee + % of AUM) | High-value demand |
| **Governance voting** | Voting power proportional to staked NXS | Incentive to hold |
| **Compliance staking** | RWA issuers must stake NXS as a compliance bond | Large, long-term locks |
| **Oracle staking** | Oracle operators stake NXS as collateral | Supply reduction |
| **Name service** | On-chain identity/domain registration costs NXS | Continuous small demand |

### Fee Burn Mechanism

- **50% of all transaction fees are burned** permanently.
- At scale (10K+ TPS), burn rate can exceed emission rate, making NXS
  **deflationary** under load — similar to Ethereum's EIP-1559 but more
  aggressive.
- Burn rate is dynamically adjustable via governance (range: 30%–70%).

---

## 3. Inflation & Emission Schedule

### Year-by-Year Emission (from Validator Rewards Reserve)

| Year | Emission Rate | Tokens Emitted | Cumulative |
|---|---|---|---|
| 1 | 4.0% of total supply | 40,000,000 | 40,000,000 |
| 2 | 3.5% | 35,000,000 | 75,000,000 |
| 3 | 3.0% | 30,000,000 | 105,000,000 |
| 4 | 2.5% | 25,000,000 | 130,000,000 |
| 5 | 2.0% | 20,000,000 | 150,000,000 |
| 6+ | 0% (from reserve) | 0 | 150,000,000 |

After year 5, validator rewards come entirely from transaction fees. This
transitions the chain to a **fee-sustainable model** — validators are paid by
usage, not inflation.

### Net Inflation vs. Deflation

- If daily burn > daily emission → **net deflationary**
- Break-even point: ~5,000 TPS sustained (at average gas price)
- Above 5K TPS, every additional transaction makes NXS scarcer

---

## 4. Yield Generation for the Owner / Founding Team

This section addresses how you, as the chain creator, generate sustainable
revenue. There are multiple streams, all of which are transparent and defensible.

### Stream 1: Founder Token Allocation (15% = 150M NXS)

- **Vesting**: 1-year cliff, then linear over 36 months.
- **At various market cap scenarios**:

| Market Cap | Token Price | Founder Allocation Value |
|---|---|---|
| $500M | $0.50 | $75,000,000 |
| $1B | $1.00 | $150,000,000 |
| $5B | $5.00 | $750,000,000 |
| $10B | $10.00 | $1,500,000,000 |

- Strategy: **Do not sell immediately**. Stake the allocation for additional
  yield while vesting. Sell in small tranches on a predetermined, publicly
  announced schedule (builds trust).

### Stream 2: Foundation Treasury (20% = 200M NXS)

- You control the foundation council (initially).
- Treasury funds are deployed for ecosystem grants, but the foundation charges
  **management fees** (standard in crypto foundations):
  - 2% annual management fee on treasury AUM.
  - At $1B market cap: 200M tokens × $1.00 × 2% = **$4M/year** in management fees.

### Stream 3: Protocol Revenue Share

The protocol treasury receives:
- **20% of transaction fees** (after burn).
- **20% of MEV tips**.
- **100% of RWA issuance fees**.
- **10% of compute marketplace fees**.

At scale these create significant recurring revenue:

| Metric | Conservative | Moderate | Aggressive |
|---|---|---|---|
| Daily transactions | 1M | 10M | 50M |
| Avg fee per tx | $0.005 | $0.005 | $0.005 |
| Daily fee revenue | $5,000 | $50,000 | $250,000 |
| Treasury share (20%) | $1,000/day | $10,000/day | $50,000/day |
| **Annual treasury income** | **$365K** | **$3.65M** | **$18.25M** |

*Plus RWA issuance fees, compute fees, and MEV — which could 2-5x these numbers.*

### Stream 4: Staking Yield on Founder Tokens

- Founder tokens, once unlocked, can be staked/delegated.
- Expected staking APR: 8–15% in year 1 (declining over time).
- On 150M tokens at 10% APR = **15M NXS/year** in staking rewards.
- This compounds — you earn yield on yield.

### Stream 5: Strategic Ecosystem Investments

- The foundation takes **equity stakes or token warrants** in projects that
  receive ecosystem grants.
- Example: Fund 50 projects with $100K–$500K each. If 5 achieve $100M+ valuations,
  a 2% token warrant = **$10M+ in portfolio value**.
- This is how Solana Foundation, Avalanche Foundation, and Near Foundation
  generate outsized returns.

### Stream 6: Compute Marketplace Infrastructure

- The founding entity operates **validator nodes + compute infrastructure**.
- Direct revenue from compute jobs + validator rewards.
- Estimated: $500K–$5M/year depending on scale.

### Total Yield Summary (Year 1–3)

| Stream | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Token vesting (paper value at $1B MC) | $0 (cliff) | $50M | $50M |
| Foundation management fees | $4M | $4M | $4M |
| Protocol revenue share | $365K–$3.65M | $1M–$10M | $5M–$18M |
| Staking yield | $0 (cliff) | $7.5M | $15M |
| Ecosystem investments | $0 | $0 | $5M–$10M |
| Compute infrastructure | $500K | $2M | $5M |
| **Total** | **$4.9M–$7.7M** | **$64.5M–$73.5M** | **$84M–$102M** |

*Note: Year 1 is lower because founder tokens are in cliff period. Years 2-3
assume moderate market cap growth and ecosystem traction.*

---

## 5. Anti-Dump Protections

To protect token value (and therefore all yield streams):

1. **Team tokens vest over 4 years** — alignment with long-term success.
2. **Investor tokens vest over 2.5 years** — prevents immediate VC dumps.
3. **Public unlock at TGE is only 9.25%** — limited sell pressure.
4. **Staking lockup (21-day unbonding)** — reduces circulating supply.
5. **Fee burn** — structural deflation at scale.
6. **Treasury buyback program** — when the protocol treasury is above a target
   balance, excess funds are used for open-market buybacks and burns.
