# Arbellar Smart Contracts

This directory contains the Soroban smart contract modules for the Arbellar protocol.

## Contract Architecture

The Arbellar protocol uses a modular architecture with logically separated responsibilities. For Phase 1 (MVP), these modules may be implemented within a **single core vault contract** to ensure:

- **Atomicity:** Critical operations execute together
- **Security:** Reduced attack surface with fewer cross-contract calls
- **Simplicity:** Easier auditing and testing
- **Gas Efficiency:** Lower execution costs

Future phases may extract certain modules into separate contracts if justified by:
- Independent upgrade requirements
- Clear security boundaries
- Governance-controlled delegation
- Flash loan isolation (Phase 4)

## Contract Modules

### Vault (`vault/`)

**Phase:** MVP (Phase 1)

**Responsibilities:**
- User vault accounting and balance tracking
- Deposit and withdrawal operations
- Vault ownership and authorization
- Asset custody rules
- Principal protection

**Key Operations:**
- `create_vault()` — Initialize user vault
- `deposit()` — Deposit assets into vault
- `withdraw()` — Withdraw assets from vault
- `get_balance()` — Query vault balance

**Security Considerations:**
- Only vault owner can withdraw
- Principal must be protected during execution
- Balance accounting must be accurate
- Unauthorized access must be prevented

---

### Execution (`execution/`)

**Phase:** MVP (Phase 1), Expansion (Phase 2), AI (Phase 3)

**Responsibilities:**
- Arbitrage execution authorization
- Atomic operation boundaries
- Profitability validation
- Execution parameter validation
- Principal protection during execution

**Key Operations:**
- `authorize_execution()` — Validate and authorize arbitrage
- `execute_arbitrage()` — Execute atomic arbitrage transaction
- `validate_profitability()` — Ensure minimum profit constraints

**Security Considerations:**
- Backend cannot bypass execution constraints
- Invalid parameters must be rejected
- Failed execution must not consume principal
- Atomic transaction boundaries must be enforced

**Phase Evolution:**
- **Phase 1:** Single-hop USDC → XLM → USDC
- **Phase 2:** Multi-asset and multi-route execution
- **Phase 3:** Multi-hop execution (USDC → XLM → AQUA → USDC)
- **Phase 4:** Flash loan-enhanced execution

---

### Fees (`fees/`)

**Phase:** MVP (Phase 1), Protocol (Phase 4)

**Responsibilities:**
- Profit calculation
- Performance fee computation (20% platform, 80% user in Phase 1)
- User profit distribution
- Platform fee collection
- Fee accounting

**Key Operations:**
- `calculate_profit()` — Compute realized profit from execution
- `distribute_profit()` — Split profit between user and platform
- `collect_fee()` — Route platform fee to treasury

**Security Considerations:**
- Fees only charged on positive profit
- Fee percentage must not exceed configured limits
- User principal never treated as profit
- Fee calculations must be accurate

**Phase Evolution:**
- **Phase 1:** Fixed 80/20 split (20% platform)
- **Phase 2-4:** Configurable 10-20% via governance
- **Phase 4:** Fee discounts for $ARB token stakers

---

### Treasury (`treasury/`)

**Phase:** MVP (Phase 1), Protocol (Phase 4)

**Responsibilities:**
- Treasury routing and accumulation
- Platform fee collection
- Treasury authorization
- Future governance-controlled fund management

**Key Operations:**
- `route_to_treasury()` — Transfer platform fees to treasury
- `get_treasury_balance()` — Query treasury balance
- `authorize_treasury_action()` — Control treasury operations

**Security Considerations:**
- Treasury destination cannot be arbitrarily changed
- Only authorized roles can manage treasury
- Treasury funds separated from user funds
- Future governance transition documented

**Phase Evolution:**
- **Phase 1:** Admin-controlled treasury
- **Phase 4:** DAO/governance-controlled treasury

---

### Config (`config/`)

**Phase:** MVP (Phase 1), Expansion (Phase 2), Protocol (Phase 4)

**Responsibilities:**
- Supported asset registry
- Fee configuration
- Risk parameters
- Protocol settings
- Execution constraints

**Key Operations:**
- `register_asset()` — Add supported asset
- `set_fee_config()` — Configure fee parameters
- `set_risk_params()` — Configure execution limits
- `get_protocol_config()` — Query protocol configuration

