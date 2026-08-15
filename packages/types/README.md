# Shared Types Package

Shared type definitions and data structures used across Arbellar smart contracts.

## Purpose

This package provides:
- Common data structures
- Shared enums and constants
- Type aliases
- Serialization utilities
- Cross-contract type compatibility

## Usage

```toml
[dependencies]
arbellar-types = { path = "../../packages/types" }
```

## Type Categories

### Core Types

```rust
pub type VaultId = u64;
pub type AssetId = Address;
pub type Timestamp = u64;
```

### Configuration Types

```rust
pub struct ProtocolConfig {
    pub version: u32,
    pub admin: Address,
    pub treasury: Address,
    pub fee_config: FeeConfig,
    pub risk_params: RiskParams,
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

### Execution Types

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
}

pub struct ExecutionResult {
    pub success: bool,
    pub output_amount: i128,
    pub profit: i128,
}
```

### Vault Types

```rust
pub struct Vault {
    pub owner: Address,
    pub balances: Map<Address, i128>,
    pub status: VaultStatus,
    pub created_at: u64,
}

pub enum VaultStatus {
    Active = 0,
    InExecution = 1,
    Paused = 2,
}
```

## Error Types

```rust
#[derive(Copy, Clone, Debug, Eq, PartialEq)]
#[repr(u32)]
pub enum Error {
    Unauthorized = 1,
    VaultNotFound = 11,
    InvalidAsset = 21,
    ExecutionFailed = 31,
    ProtocolPaused = 41,
    AccountingError = 51,
}
```

## Constants

```rust
pub const VERSION: u32 = 1_00_00; // 1.0.0
pub const BASIS_POINTS: u32 = 10000;
pub const DEFAULT_FEE_PERCENTAGE: u32 = 20;
pub const MIN_FEE_PERCENTAGE: u32 = 10;
pub const MAX_FEE_PERCENTAGE: u32 = 20;
```

---

**Status:** Type package structure defined. Implementation pending.
