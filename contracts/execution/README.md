# Execution Module

**Phase:** MVP (Phase 1), Expansion (Phase 2), AI (Phase 3), Protocol (Phase 4)  
**Status:** 📋 Architectural Documentation

## Overview

The Execution module manages arbitrage execution authorization, validation, and atomic transaction boundaries. It serves as the critical gateway between backend opportunity discovery and on-chain fund movement, enforcing protocol-level constraints and principal protection.

## Core Principle

**The smart contract DOES NOT discover arbitrage opportunities.**

```
Backend (Off-Chain)              Smart Contract (On-Chain)
─────────────────────            ──────────────────────────
Market Intelligence    ────────▶  Execution Authorization
Opportunity Discovery             Protocol Constraint Validation
Profitability Analysis            Atomic Execution
Route Planning                    Principal Protection
                                  Profit Accounting
```

The backend discovers opportunities; the contract validates and executes them safely.

## Responsibilities

### Core Functions

✅ **Execution Authorization**
- Validate execution requests from backend
- Verify caller authorization
- Check protocol constraints

✅ **Parameter Validation**
- Validate asset types
- Validate trade amounts
- Validate minimum output requirements
- Validate execution routes

✅ **Atomic Execution Boundaries**
- Define atomic transaction scope
- Ensure all operations complete or none do
- Prevent partial execution states

✅ **Principal Protection**
- Access vault funds for execution
- Guarantee principal return on failure
- Enforce minimum profitability constraints

✅ **Profitability Validation**
- Validate minimum expected output
- Calculate actual profit realized
- Reject unprofitable executions

✅ **Execution Recording**
- Log execution attempts
- Record execution outcomes
- Track execution metrics

## Key Operations (Conceptual)

### `execute_arbitrage(params: ExecutionParams) -> Result<ExecutionResult>`

Executes a validated arbitrage opportunity.

**Authorization:** 
- Backend execution authority required
- User vault owner authorization required (for fund access)

**Parameters:**
```rust
pub struct ExecutionParams {
    pub vault_id: VaultId,
    pub input_asset: Address,
    pub output_asset: Address,
    pub input_amount: i128,
    pub min_output_amount: i128,
    pub route: ExecutionRoute,
    pub deadline: u64,
}

pub enum ExecutionRoute {
    SDEXToSoroswap,
    SoroswapToSDEX,
    // Phase 2+: Multi-hop routes
}
```

**Execution Flow:**

1. **Validate Request**
   - Check protocol not paused
   - Validate execution authority
   - Validate vault exists and has sufficient balance
   - Validate assets are supported
   - Validate amounts are positive
   - Check deadline not exceeded

2. **Lock Vault**
   - Mark vault as `InExecution`
   - Transfer funds from vault to execution context

3. **Execute Arbitrage (Atomic)**
   - Execute first leg (e.g., buy XLM with USDC on SDEX)
   - Execute second leg (e.g., sell XLM for USDC on Soroswap)
   - Validate output meets `min_output_amount`

4. **Calculate Profit**
   - `profit = output_amount - input_amount`
   - If `profit < 0`, transaction reverts
   - Principal protected by atomic revert

5. **Distribute Profit**
   - Call fee module to split profit
   - User profit → vault
   - Platform fee → treasury

6. **Return Principal + User Profit**
   - Return funds to vault
   - Unlock vault status

7. **Record Execution**
   - Emit execution event
   - Update execution metrics

**Events:** `ExecutionCompleted(vault_id, input_amount, output_amount, profit, fee)`

**Invariants:**
- Principal must be returned to vault
- Profit must be non-negative (else revert)
- Vault balance after execution ≥ vault balance before execution
- Failed execution must revert all state changes

---

### `validate_execution_params(params: ExecutionParams) -> Result<()>`

Validates execution parameters before execution.

**Validations:**
- Assets must be in supported registry
- Amounts must be positive and within limits
- Route must be valid
- Vault must have sufficient balance
- Deadline must be in future
- Min output must be reasonable (slippage bounds)

**Returns:** `Ok(())` if valid, `Error` otherwise

---

### `calculate_profitability(input_amount: i128, output_amount: i128) -> i128`

Calculates realized profit from execution.

