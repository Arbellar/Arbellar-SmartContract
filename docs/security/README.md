# Security Documentation

This directory contains threat models, security analysis, and attack scenario documentation for the Arbellar smart contract protocol.

## Threat Model

### Assets at Risk

1. **User Vault Funds** — Primary target for attackers
2. **Protocol Treasury** — Platform fees accumulated
3. **Protocol Integrity** — System availability and correctness
4. **User Authorization** — Wallet and signature security

### Threat Actors

1. **External Attackers** — Malicious actors attempting to steal funds
2. **Compromised Backend** — Backend system acting maliciously
3. **Malicious Frontend** — Phishing or fake frontend
4. **Malicious Admin** — Admin abuse of emergency controls
5. **Smart Contract Exploiters** — Vulnerability exploitation

---

## Attack Scenarios

### 1. Unauthorized Vault Withdrawal

**Attack:** Attacker attempts to withdraw funds from victim's vault

**Attack Vector:**
- Direct contract call with forged authorization
- Signature replay attack
- Authorization bypass exploit

**Defenses:**
- Soroban `require_auth()` enforcement
- Vault ownership validation
- Signature verification built into Soroban
- No alternative withdrawal paths

**Test Coverage:**
```rust
#[test]
fn test_unauthorized_withdrawal_blocked() {
    // Attempt withdrawal from another user's vault
    // Expected: Error::Unauthorized
}
```

---

### 2. Principal Theft During Execution

**Attack:** Execution fails but consumes user principal

**Attack Vector:**
- Execution module fails to return principal
- Arithmetic error reduces vault balance
- Partial execution state corruption

**Defenses:**
- Atomic transaction boundaries (Stellar)
- Explicit principal tracking
- Invariant validation after execution
- Failed execution reverts all state changes

**Test Coverage:**
```rust
#[test]
fn test_failed_execution_returns_principal() {
    // Execute unprofitable arbitrage
    // Expected: Transaction reverts, vault balance unchanged
}
```

---

### 3. Backend Compromise

**Attack:** Compromised backend submits malicious execution requests

**Attack Vectors:**
- Excessive trade amounts
- Manipulated min_output_amount
- Unauthorized asset usage
- Malicious execution routes

**Defenses:**
- Maximum trade size limits (contract-enforced)
- Asset whitelist validation
- Minimum profitability constraints
- User vault authorization required
- Admin can pause executions in emergency

**Test Coverage:**
```rust
#[test]
fn test_backend_compromise_limits() {
    // Submit execution with excessive amount
    // Submit execution with unsupported asset
    // Expected: Validation errors
}
```

---

### 4. Fee Manipulation

**Attack:** Attacker manipulates fee calculation to reduce platform fee

**Attack Vectors:**
- Arithmetic overflow/underflow
- Fee bypass via alternative profit distribution
- Fee percentage manipulation

**Defenses:**
- On-chain fee calculation (backend cannot manipulate)
- Safe arithmetic (no overflow)
- Single profit distribution path through fee module
- Fee percentage bounds (10-20%)

**Test Coverage:**
```rust
#[test]
fn test_fee_calculation_integrity() {
    // Test various profit amounts
    // Validate 80/20 split always correct
}
```

---

### 5. Treasury Hijacking

**Attack:** Malicious actor changes treasury destination to steal fees

**Attack Vector:**
- Unauthorized `set_treasury_destination()` call
- Admin key compromise

**Defenses:**
- Strict authorization on treasury configuration
- Multi-signature admin recommended
- Event emission for transparency
- Time-lock on changes (Phase 4)

**Test Coverage:**
```rust
#[test]
fn test_treasury_destination_authorization() {
    // Attempt to change treasury as non-admin
    // Expected: Error::Unauthorized
}
```

---

### 6. Reentrancy Attack

**Attack:** Reentrancy during execution to manipulate state

**Attack Vector:**
- Callback during external call
- State corruption via reentrant calls

**Defenses:**
- Vault locked during execution (`VaultStatus::InExecution`)
- Soroban execution model differs from EVM
- State changes before external calls
- Atomic transaction boundaries

**Test Coverage:**
```rust
#[test]
fn test_concurrent_execution_prevention() {
    // Attempt execution while vault in execution
    // Expected: Error::VaultLocked
}
```

---

### 7. Oracle/Price Manipulation

**Attack:** Manipulated market data causes bad execution

**Attack Vector:**
- SDEX orderbook manipulation
- Soroswap pool manipulation
- Backend provides false opportunity data

**Defenses:**
- On-chain profitability validation
- Transaction reverts if unprofitable
- Principal protected by atomic transaction
- Minimum output enforcement

