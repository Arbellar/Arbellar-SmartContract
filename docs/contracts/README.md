# Contract Specifications

Detailed technical specifications for Arbellar smart contracts.

## Contract Overview

The Arbellar protocol consists of a modular smart contract architecture designed for secure user-funded arbitrage on Stellar.

## Core Contract: Arbellar Vault

**Phase 1 Architecture:** Single core contract with internal modular responsibilities

### Module Breakdown

1. **Vault Module** — User fund custody and accounting
2. **Execution Module** — Arbitrage execution coordination
3. **Fee Module** — Profit calculation and distribution
4. **Treasury Module** — Platform fee collection
5. **Configuration Module** — Protocol parameters
6. **Emergency Module** — Circuit breaker controls

See [`../../contracts/README.md`](../../contracts/README.md) for detailed module documentation.

## Contract Interfaces

### Public Functions (User-Facing)

```rust
// Vault operations
pub fn create_vault(env: Env, user: Address) -> Result<VaultId, Error>;
pub fn deposit(env: Env, user: Address, asset: Address, amount: i128) -> Result<(), Error>;
pub fn withdraw(env: Env, user: Address, asset: Address, amount: i128) -> Result<(), Error>;
pub fn get_balance(env: Env, user: Address, asset: Address) -> i128;

// Query operations
pub fn get_protocol_config(env: Env) -> ProtocolConfig;
pub fn is_paused(env: Env) -> PauseStatus;
pub fn is_asset_supported(env: Env, asset: Address) -> bool;
```

### Administrative Functions

```rust
// Configuration
pub fn register_asset(env: Env, admin: Address, config: AssetConfig) -> Result<(), Error>;
pub fn set_risk_params(env: Env, admin: Address, params: RiskParams) -> Result<(), Error>;
pub fn set_fee_config(env: Env, admin: Address, config: FeeConfig) -> Result<(), Error>;

// Emergency controls
pub fn pause_protocol(env: Env, admin: Address) -> Result<(), Error>;
pub fn resume_protocol(env: Env, admin: Address) -> Result<(), Error>;

// Treasury
pub fn withdraw_treasury(env: Env, admin: Address, to: Address, asset: Address, amount: i128) -> Result<(), Error>;
```

### Execution Functions

```rust
// Arbitrage execution (backend coordination)
pub fn execute_arbitrage(env: Env, authority: Address, params: ExecutionParams) -> Result<ExecutionResult, Error>;
```

## Data Structures

### Vault

```rust
pub struct Vault {
    pub owner: Address,
    pub balances: Map<Address, i128>,
    pub status: VaultStatus,
    pub created_at: u64,
}

pub enum VaultStatus {
    Active,
    InExecution,
    Paused,
}
```

### Execution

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

pub struct ExecutionResult {
    pub vault_id: VaultId,
    pub input_amount: i128,
    pub output_amount: i128,
    pub profit: i128,
    pub user_profit: i128,
    pub platform_fee: i128,
}
```

### Configuration

```rust
pub struct ProtocolConfig {
    pub version: u32,
    pub supported_assets: Vec<Address>,
    pub fee_config: FeeConfig,
    pub risk_params: RiskParams,
    pub is_paused: bool,
}

pub struct FeeConfig {
    pub base_fee_percentage: u32,
    pub min_fee_percentage: u32,
    pub max_fee_percentage: u32,
}

pub struct RiskParams {
    pub max_vault_exposure: i128,
    pub max_single_trade: i128,
    pub max_slippage_bps: u32,
    pub execution_timeout: u64,
}
```

## Error Codes

```rust
pub enum Error {
    // Authorization errors (1-10)
    Unauthorized = 1,
    
    // Vault errors (11-20)
    VaultNotFound = 11,
    VaultInExecution = 12,
    VaultPaused = 13,
    InsufficientBalance = 14,
    
    // Asset errors (21-30)
    InvalidAsset = 21,
    AssetNotSupported = 22,
    InvalidAmount = 23,
    
    // Execution errors (31-40)
    ExecutionFailed = 31,
    DeadlineExceeded = 32,
    SlippageExceeded = 33,
    UnprofitableExecution = 34,
    InvalidRoute = 35,
    
    // Protocol errors (41-50)
    ProtocolPaused = 41,
    InvalidConfiguration = 42,
    
    // Accounting errors (51-60)
    AccountingError = 51,
    InvariantViolation = 52,
}
```

## Events

```rust
// Vault events
event VaultCreated(user: Address, vault_id: VaultId, timestamp: u64);
event Deposit(user: Address, asset: Address, amount: i128, new_balance: i128);
event Withdrawal(user: Address, asset: Address, amount: i128, remaining_balance: i128);

// Execution events
event ExecutionStarted(vault_id: VaultId, input_amount: i128, route: ExecutionRoute);
event ExecutionCompleted(vault_id: VaultId, profit: i128, user_profit: i128, platform_fee: i128);
event ExecutionFailed(vault_id: VaultId, reason: Error);

// Fee events
event ProfitDistributed(vault_id: VaultId, total_profit: i128, user_profit: i128, platform_fee: i128);
event FeeCollected(asset: Address, amount: i128, treasury_balance: i128);

// Administrative events
event ProtocolPaused(admin: Address, reason: String, timestamp: u64);
event ProtocolResumed(admin: Address, timestamp: u64);
event AssetRegistered(asset: Address, symbol: String);
event ConfigurationUpdated(parameter: String, updated_by: Address);
```

## Contract Size Optimization

Target WASM sizes:
- Unoptimized: < 500 KB
- Optimized: < 150 KB

Optimization techniques:
- Minimal external dependencies
- Efficient data structures
- LTO (Link-Time Optimization)
- Strip symbols and debug info
- `opt-level = "z"` (optimize for size)

## Gas/Fee Considerations

Stellar uses a fee-per-operation model. Optimize for:
- Minimal storage operations
- Efficient computation
- Batch operations where possible
- Avoid unnecessary external calls

## Upgrade Strategy

**Phase 1:** TBD (likely immutable or admin-upgradeable with time-lock)

**Phase 4:** Governance-controlled upgrades via DAO proposals

---

**Status:** Contract specifications documented. Implementation pending.