**Formula:** `profit = output_amount - input_amount`

**Returns:** 
- Positive value = profitable execution
- Zero = break-even
- Negative = unprofitable (should cause revert)

---

## Execution Route Model (Conceptual)

### Phase 1 — Single-Hop

```rust
pub enum ExecutionRouteV1 {
    // USDC → XLM on SDEX, XLM → USDC on Soroswap
    SDEXToSoroswap {
        input_asset: Address,   // USDC
        intermediate: Address,  // XLM
        output_asset: Address,  // USDC
    },
    
    // USDC → XLM on Soroswap, XLM → USDC on SDEX
    SoroswapToSDEX {
        input_asset: Address,
        intermediate: Address,
        output_asset: Address,
    },
}
```

### Phase 2 — Multi-Asset

Expanded to support AQUA, BTC, ETH, EURC.

### Phase 3 — Multi-Hop

```rust
pub enum ExecutionRouteV3 {
    MultiHop {
        path: Vec<Address>,  // e.g., [USDC, XLM, AQUA, USDC]
        venues: Vec<Venue>,  // e.g., [SDEX, Soroswap, SDEX]
    },
}
```

## Authorization Model

| Operation | Required Authorization |
|-----------|----------------------|
| `execute_arbitrage()` | Backend execution authority + vault owner approval |
| `validate_execution_params()` | Execution authority |
| `calculate_profitability()` | Internal only |

## Security Considerations

### Threat: Backend Compromise

**Attack:** Compromised backend submits malicious execution parameters

**Defense:**
- Contract validates all parameters
- Maximum trade size limits enforced
- Minimum output requirements prevent value extraction
- Asset whitelist prevents unsupported tokens
- Principal protection prevents capital loss
- User can emergency withdraw if backend unavailable

---

### Threat: Slippage Exploitation

**Attack:** Execution with excessive slippage extracts value

**Defense:**
- `min_output_amount` parameter enforced
- Slippage bounds configured at protocol level
- Execution reverts if output < minimum

---

### Threat: Reentrancy (Soroban-Specific)

**Attack:** Reentrancy attack during execution

**Defense:**
- Vault locked during execution (`VaultStatus::InExecution`)
- Soroban's execution model has different reentrancy characteristics than EVM
- Atomic transaction boundaries
- State changes finalized before external calls where possible

---

### Threat: Oracle/Price Manipulation

**Attack:** Manipulated market data causes bad execution

**Defense:**
- On-chain profitability validation
- Transaction reverts if unprofitable
- Principal protected by atomic transaction
- Backend responsible for opportunity quality

---

### Threat: Deadline Bypass

**Attack:** Stale execution parameters executed after market shift

**Defense:**
- Deadline parameter enforced on-chain
- Execution rejected if `block_timestamp > deadline`

---

## Invariants

### Execution Invariants

1. **Principal Protection Invariant**
   - User principal balance after execution ≥ principal balance before execution
   - Failed execution must not consume capital

2. **Profitability Invariant**
   - Execution with `profit < 0` must revert
   - Only profitable executions can complete

3. **Atomicity Invariant**
   - All execution steps complete together or none complete
   - No partial execution states

4. **Authorization Invariant**
   - Only authorized execution authority can execute
   - User vault funds cannot be accessed without proper authorization

5. **Asset Invariant**
   - Only whitelisted assets can be used
   - Unsupported assets rejected

6. **Lock Invariant**
   - Vault cannot be in multiple executions simultaneously
   - Lock must be released after execution completes or reverts

## Integration Points

### With Vault Module

```
Execution Module
    │
    ├─→ Request vault access
    │   └── transfer_for_execution()
    │
    ├── Perform arbitrage
    │
    └─→ Return principal + profit
        └── return_from_execution()
```

### With Fee Module

```
Execution Module
    │
    ├── Calculate profit
    │
    └─→ Request profit distribution
        └── Fee Module splits profit
            ├─→ User profit to vault
            └─→ Platform fee to treasury
```

### With Backend

```
Backend
    │
    ├── Discover opportunity
    ├── Calculate profitability
    ├── Determine route
    │
    └─→ Submit execution request
        └── Execution Module validates & executes
```

### With SDEX/Soroswap