**Security Considerations:**
- Configuration changes require admin authorization
- Fee limits must be enforced (10-20% bounds)
- Asset registry prevents unsupported tokens
- Risk parameters protect against excessive exposure

**Phase Evolution:**
- **Phase 1:** USDC and XLM support
- **Phase 2:** Multi-asset registry (AQUA, BTC, ETH, EURC)
- **Phase 4:** Governance-controlled configuration

---

### Emergency (`emergency/`)

**Phase:** MVP (Phase 1)

**Responsibilities:**
- Emergency pause controls
- Protocol operation suspension
- Emergency administrative actions
- Safe user withdrawal during emergencies

**Key Operations:**
- `pause_protocol()` — Halt new deposits and executions
- `resume_protocol()` — Resume normal operations
- `emergency_withdraw()` — Allow user withdrawals during pause
- `is_paused()` — Query protocol status

**Security Considerations:**
- Emergency admin cannot confiscate user funds
- User withdrawals remain available during pause
- Pause controls prevent further exposure during incidents
- Emergency authority eventually transitions to governance

**Constraints:**
- Cannot arbitrarily take user principal
- Cannot redirect treasury funds
- Cannot bypass user authorization
- Limited to defensive actions

---

## Contract Deployment Strategy

### Phase 1 (MVP) — Single Core Contract

For the MVP, a single `arbellar-vault` contract contains all modules:

```
arbellar-vault
├── vault module
├── execution module
├── fees module
├── treasury module
├── config module
└── emergency module
```

**Rationale:**
- Atomic operations across all modules
- Simplified security auditing
- Lower deployment complexity
- Reduced cross-contract call overhead
- Easier testing and validation

### Future Phases — Potential Contract Separation

If future requirements justify separation:

```
arbellar-vault       — Core vault and accounting
arbellar-execution   — Execution logic (if complexity warrants)
arbellar-treasury    — Treasury management (if governance requires isolation)
arbellar-flash-loan  — Flash loan pools (Phase 4, isolated liquidity)
arbellar-governance  — DAO voting and proposals (Phase 4)
```

**Decision Criteria:**
- Security boundary requirements
- Independent upgrade needs
- Governance control delegation
- Flash loan liquidity isolation
- Contract size limits

---

## Development Guidelines

### Creating a New Contract Module

1. Create directory: `contracts/<module-name>/`
2. Add `Cargo.toml` with Soroban dependencies
3. Create `src/lib.rs` with contract entry points
4. Define clear authorization boundaries
5. Implement input validation
6. Document security considerations
7. Write comprehensive tests in `tests/`
8. Update this README with module documentation

### Contract Standards

- Use Soroban SDK 22.0.0+
- Follow Rust 2021 edition conventions
- Implement explicit authorization checks
- Validate all inputs
- Use safe arithmetic (avoid overflow)
- Document public functions
- Handle errors explicitly
- Emit events for state changes

### Security Checklist

- [ ] Authorization validated for all state-changing operations
- [ ] User funds cannot be withdrawn without user approval
- [ ] Principal protection enforced
- [ ] Fee calculations cannot be manipulated
- [ ] Integer overflow/underflow handled
- [ ] Reentrancy considerations addressed (where applicable)
- [ ] Emergency controls cannot extract user funds
- [ ] Treasury destinations validated
- [ ] Input validation comprehensive
- [ ] State transitions deterministic

---

## Testing Requirements

Each contract module must include:

1. **Unit Tests** — Individual function testing
2. **Integration Tests** — Cross-module interaction testing
3. **Security Tests** — Adversarial scenario testing
4. **Invariant Tests** — Property-based validation

See [`../tests/README.md`](../tests/README.md) for testing guidelines.

---

## Contract Interface Standards

### Authorization Pattern

```rust
// Example authorization pattern (conceptual)
pub fn withdraw(env: Env, user: Address, amount: i128) -> Result<(), Error> {
    user.require_auth();
    
    // Validate ownership
    let vault = get_vault(&env, &user)?;
    require!(vault.owner == user, Error::Unauthorized);
    
    // Validate balance
    require!(vault.balance >= amount, Error::InsufficientBalance);
    
    // Execute withdrawal
    // ...
}
```

