# Vault Module

**Phase:** MVP (Phase 1)  
**Status:** 📋 Architectural Documentation

## Overview

The Vault module is the core accounting and custody layer of the Arbellar protocol. It manages user-owned vaults that hold assets for arbitrage execution while maintaining strict ownership boundaries and principal protection.

## Responsibilities

### Core Functions

✅ **Vault Lifecycle Management**
- Create individual user vaults
- Initialize vault state and ownership
- Track vault metadata

✅ **Asset Custody**
- Hold user-deposited assets securely
- Maintain accurate balance accounting
- Support multiple asset types (USDC, XLM initially)

✅ **Deposit Operations**
- Accept user asset deposits
- Validate deposit amounts and assets
- Update vault balances
- Emit deposit events

✅ **Withdrawal Operations**
- Process authorized withdrawals
- Validate withdrawal amounts
- Update vault balances
- Emit withdrawal events

✅ **Balance Queries**
- Provide current vault balance
- Support multi-asset balance queries
- Enable balance verification

✅ **Authorization**
- Enforce vault ownership rules
- Validate user permissions
- Prevent unauthorized access

✅ **Principal Protection**
- Maintain separation between principal and profit
- Protect user capital during execution
- Enforce accounting invariants

## Key Operations (Conceptual)

### `create_vault(user: Address) -> VaultId`

Creates a new vault for a user.

**Authorization:** User signature required

**State Changes:**
- New vault entry created
- Vault ownership assigned to user
- Initial balance set to zero

**Events:** `VaultCreated(user, vault_id)`

**Invariants:**
- One user can have one vault (or multiple, TBD)
- Vault ID must be unique
- Vault owner must be valid address

---

### `deposit(user: Address, asset: Address, amount: i128) -> Result<()>`

Deposits assets into user's vault.

**Authorization:** User signature required

**Validations:**
- Asset must be supported (USDC or XLM in Phase 1)
- Amount must be positive
- User must have sufficient balance in wallet
- Vault must exist

**State Changes:**
- User wallet balance decreased
- Vault balance increased
- Total contract holdings increased

**Events:** `Deposit(user, asset, amount, new_balance)`

**Invariants:**
- Vault balance must increase by exactly `amount`
- Total contract holdings = sum of all vault balances
- User wallet balance must decrease by `amount`

---

### `withdraw(user: Address, asset: Address, amount: i128) -> Result<()>`

Withdraws assets from user's vault.

**Authorization:** User signature required (user must be vault owner)

**Validations:**
- User must be vault owner
- Vault balance must be sufficient
- Amount must be positive
- Withdrawal must not violate execution locks (if any)

**State Changes:**
- Vault balance decreased
- User wallet balance increased
- Total contract holdings decreased

**Events:** `Withdrawal(user, asset, amount, remaining_balance)`

**Invariants:**
- Vault balance must decrease by exactly `amount`
- User wallet balance must increase by `amount`
- Total contract holdings = sum of all vault balances
- Cannot withdraw more than balance

---

### `get_balance(user: Address, asset: Address) -> i128`

Queries current vault balance for a specific asset.

**Authorization:** None (read-only)

**Returns:** Current balance of `asset` in user's vault

**Use Cases:**
- Frontend vault display
- Backend execution planning
- User balance verification
- Audit and accounting

---

### `transfer_for_execution(vault: VaultId, asset: Address, amount: i128) -> Result<()>`

**(Internal Operation)** Temporarily moves assets from vault for execution.

**Authorization:** Only callable by execution module

**Purpose:** Enable atomic arbitrage execution while maintaining accounting

**State Changes:**
- Vault balance marked as "in execution"
- Assets available for arbitrage operations

**Constraints:**
- Must be paired with `return_from_execution()`
- Cannot be called if vault is already in execution
- Execution must complete or revert atomically

**Security:** Principal must be returned if execution fails

---

### `return_from_execution(vault: VaultId, asset: Address, principal: i128, profit: i128) -> Result<()>`

**(Internal Operation)** Returns assets after execution with profit accounting.

**Authorization:** Only callable by execution module

**Purpose:** Complete execution cycle and account for profit

**State Changes:**
- Principal returned to vault
- Profit split between user and platform (via fee module)
- Vault marked as available for new execution

**Invariants:**
- `principal` must equal originally transferred amount
- `profit` must be non-negative (failed execution has profit = 0)
- User principal must not decrease

---

## Vault State Model (Conceptual)

```rust
pub struct Vault {
    pub owner: Address,
    pub balances: Map<Address, i128>,  // asset -> balance
    pub status: VaultStatus,
    pub created_at: u64,
}

pub enum VaultStatus {
    Active,
    InExecution,
    Paused,
}

pub struct VaultBalance {
    pub principal: i128,
    pub realized_profit: i128,
}
```

## Authorization Model

| Operation | Required Authorization |
|-----------|----------------------|
| `create_vault()` | User signature |
| `deposit()` | User signature (vault owner) |
| `withdraw()` | User signature (vault owner) |
| `get_balance()` | None (read-only) |
| `transfer_for_execution()` | Execution module only |
| `return_from_execution()` | Execution module only |

## Security Considerations

### Threat: Unauthorized Withdrawal

**Attack:** Malicious actor attempts to withdraw from another user's vault

**Defense:**
- `user.require_auth()` enforces signature
- Ownership validation: `vault.owner == user`
- Soroban's authorization framework prevents spoofing

---

### Threat: Balance Manipulation

**Attack:** Attacker tries to inflate vault balance

**Defense:**
- All balance changes through authorized operations only
- Arithmetic validation (no overflow/underflow)
- Total holdings invariant enforced

---

### Threat: Principal Theft During Execution

**Attack:** Execution module fails to return principal

