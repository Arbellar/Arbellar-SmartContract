# Configuration Module

**Phase:** MVP (Phase 1), Expansion (Phase 2), Protocol (Phase 4)  
**Status:** 📋 Architectural Documentation

## Overview

The Configuration module manages protocol-level settings including supported assets, risk parameters, fee configuration, and execution constraints.

## Responsibilities

✅ **Asset Registry** — Manage supported asset whitelist  
✅ **Fee Configuration** — Store and manage fee parameters  
✅ **Risk Parameters** — Configure execution limits and constraints  
✅ **Protocol Settings** — General protocol configuration  
✅ **Execution Constraints** — Define valid execution boundaries

## Key Operations (Conceptual)

### `register_asset(asset: Address, config: AssetConfig) -> Result<()>`

Adds a new supported asset to the protocol.

**Authorization:** Admin (Phase 1), Governance (Phase 4)

```rust
pub struct AssetConfig {
    pub asset_address: Address,
    pub symbol: String,
    pub max_trade_amount: i128,
    pub min_trade_amount: i128,
    pub enabled: bool,
}
```

**Phase 1 Assets:** USDC, XLM  
**Phase 2 Assets:** AQUA, BTC, ETH, EURC

---

### `set_risk_params(params: RiskParams) -> Result<()>`

Configures protocol risk parameters.

```rust
pub struct RiskParams {
    pub max_vault_exposure: i128,
    pub max_single_trade: i128,
    pub max_slippage_bps: u32,  // Basis points
    pub execution_timeout: u64,
}
```

---

### `set_fee_config(config: FeeConfig) -> Result<()>`

Updates fee configuration (see Fee Module for details).

---

### `is_asset_supported(asset: Address) -> bool`

Checks if an asset is in the supported registry.

---

### `get_protocol_config() -> ProtocolConfig`

Returns current protocol configuration.

```rust
pub struct ProtocolConfig {
    pub version: u32,
    pub supported_assets: Vec<Address>,
    pub fee_config: FeeConfig,
    pub risk_params: RiskParams,
    pub is_paused: bool,
}
```

---

## Authorization Model

| Operation | Phase 1 | Phase 4 |
|-----------|---------|---------|
| `register_asset()` | Admin only | Governance only |
| `set_risk_params()` | Admin only | Governance only |
| `set_fee_config()` | Admin only | Governance only |
| `is_asset_supported()` | Public | Public |
| `get_protocol_config()` | Public | Public |

## Phase Evolution

### Phase 1 (MVP)
- USDC and XLM support
- Fixed risk parameters
- Admin-controlled configuration

### Phase 2 (Multi-Asset)
- Expanded asset registry
- Dynamic risk parameters per asset
- User-configurable vault settings

### Phase 4 (Governance)
- DAO-controlled configuration
- Community proposals for new assets
- Dynamic fee adjustment based on metrics

## Testing Requirements

- [ ] Asset registration and validation
- [ ] Unsupported asset rejection
- [ ] Risk parameter validation
- [ ] Configuration update authorization
- [ ] Configuration immutability enforcement where appropriate

---

**Status:** Architectural foundation complete. Implementation pending.
