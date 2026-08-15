# Treasury Module

**Phase:** MVP (Phase 1), Protocol (Phase 4)  
**Status:** 📋 Architectural Documentation

## Overview

The Treasury module manages protocol-owned funds collected through platform fees. It provides secure routing, accounting, and future governance-controlled treasury management.

## Responsibilities

✅ **Fee Collection** — Receive platform fees from fee module  
✅ **Treasury Accounting** — Track protocol-owned balances  
✅ **Treasury Authorization** — Control access to treasury funds  
✅ **Future Governance Integration** — Enable DAO-controlled treasury management (Phase 4)

## Treasury Model

### Phase 1 — Admin-Controlled Treasury

```
Platform Fees
    │
    ├─→ Route to Treasury Address
    │
    └─→ Admin-controlled withdrawal
        └── (Operational expenses, development, etc.)
```

### Phase 4 — Governance-Controlled Treasury

```
Platform Fees
    │
    ├─→ Route to Treasury Contract
    │
    └─→ Governance Proposals
        ├── Protocol development funding
        ├── Security audits
        ├── Liquidity incentives
        ├── Community grants
        └── Revenue distribution to $ARB stakers
```

## Key Operations (Conceptual)

### `collect_fee(asset: Address, amount: i128) -> Result<()>`

Receives platform fee from fee module.

**Authorization:** Fee module only

**State Changes:**
- Treasury balance increased by `amount`
- Total collected fees updated

**Events:** `FeeCollected(asset, amount, total_balance)`

---

### `get_treasury_balance(asset: Address) -> i128`

Returns current treasury balance for an asset.

**Authorization:** Public (read-only)

---

### `withdraw_treasury(to: Address, asset: Address, amount: i128) -> Result<()>`

Withdraws funds from treasury.

**Authorization:** 
- **Phase 1:** Admin only
- **Phase 4:** Governance only (via approved proposals)

**Validations:**
- Caller must be authorized
- Treasury balance must be sufficient
- Withdrawal must be for valid purpose (Phase 4: via governance proposal)

**State Changes:**
- Treasury balance decreased
- Funds transferred to `to` address

**Events:** `TreasuryWithdrawal(to, asset, amount, remaining_balance)`

---

### `set_treasury_destination(new_treasury: Address) -> Result<()>`

Updates treasury routing destination.

**Authorization:** Admin (Phase 1), Governance (Phase 4)

**Security:** Critical operation, requires multi-sig or governance

**Events:** `TreasuryDestinationUpdated(old, new)`

---

## Authorization Model

| Operation | Phase 1 | Phase 4 |
|-----------|---------|---------|
| `collect_fee()` | Fee module only | Fee module only |
| `get_treasury_balance()` | Public | Public |
| `withdraw_treasury()` | Admin only | Governance proposal only |
| `set_treasury_destination()` | Admin only | Governance only |

## Security Considerations

### Threat: Unauthorized Treasury Access

**Attack:** Attacker attempts to withdraw treasury funds

**Defense:**
- Strict authorization checks
- Admin-only withdrawal (Phase 1)
- Governance-controlled withdrawal (Phase 4)
- Multi-signature requirements (recommended)

---

### Threat: Treasury Destination Hijacking

**Attack:** Malicious actor changes treasury address to steal fees

**Defense:**
- `set_treasury_destination()` requires highest authorization
- Event emitted for transparency
- Time-lock on changes (recommended for Phase 4)
- Governance voting required (Phase 4)

---

### Threat: Fee Diversion

**Attack:** Fees routed to wrong destination

**Defense:**
- Hard-coded fee module → treasury routing
- No alternative collection paths
- Immutable collection logic

---

## Invariants

1. **Collection Invariant** — Only fee module can deposit to treasury
2. **Authorization Invariant** — Only authorized entities can withdraw
3. **Accounting Invariant** — Treasury balance = cumulative fees - cumulative withdrawals
4. **Separation Invariant** — Treasury funds never mixed with user vault funds

## Integration Points

### With Fee Module

```
Fee Module
    │
    └─→ Route platform fees
        └── Treasury Module: collect_fee()
```

### With Governance (Phase 4)

```
Governance Proposal
    │
    ├── "Withdraw X USDC for audit funding"
    ├── Community voting
    ├── Proposal passes
    │
    └─→ Execute: withdraw_treasury()
```

## Treasury Use Cases (Future)

### Phase 1
- Operational expenses
- Development costs
- Security audits
- Marketing and growth

### Phase 4 (Governance-Controlled)
- Protocol development grants
- Security audits and bug bounties
- Liquidity mining incentives
- Community grants
- Revenue distribution to $ARB stakers
- Strategic partnerships
- Emergency reserve fund

## Events (Conceptual)

```rust
event FeeCollected {
    asset: Address,
    amount: i128,
    total_balance: i128,
}

event TreasuryWithdrawal {
    to: Address,
    asset: Address,
    amount: i128,
    authorized_by: Address,
    purpose: String,  // Phase 4: proposal ID
}

event TreasuryDestinationUpdated {
    old_destination: Address,
    new_destination: Address,
    updated_by: Address,
}
```

## Testing Requirements

### Unit Tests
- [ ] Fee collection from fee module
- [ ] Treasury balance tracking
- [ ] Authorized withdrawal
- [ ] Unauthorized withdrawal blocked
- [ ] Treasury destination update authorization

### Integration Tests
- [ ] Full profit → fee → treasury flow
- [ ] Multi-asset treasury management
- [ ] Governance proposal execution (Phase 4)

### Security Tests
- [ ] Unauthorized collection attempt blocked
- [ ] Unauthorized withdrawal blocked
- [ ] Treasury hijacking prevention
- [ ] Arithmetic overflow/underflow

### Invariant Tests
- [ ] Only fee module can collect
- [ ] Treasury balance accuracy
- [ ] User funds never in treasury
- [ ] Withdrawal authorization always enforced

## Phase Evolution

### Phase 1 (MVP)
- Simple treasury address
- Admin-controlled withdrawals
- Basic fee collection
- Transparent accounting

### Phase 4 (Governance)
- DAO-controlled treasury contract
- Proposal-based withdrawals
- Multi-signature security
- Revenue sharing with stakers
- Time-locked operations
- Transparent governance process

## Implementation Notes

**NOT TO BE IMPLEMENTED NOW — ARCHITECTURAL DOCUMENTATION ONLY**

When implementing:
1. Separate treasury funds from user funds completely
2. Implement robust authorization checks
3. Consider multi-signature for Phase 1 admin
4. Emit events for all treasury operations
5. Plan for Phase 4 governance transition
6. Document withdrawal approval process
7. Consider time-locks for security

## Governance Integration (Phase 4)

### Proposal Process

```
1. Create Proposal
   - Specify withdrawal amount and destination
   - Provide justification and plan
   
2. Community Review Period
   - Public discussion
   - $ARB holder voting
   
3. Voting Period
   - Token-weighted voting
   - Quorum requirements
   
4. Execution
   - If passed: Time-locked execution
   - If failed: Proposal rejected
   
5. Transparency
   - On-chain voting record
   - Withdrawal tracking
   - Community accountability
```

## References

- [DAO Treasury Management Best Practices](https://daotoolbox.org)
- [Multi-Signature Wallets on Stellar](https://developers.stellar.org/docs/learn/encyclopedia/security/signatures-multisig)

---

**Status:** Architectural foundation complete. Implementation pending.
