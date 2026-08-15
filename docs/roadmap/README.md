# Arbellar Protocol Roadmap

Detailed four-phase development roadmap for the Arbellar smart contract protocol.

## Phase 1 — Core MVP: User-Funded Arbitrage

**Timeline:** Current Phase  
**Status:** 🔵 Architecture & Documentation Complete

### Objectives

Establish the minimal viable on-chain protocol foundation for secure user-funded arbitrage on Stellar.

### Smart Contract Scope

**Vault Module:**
- User vault creation and ownership
- Deposit operations (USDC, XLM)
- Withdrawal operations
- Balance accounting and queries
- Principal protection mechanisms

**Execution Module:**
- Arbitrage execution authorization
- Single-hop execution (USDC → XLM → USDC)
- Atomic transaction boundaries
- Profitability validation
- Principal return guarantees

**Fee Module:**
- Fixed 80/20 profit split (20% platform)
- Performance fee calculation
- Profit distribution logic
- Fee collection from positive profits only

**Treasury Module:**
- Platform fee routing
- Treasury accounting
- Admin-controlled treasury management

**Configuration Module:**
- Asset registry (USDC, XLM)
- Protocol parameters
- Risk limits

**Emergency Module:**
- Protocol pause controls
- Emergency withdrawal capability
- Admin emergency actions

### Supported Assets

- **USDC** — Primary stablecoin
- **XLM** — Native Stellar token

### Arbitrage Model

Single-hop arbitrage across two venues:
- USDC → XLM on SDEX, XLM → USDC on Soroswap
- USDC → XLM on Soroswap, XLM → USDC on SDEX

### Deliverables

- [x] Project structure and Rust/Soroban scaffolding
- [x] Comprehensive documentation
- [x] Contract architecture design
- [x] Security model and threat analysis
- [x] Testing framework structure
- [x] CI/CD configuration
- [ ] Core vault contract implementation
- [ ] Comprehensive test suite
- [ ] Testnet deployment
- [ ] Security audit
- [ ] Public beta launch

---

## Phase 2 — Multi-DEX & Multi-Asset Expansion

**Timeline:** Post-MVP  
**Status:** 🟡 Planned

### Objectives

Expand protocol to support additional assets and DEX integrations for broader arbitrage opportunities.

### Smart Contract Additions

**Asset Expansion:**
- AQUA (Stellar ecosystem token)
- BTC (Wrapped Bitcoin on Stellar)
- ETH (Wrapped Ethereum on Stellar)
- EURC (Euro Coin stablecoin)

**Enhanced Configuration:**
- Dynamic asset registry
- Per-asset risk parameters
- User-configurable vault settings
- Asset-specific execution limits

**Execution Enhancements:**
- Multi-asset pair arbitrage
- Multi-route validation
- Enhanced slippage controls
- Dynamic execution constraints

### Supported Arbitrage

- Multi-asset pairs (e.g., USDC → AQUA → XLM → USDC)
- Additional AMM integrations
- Cross-asset opportunity exploitation

### Backend Enhancements

- Multi-source liquidity analysis
- Enhanced opportunity scoring
- Real-time asset price monitoring
- Risk-adjusted profitability calculations

---

## Phase 3 — AI Strategy & Multi-Hop Execution

**Timeline:** Mid-term  
**Status:** 🟡 Planned

### Objectives

Enable complex multi-hop arbitrage strategies with AI-enhanced opportunity discovery.

### Smart Contract Additions

**Multi-Hop Execution:**
- Complex path validation (e.g., USDC → XLM → AQUA → BTC → USDC)
- Multi-venue coordination
- Enhanced profitability validation
- Gas-efficient path execution

**Strategy Authorization:**
- Strategy-specific vault configuration
- Multi-step execution boundaries
- Advanced risk parameter enforcement

### Backend AI Integration

**AI Strategy Engine:**
- Machine learning opportunity scoring
- Pattern recognition for arbitrage opportunities
- Predictive profitability analysis
- Strategy optimization algorithms

**Multi-Hop Planning:**
- Optimal path discovery
- Gas cost minimization
- Slippage prediction across hops
- Risk-adjusted route selection

### User Experience

- Strategy performance analytics
- AI-recommended vault configurations
- Automated risk adjustment
- Advanced execution monitoring

---

## Phase 4 — Native Liquidity & Governance

**Timeline:** Long-term  
**Status:** 🟡 Planned

### Objectives

Transition to protocol-owned liquidity with flash loans and decentralized governance.

### Smart Contract Additions

**Flash Loan Infrastructure:**
- Protocol-owned liquidity pools
- Flash loan primitive (0.09% fee)
- Liquidity provider (LP) vault support
- Pool security and accounting

**Governance Contract:**
- $ARB governance token
- DAO voting mechanisms
- Proposal creation and execution
- On-chain governance primitives

**Enhanced Treasury:**
- Governance-controlled treasury
- Proposal-based fund allocation
- Revenue sharing with $ARB stakers
- Time-locked treasury operations

**Staking Mechanisms:**
- $ARB token staking
- Staking rewards distribution
- Fee discounts for stakers (10% vs 20%)
- Voting power based on stake

**Configurable Fees:**
- Governance-adjustable fees (10-20% bounds)
- Dynamic fee optimization
- Staker fee discount structure

### $ARB Governance Token

**Utility:**
- Protocol governance voting power
- Fee discount eligibility
- Revenue sharing from treasury
- Staking rewards

**Governance Scope:**
- Fee parameter adjustment (within 10-20% bounds)
- New asset approval
- Risk parameter updates
- Treasury fund allocation
- Emergency admin replacement
- Protocol upgrade authorization

### Flash Loan Model

```
Liquidity Provider
    │
    ├─→ Deposit to Flash Loan Pool
    │
Flash Loan Pool
    │
    ├─→ Borrower requests flash loan
    ├─→ Execute arbitrage within transaction
    ├─→ Repay principal + 0.09% fee
    │
    └─→ Fee distributed:
        ├─→ Liquidity providers (yield)
        └─→ Protocol treasury
```

### Decentralization Transition

**Admin → Governance:**
- Emergency admin role transferred to multi-sig DAO
- Fee configuration controlled by governance
- Treasury management via proposals
- Protocol parameters controlled by token holders

---

## Success Metrics

### Phase 1
- [ ] Testnet deployment successful
- [ ] Security audit passed
- [ ] 100+ active vaults
- [ ] $100K+ TVL (testnet)
- [ ] Zero security incidents

### Phase 2
- [ ] 5+ supported assets
- [ ] 3+ DEX integrations
- [ ] $1M+ TVL
- [ ] 500+ active users

### Phase 3
- [ ] Multi-hop execution live
- [ ] AI strategy engine operational
- [ ] 50%+ profitability improvement via AI
- [ ] $5M+ TVL

### Phase 4
- [ ] Flash loan pools operational
- [ ] $ARB token launched
- [ ] DAO governance active
- [ ] $10M+ flash loan liquidity
- [ ] $20M+ TVL
- [ ] Fully decentralized governance

---

## Risk Mitigation Strategy

### Technical Risks
- Comprehensive security audits each phase
- Gradual feature rollout
- Extensive testing before mainnet
- Bug bounty programs

### Market Risks
- Conservative initial parameters
- Dynamic risk adjustment
- Emergency pause capability
- User education and transparency

### Regulatory Risks
- Legal compliance review
- Geographic restrictions if needed
- Terms of service and disclaimers
- Regulatory monitoring

---

**Note:** Timelines and features subject to change based on security considerations, market conditions, and community feedback.
