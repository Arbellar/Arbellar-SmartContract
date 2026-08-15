# Deployment Procedures

Comprehensive deployment guide for Arbellar smart contracts.

## Deployment Overview

See main deployment documentation:
- [`../../deployments/README.md`](../../deployments/README.md) — General deployment strategy
- [`../../deployments/testnet/README.md`](../../deployments/testnet/README.md) — Testnet deployment
- [`../../deployments/mainnet/README.md`](../../deployments/mainnet/README.md) — Mainnet deployment

## Deployment Checklist

### Pre-Deployment

- [ ] All tests passing (unit, integration, security, e2e)
- [ ] Code coverage >90%
- [ ] Security audit completed (for mainnet)
- [ ] Documentation complete
- [ ] Build artifacts verified
- [ ] Deployment scripts tested
- [ ] Admin keys secured
- [ ] Monitoring systems ready

### During Deployment

- [ ] Build optimized WASM
- [ ] Generate and verify checksums
- [ ] Deploy contract to network
- [ ] Initialize contract with correct parameters
- [ ] Configure protocol settings
- [ ] Register supported assets
- [ ] Verify deployment

### Post-Deployment

- [ ] Record contract address
- [ ] Update frontend configuration
- [ ] Update backend configuration
- [ ] Enable monitoring
- [ ] Announce deployment
- [ ] Begin user onboarding

## Deployment Environments

### Local Development

```bash
# Start local Soroban environment
stellar network start local

# Deploy to local network
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.wasm \
  --network local
```

### Testnet

See [`../../deployments/testnet/README.md`](../../deployments/testnet/README.md)

**Purpose:** Testing and validation before mainnet

**Network:** Stellar Testnet

### Mainnet

See [`../../deployments/mainnet/README.md`](../../deployments/mainnet/README.md)

**Purpose:** Production deployment with real user funds

**Network:** Stellar Public Network

**⚠️ Critical:** Requires completed security audit and extensive testing

## Deployment Tools

### Stellar CLI

Primary deployment tool:

```bash
# Install
cargo install --locked stellar-cli

# Deploy contract
stellar contract deploy \
  --wasm <path-to-wasm> \
  --source <admin-keypair> \
  --network <testnet|mainnet>

# Invoke contract
stellar contract invoke \
  --id <contract-id> \
  --source <keypair> \
  --network <network> \
  -- <function-name> <args>
```

### Custom Deployment Scripts

Located in `scripts/` directory (to be created):

- `deploy.sh` — Automated deployment script
- `initialize.sh` — Contract initialization
- `configure.sh` — Protocol configuration
- `verify.sh` — Deployment verification

## Network Configuration

### Testnet

```bash
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"
```

### Mainnet

```bash
stellar network add mainnet \
  --rpc-url https://soroban-mainnet.stellar.org \
  --network-passphrase "Public Global Stellar Network ; September 2015"
```

## Contract Versioning

Version contracts for tracking and upgrades:

```rust
pub const VERSION: u32 = 1_00_00; // Major.Minor.Patch (1.0.0)
```

Deployment records should include:
- Version number
- Git commit hash
- Deployment timestamp
- Deployer address
- WASM hash

## Rollback Strategy

If critical issue discovered post-deployment:

1. **Immediate:** Pause protocol
2. **Assessment:** Evaluate issue severity
3. **User Protection:** Ensure withdrawal capability
4. **Fix:** Develop and test fix
5. **Audit:** Security review of fix
6. **Deploy:** New contract version
7. **Migrate:** User migration if needed
8. **Resume:** Unpause with fixed contract

## Deployment Verification

After deployment, verify:

```bash
# 1. Contract exists
stellar contract info --id <CONTRACT_ID> --network <NETWORK>

# 2. State initialized correctly
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network <NETWORK> \
  -- get_protocol_config

# 3. Assets registered
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network <NETWORK> \
  -- is_asset_supported \
  --asset <USDC_ADDRESS>

# 4. Test basic operations
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source <TEST_USER> \
  --network <NETWORK> \
  -- create_vault
```

## Multi-Environment Management

Maintain separate configurations for each environment:

```
config/
├── local.json
├── testnet.json
└── mainnet.json
```

Each config contains:
- Contract addresses
- Admin addresses
- Treasury addresses
- Asset addresses
- Network RPC URLs
- Network passphrases

---

**Status:** Deployment procedures documented. Actual deployments pending implementation and testing.