**Defense:**
- Atomic transaction boundaries (Stellar)
- Explicit principal tracking in `return_from_execution()`
- Invariant validation: principal must be returned
- Failed execution reverts state

---

### Threat: Double-Spend via Concurrent Execution

**Attack:** Multiple executions access same vault simultaneously

**Defense:**
- `VaultStatus::InExecution` prevents concurrent access
- Atomic state transitions
- Execution lock must be released before next execution

---

## Invariants

### Vault Invariants

1. **Ownership Invariant**
   - Every vault has exactly one owner
   - Owner cannot be changed (or requires explicit transfer with authorization)

2. **Balance Invariant**
   - Vault balance must always be non-negative
   - Sum of all vault balances = total contract asset holdings

3. **Principal Protection Invariant**
   - User principal cannot decrease except via authorized withdrawal
   - Execution failure must not consume principal

4. **Authorization Invariant**
   - Only vault owner can deposit/withdraw from their vault
   - Only execution module can access `transfer_for_execution()`

5. **Accounting Invariant**
   - Every deposit increases vault balance by exact amount
   - Every withdrawal decreases vault balance by exact amount
   - Deposits + profit - withdrawals = current balance

## Integration Points

### With Execution Module

```
Execution Module
    │
    ├── Request access to vault funds
    │   └─→ transfer_for_execution()
    │
    ├── Execute arbitrage
    │
    └── Return funds with profit accounting
        └─→ return_from_execution()
```

### With Fee Module

```
Vault Module
    │
    └── Provides profit amount
        └─→ Fee Module calculates split
            └─→ User profit returned to vault
            └─→ Platform fee routed to treasury
```

### With Stellar Asset Contracts

```
User Wallet (SAC)
    │
    ├─→ deposit() → Vault Contract
    │
    └─← withdraw() ← Vault Contract
```

## Error Handling (Conceptual)

```rust
pub enum VaultError {
    Unauthorized,           // User not vault owner
    VaultNotFound,          // Vault doesn't exist
    InvalidAsset,           // Asset not supported
    InvalidAmount,          // Amount <= 0 or exceeds balance
    InsufficientBalance,    // Withdrawal exceeds balance
    VaultInExecution,       // Vault locked for execution
    VaultPaused,            // Vault paused by emergency controls
    AccountingError,        // Invariant violation detected
}
```

## Events (Conceptual)

```rust
// Vault created
event VaultCreated {
    user: Address,
    vault_id: VaultId,
    timestamp: u64,
}

// Deposit completed
event Deposit {
    user: Address,
    asset: Address,
    amount: i128,
    new_balance: i128,
    timestamp: u64,
}

// Withdrawal completed
event Withdrawal {
    user: Address,
    asset: Address,
    amount: i128,
    remaining_balance: i128,
    timestamp: u64,
}

// Execution started
event ExecutionStarted {
    vault_id: VaultId,
    asset: Address,
    amount: i128,
}

// Execution completed
event ExecutionCompleted {
    vault_id: VaultId,
    principal_returned: i128,
    profit: i128,
}
```

## Testing Requirements

### Unit Tests

- [ ] Vault creation with valid user
- [ ] Deposit with supported asset
- [ ] Deposit with unsupported asset (should fail)
- [ ] Deposit with zero/negative amount (should fail)
- [ ] Withdrawal by vault owner
- [ ] Withdrawal by non-owner (should fail)
- [ ] Withdrawal exceeding balance (should fail)
- [ ] Balance query accuracy
- [ ] Multiple deposits and withdrawals
- [ ] Balance invariant maintenance

### Integration Tests

- [ ] Deposit → Execution → Profit → Withdrawal flow
- [ ] Multi-asset vault operations
- [ ] Concurrent vault operations for different users
- [ ] Vault interaction with fee module
- [ ] Emergency pause prevents deposits/withdrawals

### Security Tests

- [ ] Unauthorized withdrawal attempt blocked
- [ ] Vault balance manipulation attempt blocked
- [ ] Concurrent execution prevention
- [ ] Overflow/underflow scenarios
- [ ] Principal theft during execution blocked
- [ ] Invalid state transition blocked

### Invariant Tests

- [ ] Total holdings = sum of vault balances (always)
- [ ] Vault balance never negative
- [ ] Principal protection maintained across executions
- [ ] Ownership immutability

## Phase Evolution

### Phase 1 (MVP) — Current Scope

- Single vault per user
- Two assets: USDC, XLM
- Basic deposit/withdrawal
- Execution integration
- Principal protection

### Phase 2 (Multi-Asset Expansion)

- Multi-asset vaults (AQUA, BTC, ETH, EURC)
- Enhanced vault configuration
- User-defined risk parameters
- Execution limits per vault

### Phase 3 (AI Strategy)

- Strategy-specific vaults
- Multi-hop execution support
- Advanced profit accounting

### Phase 4 (Protocol Liquidity)

- Vault integration with flash loans
- Liquidity provider vaults
- Revenue sharing for LPs

## Implementation Notes

**NOT TO BE IMPLEMENTED NOW — ARCHITECTURAL DOCUMENTATION ONLY**

When implementing:

1. Use Soroban SDK storage primitives efficiently
2. Implement comprehensive authorization checks
3. Use safe arithmetic (no overflow/underflow)
4. Emit events for all state changes
5. Write thorough tests before deployment
6. Consider storage cost optimization
7. Plan for potential contract upgrades
8. Document all public functions

## References

- [Soroban Authorization](https://soroban.stellar.org/docs/learn/authorization)
- [Soroban Storage](https://soroban.stellar.org/docs/learn/persisting-data)
- [Stellar Asset Contracts](https://soroban.stellar.org/docs/built-in-contracts/stellar-asset-contract)

---

**Status:** Architectural foundation complete. Implementation pending.