### Error Handling Pattern

```rust
// Example error enum (conceptual)
#[derive(Copy, Clone, Debug, Eq, PartialEq)]
#[repr(u32)]
pub enum Error {
    Unauthorized = 1,
    InvalidAsset = 2,
    InvalidAmount = 3,
    InsufficientBalance = 4,
    ExecutionFailed = 5,
    ProtocolPaused = 6,
    InvalidConfiguration = 7,
}
```

### Event Emission Pattern

```rust
// Example event emission (conceptual)
pub fn deposit(env: Env, user: Address, asset: Address, amount: i128) -> Result<(), Error> {
    // ... deposit logic ...
    
    // Emit event
    env.events().publish(
        (symbol_short!("DEPOSIT"), user.clone()),
        (asset, amount)
    );
    
    Ok(())
}
```

---

## Future Contract Additions

### Phase 4 — Flash Loan Contract

**Purpose:** Provide protocol-owned liquidity for flash loans

**Operations:**
- `provide_liquidity()` — Liquidity providers add funds
- `flash_loan()` — Borrow funds within single transaction
- `repay_flash_loan()` — Repay with 0.09% fee
- `withdraw_liquidity()` — LP withdrawals

**Integration:** Execution module can use flash loans for arbitrage

### Phase 4 — Governance Contract

**Purpose:** DAO voting and protocol governance

**Operations:**
- `create_proposal()` — Submit governance proposal
- `vote()` — Cast vote on proposal
- `execute_proposal()` — Execute approved proposal
- `delegate_votes()` — Delegate voting power

**Controlled Parameters:**
- Fee percentages (10-20% bounds)
- Risk parameters
- Treasury management
- Emergency admin replacement

---

## External Integration Points

### Stellar Asset Contracts

Arbellar interacts with Stellar Asset Contract (SAC) interfaces for:
- USDC transfers
- XLM transfers
- Future multi-asset support (AQUA, BTC, ETH, EURC)

### SDEX Integration

**Responsibility Boundary:**
- **Backend:** Reads SDEX orderbook data
- **Backend:** Discovers arbitrage opportunities
- **Contract:** Executes trade operations via Stellar transaction

### Soroswap Integration

**Responsibility Boundary:**
- **Backend:** Queries Soroswap routing/liquidity data
- **Backend:** Calculates optimal routes
- **Contract:** Executes swap operations via Soroswap router

---

## Security Audit Preparation

Before mainnet deployment, contracts must undergo:

1. **Internal Security Review**
   - Code review by Arbellar security team
   - Threat model validation
   - Invariant testing

2. **External Security Audit**
   - Third-party smart contract audit firm
   - Comprehensive vulnerability assessment
   - Formal verification (if applicable)

3. **Public Bug Bounty**
   - Testnet bug bounty program
   - Incentivized security research
   - Responsible disclosure process

---

## Contract Upgrade Strategy

**Phase 1 Decision:** TBD based on security requirements

**Options:**

1. **Immutable Contracts**
   - No upgrade capability
   - Highest security guarantee
   - Requires new contract deployment for changes

2. **Admin-Upgradeable (Initial Period)**
   - Limited upgrade window
   - Admin-controlled (emergency only)
   - Time-locked upgrade process
   - Transitions to immutable or governance-controlled

3. **Governance-Upgradeable (Phase 4)**
   - DAO-controlled upgrades
   - Multi-signature approval
   - Time-locked execution
   - Emergency pause capability

**Recommendation:** Start with immutable or limited admin-upgradeable for MVP, transition to governance control in Phase 4.

---

## Contract Size Optimization

Soroban contracts have size limits. To optimize:

- Remove unused dependencies
- Use `opt-level = "z"` in release profile
- Enable LTO (Link-Time Optimization)
- Use `wasm-opt` for additional optimization
- Split large contracts if necessary

Build command:
```bash
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm
```

---

## Additional Resources

- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Soroban SDK Reference](https://docs.rs/soroban-sdk)
- [Stellar Asset Contracts](https://soroban.stellar.org/docs/built-in-contracts/stellar-asset-contract)
- [Soroban Examples](https://github.com/stellar/soroban-examples)

---

**Status:** Phase 1 architectural documentation complete. Contract implementation pending.