```
Execution Module
    │
    ├─→ Execute trade on SDEX
    │   └── Stellar native DEX operations
    │
    └─→ Execute trade on Soroswap
        └── Soroswap router contract calls
```

## Error Handling (Conceptual)

```rust
pub enum ExecutionError {
    Unauthorized,
    ProtocolPaused,
    VaultNotFound,
    InsufficientBalance,
    InvalidAsset,
    InvalidAmount,
    InvalidRoute,
    DeadlineExceeded,
    SlippageExceeded,
    UnprofitableExecution,
    ExecutionFailed,
    VaultLocked,
}
```

## Events (Conceptual)

```rust
event ExecutionStarted {
    vault_id: VaultId,
    input_asset: Address,
    input_amount: i128,
    expected_output: i128,
    route: ExecutionRoute,
}

event ExecutionCompleted {
    vault_id: VaultId,
    input_amount: i128,
    output_amount: i128,
    profit: i128,
    user_profit: i128,
    platform_fee: i128,
}

event ExecutionFailed {
    vault_id: VaultId,
    reason: ExecutionError,
}
```

## Testing Requirements

### Unit Tests

- [ ] Valid execution parameter validation
- [ ] Invalid asset rejection
- [ ] Invalid amount rejection
- [ ] Deadline enforcement
- [ ] Profitability calculation accuracy
- [ ] Min output validation

### Integration Tests

- [ ] Full arbitrage execution flow
- [ ] Principal protection on failed execution
- [ ] Profit distribution to vault and treasury
- [ ] Vault lock/unlock cycle
- [ ] Multi-user concurrent execution

### Security Tests

- [ ] Unauthorized execution attempt blocked
- [ ] Backend compromise scenario (invalid params blocked)
- [ ] Slippage exploitation prevented
- [ ] Reentrancy attack prevention
- [ ] Oracle manipulation protection
- [ ] Deadline bypass prevention

### Invariant Tests

- [ ] Principal protection maintained
- [ ] Unprofitable execution reverts
- [ ] Atomic execution (no partial states)
- [ ] Authorization always enforced
- [ ] Vault lock prevents concurrent execution

## Phase Evolution

### Phase 1 (MVP) — Single-Hop Arbitrage

- USDC → XLM → USDC
- Two venues: SDEX and Soroswap
- Simple execution validation
- Basic principal protection

### Phase 2 (Multi-Asset)

- Support AQUA, BTC, ETH, EURC
- Multi-asset pair arbitrage
- Enhanced validation
- Dynamic execution limits

### Phase 3 (Multi-Hop)

- Multi-hop routes (USDC → XLM → AQUA → USDC)
- Complex path validation
- Multi-venue coordination
- Advanced profitability validation

### Phase 4 (Flash Loan Integration)

- Flash loan-enhanced execution
- Protocol liquidity pools
- Larger arbitrage opportunities
- Flash loan fee integration

## Implementation Notes

**NOT TO BE IMPLEMENTED NOW — ARCHITECTURAL DOCUMENTATION ONLY**

When implementing:

1. Prioritize security over gas optimization
2. Implement comprehensive parameter validation
3. Use safe arithmetic throughout
4. Test atomic transaction boundaries thoroughly
5. Emit detailed events for monitoring
6. Consider contract size limits
7. Document all security assumptions
8. Coordinate with backend API design

## Backend Coordination

The execution module expects the backend to provide:

1. **Validated Opportunities**
   - Pre-calculated profitability
   - Realistic min_output_amount
   - Valid execution routes

2. **Market Context**
   - Current liquidity state
   - Expected slippage
   - Deadline buffer

3. **Execution Parameters**
   - Precise asset addresses
   - Accurate amount calculations
   - Appropriate route selection

4. **Failure Handling**
   - Retry logic (off-chain)
   - Alternative route discovery
   - User notifications

## References

- [Soroban Atomic Operations](https://soroban.stellar.org/docs)
- [Stellar Transaction Structure](https://developers.stellar.org/docs/fundamentals-and-concepts/transactions)
- [SDEX Documentation](https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/operations-and-transactions)
- [Soroswap Documentation](https://docs.soroswap.finance)

---

**Status:** Architectural foundation complete. Implementation pending.
