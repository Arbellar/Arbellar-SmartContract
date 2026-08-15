# Contract Invariants

Protocol invariants that must hold true at all times. These are critical properties that should be validated through testing and formal verification.

## Core Invariants

### 1. Principal Protection Invariant

**Statement:** User principal balance cannot decrease except via explicit authorized withdrawal.

**Formula:** `vault.balance_after_execution >= vault.balance_before_execution - authorized_withdrawals`

**Implications:**
- Failed arbitrage must not consume capital
- Execution errors revert state completely
- No hidden fees deducted from principal

**Test:** Property-based testing across all execution scenarios

---

### 2. Fee Bounds Invariant

**Statement:** Platform fees must only be charged on positive profit and must not exceed configured maximum (20% in Phase 1, 10-20% in Phase 4).

**Formula:** 
```
IF profit > 0 THEN
    0 < platform_fee <= profit * max_fee_percentage / 100
ELSE
    platform_fee = 0
```

**Implications:**
- Failed execution generates zero fee
- Fee cannot exceed configured bounds
- User principal never treated as profit

**Test:** Validate across profit amounts from 0 to i128::MAX

---

### 3. Authorization Invariant

**Statement:** Only authorized actors can execute sensitive operations.

**Rules:**
- Only vault owner can withdraw from their vault
- Only execution authority can request arbitrage execution
- Only admin can pause protocol
- Only fee module can collect platform fees

**Implications:**
- No unauthorized fund access
- Strict permission boundaries
- Authorization cannot be bypassed

**Test:** Attempt all operations with unauthorized actors

---

### 4. Accounting Invariant

**Statement:** Total contract holdings equal sum of all vault balances plus treasury balance.

**Formula:** `sum(vault_balances) + treasury_balance = total_contract_holdings`

**Implications:**
- No funds lost or created
- All funds accounted for
- Deposits and withdrawals balance correctly

**Test:** Validate after every state-changing operation

---

### 5. Atomicity Invariant

**Statement:** Critical operations execute completely or not at all.

**Implications:**
- No partial execution states
- Failed operations revert all state changes
- Vault never left in inconsistent state

**Test:** Introduce failures at various execution steps, verify complete revert

---

### 6. Profit Distribution Invariant

**Statement:** Sum of user profit and platform fee equals total profit.

**Formula:** `user_profit + platform_fee = total_profit`

**Implications:**
- All profit accounted for
- No profit lost in distribution
- Split always accurate

**Test:** Validate across various profit amounts

---

### 7. Treasury Routing Invariant

**Statement:** All platform fees must route to authorized treasury address only.

**Implications:**
- Fees cannot be diverted
- Treasury destination validated
- No alternative collection paths

**Test:** Verify fee collection destination in all scenarios

---

### 8. Withdrawal Availability Invariant

**Statement:** Users can always withdraw their funds (even during protocol pause).

**Implications:**
- Emergency pause cannot freeze user funds
- Withdrawal operations never fully disabled
- Users maintain fund access

**Test:** Attempt withdrawal in all protocol states including paused

---

### 9. Execution Lock Invariant

**Statement:** A vault cannot be in multiple executions simultaneously.

**Formula:** `vault.status = InExecution → no new execution until status = Active`

**Implications:**
- Prevents concurrent execution conflicts
- State consistency maintained
- Reentrancy prevention

**Test:** Attempt concurrent executions on same vault

---

### 10. Asset Whitelist Invariant

**Statement:** Only registered supported assets can be used in protocol operations.

**Implications:**
- Unknown tokens rejected
- Asset registry enforced
- No arbitrary token support

**Test:** Attempt operations with unsupported assets

---

## Invariant Testing Strategy

### Property-Based Testing

Use property-based testing frameworks to validate invariants across random inputs:

```rust
#[quickcheck]
fn principal_protection_property(deposit_amount: i128, execution_profit: i128) {
    // Setup vault with deposit
    // Execute arbitrage with given profit
    // Assert: vault.balance >= deposit_amount
}
```

### Fuzzing

Apply fuzzing techniques to discover edge cases that violate invariants.

### Formal Verification

Consider formal verification tools for critical invariants (optional, advanced).

---

## Invariant Monitoring

### On-Chain Assertions

Add explicit invariant checks in contract code:

```rust
fn validate_accounting_invariant(env: &Env) -> Result<(), Error> {
    let total_vaults = calculate_total_vault_balances(env)?;
    let treasury = get_treasury_balance(env)?;
    let contract_holdings = get_contract_total_holdings(env)?;
    
    require!(
        total_vaults + treasury == contract_holdings,
        Error::AccountingInvariantViolation
    );
    
    Ok(())
}
```

### Off-Chain Monitoring

Backend monitors contract state and alerts on potential invariant violations.

---

**Status:** Invariants documented. Testing and validation pending implementation.
