# Deployment Documentation

Contract deployment procedures for testnet and mainnet.

## Deployment Strategy

```
Local Development
    ↓
Testnet Deployment
    ↓
Security Audit
    ↓
Public Testnet Beta
    ↓
Mainnet Deployment
    ↓
Governance Transition (Phase 4)
```

## Pre-Deployment Checklist

### Code Quality
- [ ] All tests passing
- [ ] Code coverage >90%
- [ ] Clippy warnings resolved
- [ ] Code formatted
- [ ] Documentation complete

### Security
- [ ] Security audit completed
- [ ] All critical/high findings resolved
- [ ] Invariant tests passing
- [ ] Threat model validated

### Functionality
- [ ] All Phase 1 features implemented
- [ ] Integration tests passing
- [ ] E2E tests passing
- [ ] Manual testing completed

### Operational Readiness
- [ ] Deployment scripts tested
- [ ] Monitoring configured
- [ ] Incident response plan ready
- [ ] Admin keys secured (multi-sig)

## Deployment Process

### 1. Build Optimized Contracts

```bash
cargo build --target wasm32-unknown-unknown --release
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm
```

### 2. Deploy to Network

```bash
# Deploy contract
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.wasm \
  --source <ADMIN_KEY> \
  --network <testnet|mainnet>

# Initialize contract
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source <ADMIN_KEY> \
  --network <testnet|mainnet> \
  -- initialize \
  --admin <ADMIN_ADDRESS> \
  --treasury <TREASURY_ADDRESS>
```

### 3. Verify Deployment

```bash
# Query contract info
stellar contract info --id <CONTRACT_ID> --network <testnet|mainnet>

# Test basic operations
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network <testnet|mainnet> \
  -- get_protocol_config
```

### 4. Record Deployment

Document in `deployments/<network>/addresses.json`:
```json
{
  "network": "testnet",
  "contracts": {
    "arbellar_vault": {
      "address": "CONTRACT_ADDRESS",
      "deployed_at": "2026-XX-XX",
      "deployer": "ADMIN_ADDRESS",
      "version": "1.0.0",
      "wasm_hash": "SHA256_HASH"
    }
  },
  "admin": "ADMIN_ADDRESS",
  "treasury": "TREASURY_ADDRESS"
}
```

## Post-Deployment

### Monitoring
- Contract balance monitoring
- Transaction monitoring
- Error log monitoring
- Performance metrics

### Announcement
- Documentation update
- Frontend/backend configuration
- Community announcement
- User onboarding materials

## Deployment Environments

See:
- [`testnet/README.md`](testnet/README.md) — Testnet deployment guide
- [`mainnet/README.md`](mainnet/README.md) — Mainnet deployment guide

---

**⚠️ CRITICAL:** Never deploy to mainnet without:
1. Comprehensive security audit
2. Extensive testnet validation
3. Public beta period
4. Community review

---

**Status:** Deployment procedures documented. Deployments pending implementation and audit.
