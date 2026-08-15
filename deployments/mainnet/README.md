# Mainnet Deployment Guide

**⚠️ CRITICAL: Mainnet deployment involves real user funds and carries significant responsibility.**

## Prerequisites

Before mainnet deployment, ALL of the following MUST be completed:

### Security Requirements
- [ ] External security audit completed by reputable firm
- [ ] All critical and high-severity findings resolved
- [ ] Medium and low findings addressed or accepted
- [ ] Public audit report published
- [ ] Bug bounty program active on testnet

### Testing Requirements
- [ ] Comprehensive unit test suite (>90% coverage)
- [ ] Integration tests passing
- [ ] Security tests passing
- [ ] E2E tests passing
- [ ] Invariant validation complete
- [ ] Testnet deployed and stable for minimum 30 days
- [ ] Public beta testing completed with no critical issues

### Operational Requirements
- [ ] Admin keys secured with hardware wallets
- [ ] Multi-signature setup configured (minimum 3-of-5)
- [ ] Emergency response procedures documented
- [ ] Monitoring systems operational
- [ ] Incident response team ready
- [ ] Insurance/reserve fund established (if applicable)

### Legal & Compliance
- [ ] Legal review completed
- [ ] Terms of service finalized
- [ ] Privacy policy published
- [ ] Regulatory compliance assessed
- [ ] Geographic restrictions implemented if needed

### Documentation
- [ ] Technical documentation complete
- [ ] User documentation published
- [ ] API documentation for integrators
- [ ] Security best practices guide for users

## Mainnet Configuration

**Network:** Stellar Public Network  
**Network Passphrase:** `Public Global Stellar Network ; September 2015`  
**Horizon URL:** `https://horizon.stellar.org`

## Deployment Timeline

### Phase 1: Limited Launch (Week 1-2)

**Deployment Parameters:**
- Maximum vault deposit: $1,000 per user
- Maximum total protocol TVL: $50,000
- Limited user whitelist
- Enhanced monitoring

**Purpose:** Validate production behavior with limited risk exposure.

### Phase 2: Gradual Rollout (Week 3-8)

**Deployment Parameters:**
- Increase vault limit: $1,000 → $10,000
- Increase protocol TVL: $50,000 → $500,000
- Expand user access gradually
- Continue enhanced monitoring

### Phase 3: Full Launch (Week 9+)

**Deployment Parameters:**
- Remove or significantly increase vault limits
- Scale to target TVL
- Open to general public
- Transition to standard monitoring

## Deployment Steps

### 1. Prepare Production Environment

```bash
# Generate production admin keypairs (use hardware wallet)
# Recommended: Ledger or Trezor with Stellar support

# Generate treasury keypair (multi-sig recommended)
stellar keys generate treasury --network mainnet

# Fund admin account with XLM for transaction fees
# Minimum: 100 XLM for deployment and operations
```

### 2. Multi-Signature Setup

Configure multi-signature admin account (recommended):

```bash
# Add signers to admin account
stellar account add-signer \
  --source admin \
  --signer <SIGNER_2_PUBLIC_KEY> \
  --weight 1 \
  --network mainnet

stellar account add-signer \
  --source admin \
  --signer <SIGNER_3_PUBLIC_KEY> \
  --weight 1 \
  --network mainnet

# Set thresholds (require 3-of-5 signatures for high-security ops)
stellar account set-options \
  --source admin \
  --low-threshold 1 \
  --medium-threshold 3 \
  --high-threshold 3 \
  --network mainnet
```

### 3. Build Production Contracts

```bash
# Clean build
cargo clean

# Build release version
cargo build --target wasm32-unknown-unknown --release

# Optimize for production
stellar contract optimize \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.wasm

# Generate and verify checksums
sha256sum target/wasm32-unknown-unknown/release/arbellar_vault.optimized.wasm
```

### 4. Deploy to Mainnet

```bash
# Deploy contract (requires multi-sig approval)
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.optimized.wasm \
  --source admin \
  --network mainnet

# SAVE CONTRACT ID IMMEDIATELY
CONTRACT_ID=<SAVE_THIS_VALUE>
```

### 5. Initialize Contract

```bash
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- initialize \
  --admin <ADMIN_PUBLIC_KEY> \
  --treasury <TREASURY_PUBLIC_KEY> \
  --usdc_asset <MAINNET_USDC_CONTRACT> \
  --xlm_asset native
```

### 6. Configure Phase 1 Limits

```bash
# Set conservative Phase 1 risk parameters
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- set_risk_params \
  --max_vault_exposure 1000000000 \   # $1,000 per vault
  --max_single_trade 100000000 \      # $100 max trade
  --max_slippage_bps 50 \             # 0.5% max slippage
  --execution_timeout 300
```

### 7. Register Production Assets

```bash
# Register USDC (verify contract address)
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- register_asset \
  --asset <MAINNET_USDC_CONTRACT> \
  --symbol "USDC" \
  --max_trade_amount 1000000000 \
  --min_trade_amount 100000

# Register XLM
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- register_asset \
  --asset native \
  --symbol "XLM" \
  --max_trade_amount 10000000000 \
  --min_trade_amount 1000000
```

