# Architecture Documentation

This directory contains architectural decisions, design patterns, and system architecture documentation for the Arbellar smart contract protocol.

## Documents

### Core Architecture
- **Responsibility Boundaries** — Clear separation between smart contracts, backend, and frontend
- **Contract Module Design** — Rationale for single vs. multi-contract architecture
- **Authorization Model** — Role-based access control and permission boundaries
- **State Management** — On-chain vs. off-chain data storage decisions
- **Atomicity Guarantees** — Stellar transaction atomicity and financial invariants

### Design Decisions

#### Single Contract vs. Multi-Contract (Phase 1)

**Decision:** Phase 1 MVP uses a single core `arbellar-vault` contract with internal modular responsibilities.

**Rationale:**
- ✅ **Security:** Reduced attack surface, fewer cross-contract call vulnerabilities
- ✅ **Atomicity:** All operations execute within single transaction context
- ✅ **Simplicity:** Easier auditing, testing, and deployment
- ✅ **Cost:** Lower execution costs (no cross-contract overhead)
- ✅ **Upgradability:** Single contract to upgrade (if needed)

**Future Considerations:**
- Phase 4 may extract flash loan pools into separate contract for liquidity isolation
- Governance module may be separate contract in Phase 4
- Decision based on security requirements and contract size limits

---

#### Authorization Strategy

**Model:** Role-based authorization with explicit permission boundaries

**Roles:**
- **User** — Vault owner, controls own funds
- **Execution Authority** — Backend coordination, limited to execution requests
- **Protocol Admin** — Emergency controls, configuration (Phase 1)
- **Treasury Authority** — Treasury management
- **Governance** — Protocol parameter control (Phase 4)

**Key Principle:** Least privilege — each role has minimum necessary permissions

---

#### On-Chain vs. Off-Chain Data

**On-Chain (Smart Contract):**
- Vault balances and ownership
- Protocol configuration
- Execution authorization state
- Fee distribution records
- Emergency pause status
- Treasury balances

**Off-Chain (Backend Database):**
- Market snapshots and orderbook data
- Arbitrage opportunity discovery
- Historical execution analytics
- User notifications and alerts
- AI model outputs and scoring
- Performance metrics

**Rationale:** Smart contract stores only data required for authorization, accounting, and invariant enforcement. Backend stores intelligence and analytics.

---

#### Atomic Execution Design

**Stellar Transaction Model:**
```
Transaction [Atomic Boundary]
    │
    ├── Operation 1: Access vault funds
    ├── Operation 2: Execute trade on SDEX
    ├── Operation 3: Execute trade on Soroswap
    ├── Operation 4: Validate profitability
    ├── Operation 5: Distribute profit
    └── Operation 6: Return funds to vault

All operations succeed together or all fail together
```

**Key Characteristic:** Partial execution prevention — if any operation fails, entire transaction reverts.

**Security Implication:** Principal protected during execution by atomic revert on failure.

---

## Architectural Principles

1. **Security First** — All decisions prioritize user fund security
2. **Explicit Authorization** — No implicit permissions or hidden access
3. **Minimal Trust** — Backend has limited authority over user funds
4. **Transparent State** — All financial state changes recorded on-chain
5. **Deterministic Behavior** — Contract logic is predictable and auditable
6. **Principal Protection** — User capital protected by protocol invariants
7. **Fail-Safe Defaults** — Errors default to user-protective behavior

## System Architecture Diagram

See root [`README.md`](../../README.md) for full system architecture.

## Integration Architecture

### Frontend ↔ Smart Contract
- User wallet connects via Stellar SDK
- Transaction signing for deposits/withdrawals
- Read-only queries for vault balance
- No private key handling by frontend

### Backend ↔ Smart Contract
- Execution request submission
- Parameter validation and constraint checking
- Opportunity discovery remains off-chain
- No direct fund access without contract authorization

### Backend ↔ SDEX/Soroswap
- Market data polling (off-chain)
- Liquidity analysis (off-chain)
- Routing optimization (off-chain)
- Smart contract executes actual trades

## Future Architecture Evolution

### Phase 2 — Multi-Asset Expansion
- Asset registry expands to support AQUA, BTC, ETH, EURC
- Multi-route execution validation
- Enhanced risk parameters per asset

### Phase 3 — Multi-Hop Execution
- Complex path validation within smart contract
- Backend proposes multi-hop routes
- Contract validates path safety and profitability

### Phase 4 — Native Liquidity & Governance
- Flash loan contract (isolated from core vault)
- Governance contract for protocol control
- Treasury managed by DAO
- $ARB token contract integration

## References

- [Soroban Architecture](https://soroban.stellar.org/docs/learn/persisting-data)
- [Stellar Transaction Model](https://developers.stellar.org/docs/learn/fundamentals/transactions)
- [Smart Contract Security Best Practices](https://consensys.github.io/smart-contract-best-practices/)

---

**Status:** Phase 1 architectural foundation documented. Future phases planned.
