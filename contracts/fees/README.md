# Fee Module

**Phase:** MVP (Phase 1), Protocol (Phase 4)  
**Status:** 📋 Architectural Documentation

## Overview

The Fee module calculates and distributes arbitrage profits between users and the platform. It enforces the performance fee model and routes platform fees to the treasury.

## Responsibilities

✅ **Profit Calculation** — Calculate realized profit from arbitrage execution  
✅ **Performance Fee Computation** — Calculate platform fee (20% in Phase 1, 10-20% configurable in Phase 4)  
✅ **Profit Distribution** — Split profit between user and platform  
✅ **Fee Collection** — Route platform fees to treasury  
✅ **Fee Accounting** — Track collected fees

## Fee Model

### Phase 1 (MVP) — Fixed 80/20 Split

```
Arbitrage Profit
    │
    ├── 80% → User Vault
    └── 20% → Platform Treasury
```

**Key Principle:** Fees only charged on **positive profit**

- Failed execution → No fee
- Break-even execution → No fee
- Profitable execution → 20% platform fee

### Phase 4 — Configurable & Staking Discounts

```
Base Fee: 10-20% (governance-controlled)
    │
    ├── Stakers → Discounted fee (e.g., 10%)
    └── Non-stakers → Standard fee (e.g., 20%)
```

## Key Operations (Conceptual)

### `distribute_profit(vault_id: VaultId, total_profit: i128) -> Result<ProfitSplit>`

Calculates and distributes profit split.

**Parameters:**
- `vault_id` — User vault receiving profit
- `total_profit` — Total profit from arbitrage (must be positive)

**Calculation:**
```rust
platform_fee = total_profit * fee_percentage / 100
user_profit = total_profit - platform_fee
```

**State Changes:**
- User profit credited to vault
- Platform fee routed to treasury

**Returns:**
```rust
pub struct ProfitSplit {
    pub total_profit: i128,
    pub user_profit: i128,
    pub platform_fee: i128,
    pub fee_percentage: u32,
}
```

**Invariants:**
- `user_profit + platform_fee = total_profit`
- `platform_fee <= total_profit * 0.20` (Phase 1)
- `platform_fee > 0` only if `total_profit > 0`

---

### `calculate_fee(profit: i128, fee_percentage: u32) -> i128`

Calculates platform fee amount.

**Formula:** `fee = profit * fee_percentage / 100`

**Phase 1:** `fee_percentage = 20`  
**Phase 4:** `fee_percentage = 10-20` (governance-controlled)

---

### `get_fee_config() -> FeeConfig`

Returns current fee configuration.

```rust
pub struct FeeConfig {
    pub base_fee_percentage: u32,      // 20 in Phase 1
    pub min_fee_percentage: u32,       // 10 (Phase 4 governance bound)
    pub max_fee_percentage: u32,       // 20 (Phase 4 governance bound)
    pub staker_discount: u32,          // 0 in Phase 1, 10 in Phase 4
}
```

---

### `set_fee_config(config: FeeConfig) -> Result<()>`

**(Admin/Governance)** Updates fee configuration.

**Authorization:** Protocol admin (Phase 1), Governance (Phase 4)

**Constraints:**
- `min_fee_percentage >= 10`
- `max_fee_percentage <= 20`
- `base_fee_percentage` must be within bounds

---

## Authorization Model

| Operation | Phase 1 | Phase 4 |
|-----------|---------|---------|
| `distribute_profit()` | Execution module only | Execution module only |
| `calculate_fee()` | Internal | Internal |
| `get_fee_config()` | Public (read-only) | Public (read-only) |
| `set_fee_config()` | Admin only | Governance only |

## Security Considerations

### Threat: Fee Manipulation

**Attack:** Attacker tries to reduce platform fee artificially

**Defense:**
- Fee calculation done on-chain (backend cannot manipulate)
- Fee percentage bounds enforced (10-20%)
- Only authorized roles can change fee config
- State changes logged via events

---

### Threat: Fee Bypass

**Attack:** Execution avoids fee module to skip fee payment

**Defense:**
- Execution module must call fee distribution
- No alternative profit distribution path
- Architectural enforcement through module boundaries

---

### Threat: User Profit Theft

**Attack:** Platform fee exceeds configured limits

**Defense:**
- Fee percentage bounds enforced
- Invariant: `platform_fee <= total_profit * max_fee_percentage / 100`
- Tests validate fee calculation accuracy

---

## Invariants

1. **Fee Percentage Invariant** — Fee must be within 10-20% bounds
2. **Profit Split Invariant** — `user_profit + platform_fee = total_profit`
3. **Non-Negative Profit Invariant** — Fees only charged on positive profit
4. **No Fee on Failure Invariant** — Failed execution generates zero fee

## Integration Points

### With Execution Module

```
Execution Module
    │
    ├── Calculate total profit
    │
    └─→ Fee Module: distribute_profit()
        ├─→ User profit → Vault
        └─→ Platform fee → Treasury
```

### With Treasury Module

```
Fee Module
    │
    └─→ Route platform fee to treasury
        └── Treasury Module: collect_fee()
```

## Events (Conceptual)

```rust
event ProfitDistributed {
    vault_id: VaultId,
    total_profit: i128,
    user_profit: i128,
    platform_fee: i128,
    fee_percentage: u32,
}

event FeeConfigUpdated {
    old_fee_percentage: u32,
    new_fee_percentage: u32,
    updated_by: Address,
}
```

## Testing Requirements

### Unit Tests
- [ ] Fee calculation accuracy (various profit amounts)
- [ ] 80/20 split correctness
- [ ] Zero profit → zero fee
- [ ] Negative profit handling (should not occur, but validate)
- [ ] Fee percentage bounds validation
- [ ] Fee config update authorization

### Integration Tests
- [ ] Profit distribution flow from execution
- [ ] Treasury routing integration
- [ ] Multi-execution fee accumulation

### Security Tests
- [ ] Unauthorized fee config change blocked
- [ ] Fee manipulation attempts blocked
- [ ] Fee bypass prevention
- [ ] Arithmetic overflow/underflow

### Invariant Tests
- [ ] Profit split invariant (always sums to total)
- [ ] Fee percentage bounds (always 10-20% in Phase 4)

## Phase Evolution

### Phase 1 (MVP)
- Fixed 20% platform fee
- Simple 80/20 split
- No staking discounts

### Phase 4 (Governance & Staking)
- Configurable 10-20% fee via governance
- Staking discounts for $ARB holders
- Dynamic fee adjustment based on protocol metrics

## Implementation Notes

**NOT TO BE IMPLEMENTED NOW — ARCHITECTURAL DOCUMENTATION ONLY**

When implementing:
1. Use safe arithmetic (no overflow)
2. Validate all inputs
3. Test edge cases (very small/large profits)
4. Consider rounding behavior
5. Emit events for all fee distributions
6. Document fee calculation precisely

---

**Status:** Architectural foundation complete. Implementation pending.