## Post-Deployment

### 1. Verification

```bash
# Verify contract state
stellar contract invoke \
  --id $CONTRACT_ID \
  --network mainnet \
  -- get_protocol_config

# Verify asset registry
stellar contract invoke \
  --id $CONTRACT_ID \
  --network mainnet \
  -- is_asset_supported \
  --asset <USDC_CONTRACT>
```

### 2. Documentation

Record deployment in `deployments/mainnet/addresses.json`:

```json
{
  "network": "mainnet",
  "deployed_at": "2026-XX-XX",
  "contracts": {
    "arbellar_vault": {
      "address": "CBXXX...",
      "version": "1.0.0",
      "wasm_hash": "abc123...",
      "audit_report": "https://audits.arbellar.io/report-v1.pdf"
    }
  },
  "admin": "GAXXX...",
  "treasury": "GBXXX...",
  "supported_assets": {
    "USDC": "CCXXX...",
    "XLM": "native"
  },
  "deployment_phase": "phase_1_limited",
  "max_vault_deposit": 1000000000,
  "max_protocol_tvl": 50000000000
}
```

### 3. Integration Configuration

**Backend:**
- Update contract address to mainnet
- Configure mainnet Horizon endpoint
- Enable production monitoring
- Set up alerting

**Frontend:**
- Update contract address to mainnet
- Display mainnet network indicator
- Show Phase 1 deposit limits
- Enable production analytics

### 4. Monitoring Setup

**Real-Time Monitoring:**
- Contract balance tracking
- Transaction monitoring
- Error rate monitoring
- Execution success rate
- Vault creation rate
- Deposit/withdrawal volume

**Alerting Thresholds:**
- Failed transaction rate > 5%
- Execution failure rate > 10%
- Unusual contract balance changes
- Unauthorized admin operations
- Emergency pause triggered

### 5. Communication

**Announcement Channels:**
- Official website
- Twitter/X
- Discord community
- Stellar community forums
- Documentation site

**Key Messages:**
- Phase 1 limited launch details
- Deposit limits and restrictions
- Security audit completion
- Bug bounty program
- Support channels

## Phase Transitions

### Phase 1 → Phase 2 (After 2 weeks)

**Requirements:**
- No critical incidents
- All executions successful
- User feedback positive
- Monitoring stable

**Actions:**
```bash
# Increase limits
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- set_risk_params \
  --max_vault_exposure 10000000000 \  # Increase to $10,000
  --max_single_trade 1000000000       # Increase to $1,000
```

### Phase 2 → Phase 3 (After 8 weeks)

**Requirements:**
- Proven stability
- TVL growing healthily
- No security incidents
- Positive community feedback

**Actions:**
- Remove or significantly increase limits
- Scale infrastructure
- Expand marketing
- Plan Phase 2 feature development

## Emergency Procedures

### Security Incident Response

**Immediate Actions:**
1. Assess severity
2. Trigger emergency pause if needed
3. Notify users immediately
4. Investigate root cause
5. Deploy fix or mitigation
6. Resume operations after validation

**Pause Protocol:**
```bash
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network mainnet \
  -- pause_protocol
```

**Note:** User withdrawals remain available during pause.

### Rollback Procedure

If critical issue discovered post-deployment:

1. Pause protocol immediately
2. Allow all users to withdraw funds
3. Deploy fixed version
4. Conduct additional security review
5. Migrate users to new contract if needed
6. Provide clear communication throughout

## Mainnet Maintenance

### Contract Monitoring

**Daily Checks:**
- Transaction volume and success rate
- Vault creation and deposits
- Execution outcomes
- Error logs
- Balance reconciliation

**Weekly Checks:**
- Security scan
- Dependency updates
- Performance metrics
- User feedback review

### Incident Escalation

**Severity Levels:**

**P0 - Critical (Immediate Response):**
- User funds at risk
- Contract compromise
- Execution consistently failing
- **Response Time:** < 15 minutes

**P1 - High (Urgent Response):**
- Degraded performance
- Partial functionality loss
- Abnormal error rates
- **Response Time:** < 1 hour

**P2 - Medium (Standard Response):**
- Minor functionality issues
- User experience problems
- **Response Time:** < 4 hours

**P3 - Low (Planned Response):**
- Enhancement requests
- Documentation updates
- **Response Time:** < 24 hours

## Governance Transition (Phase 4)

Future transition to decentralized governance:

1. Deploy governance contracts
2. Launch $ARB token
3. Distribute initial governance tokens
4. Enable DAO proposals
5. Gradually transition admin control
6. Multi-sig → Governance
7. Full decentralization

---

**⚠️ CRITICAL REMINDERS:**

1. **Never deploy to mainnet without completed security audit**
2. **Use multi-signature for all admin operations**
3. **Start with conservative limits**
4. **Monitor continuously**
5. **Have emergency response plan ready**
6. **User funds are sacred — protect at all costs**

---

**Status:** Mainnet deployment procedures documented. Deployment pending successful testnet validation and security audit.