**Limitation:** Contract cannot detect all price manipulations; relies on backend data quality and market liquidity.

---

### 8. Overflow/Underflow Exploits

**Attack:** Integer arithmetic errors cause incorrect accounting

**Attack Vector:**
- Large deposit causing overflow
- Withdrawal causing underflow
- Profit calculation overflow

**Defenses:**
- Safe arithmetic throughout
- Input validation (amount > 0, amount <= balance)
- Rust's default overflow checking in debug mode
- Explicit overflow checks in production

**Test Coverage:**
```rust
#[test]
fn test_arithmetic_edge_cases() {
    // Test with i128::MAX
    // Test with very large profits
    // Expected: Proper handling or explicit errors
}
```

---

### 9. Emergency Admin Abuse

**Attack:** Emergency admin uses pause to harm users

**Attack Vector:**
- Permanent protocol freeze
- Preventing user withdrawals
- Unauthorized fund access

**Defenses:**
- Withdrawals cannot be paused (always allowed)
- Emergency admin cannot confiscate funds
- All emergency actions emit events
- Phase 4: Governance can replace admin

**Test Coverage:**
```rust
#[test]
fn test_emergency_withdrawal_during_pause() {
    // Pause protocol
    // User withdraws funds
    // Expected: Withdrawal succeeds
}
```

---

### 10. Smart Contract Upgrade Exploit

**Attack:** Malicious upgrade replaces contract logic

**Attack Vector:**
- Unauthorized upgrade
- Malicious upgrade implementation

**Defenses:**
- **Option 1:** Immutable contract (no upgrade capability)
- **Option 2:** Admin-controlled upgrade with time-lock
- **Option 3 (Phase 4):** Governance-controlled upgrade

**Recommendation:** Start immutable or with strict admin control, transition to governance.

---

## Security Invariants

See [`../invariants/README.md`](../invariants/README.md) for detailed invariants.

Key invariants:
1. User principal cannot decrease except via authorized withdrawal
2. Platform fees only charged on positive profit
3. Unauthorized actors cannot withdraw user funds
4. Failed execution does not consume principal
5. Treasury destination cannot change without authorization

---

## Security Audit Checklist

### Pre-Audit
- [ ] Comprehensive test coverage (unit, integration, security)
- [ ] All invariants tested
- [ ] Code documentation complete
- [ ] Threat model documented
- [ ] External dependencies reviewed

### Audit Scope
- [ ] Authorization logic
- [ ] Arithmetic operations
- [ ] State transition validity
- [ ] External integration security (SDEX, Soroswap)
- [ ] Emergency control safety
- [ ] Upgrade mechanisms (if any)
- [ ] Event emission completeness

### Post-Audit
- [ ] All findings addressed or accepted
- [ ] Regression testing
- [ ] Public audit report
- [ ] Bug bounty program launch

---

## Security Best Practices

1. **Principle of Least Privilege** — Minimal permissions for each role
2. **Defense in Depth** — Multiple security layers
3. **Fail-Safe Defaults** — Errors favor user protection
4. **Explicit Authorization** — All sensitive operations require authorization
5. **Input Validation** — Validate all external inputs
6. **Safe Arithmetic** — Prevent overflow/underflow
7. **Transparent Operations** — Emit events for all state changes
8. **Atomic Transactions** — Critical operations execute atomically
9. **Formal Verification** — Consider formal verification for critical paths (optional)

---

## Incident Response

### Detection
- Automated monitoring
- Community reports
- Security research disclosures

### Assessment
- Severity evaluation
- User fund risk assessment
- Affected component identification

### Response
- Emergency pause if needed
- User communication
- Incident mitigation

### Resolution
- Fix deployment
- Security validation
- Protocol resume
- Post-mortem analysis

---

## Bug Bounty Program (Future)

### Scope
- All smart contract vulnerabilities
- Critical: Fund theft, principal loss
- High: Availability disruption, fee manipulation
- Medium: State corruption, minor arithmetic errors
- Low: Documentation issues, gas optimizations

### Rewards
- Critical: $10,000+
- High: $5,000 - $10,000
- Medium: $1,000 - $5,000
- Low: $100 - $1,000

### Process
1. Responsible disclosure to security@arbellar.io
2. Vulnerability assessment
3. Fix development and testing
4. Public disclosure coordination
5. Bounty payment

---

## References

- [Soroban Security Best Practices](https://soroban.stellar.org/)
- [Smart Contract Security](https://consensys.github.io/smart-contract-best-practices/)
- [Stellar Security Guide](https://developers.stellar.org/docs/learn/encyclopedia/security)

---

**Status:** Security model documented. Audit and bug bounty programs pending mainnet preparation.
