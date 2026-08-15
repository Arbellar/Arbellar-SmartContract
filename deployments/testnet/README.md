# Testnet Deployment Guide

Deployment procedures and configuration for Stellar Testnet.

## Purpose

Testnet deployment is for:
- Contract functionality validation
- Integration testing with frontend/backend
- Security validation
- Public beta testing
- Performance testing
- Bug identification before mainnet

## Testnet Configuration

**Network:** Stellar Testnet  
**Network Passphrase:** `Test SDF Network ; September 2015`  
**Horizon URL:** `https://horizon-testnet.stellar.org`  
**Friendbot:** `https://friendbot.stellar.org` (for funding test accounts)

## Pre-Deployment

### 1. Create Test Accounts

```bash
# Generate admin keypair
stellar keys generate admin --network testnet

# Generate treasury keypair
stellar keys generate treasury --network testnet

# Fund accounts with Friendbot
curl "https://friendbot.stellar.org?addr=<ADMIN_PUBLIC_KEY>"
curl "https://friendbot.stellar.org?addr=<TREASURY_PUBLIC_KEY>"
```

### 2. Prepare Test Assets

Ensure USDC and XLM testnet asset contracts are available:
- USDC: Stellar Asset Contract on testnet
- XLM: Native Stellar asset

### 3. Build Optimized Contracts

```bash
cargo build --target wasm32-unknown-unknown --release
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm
```

## Deployment Steps

### 1. Deploy Contract

```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.optimized.wasm \
  --source admin \
  --network testnet
```

Save the returned contract ID.

### 2. Initialize Contract

```bash
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source admin \
  --network testnet \
  -- initialize \
  --admin <ADMIN_PUBLIC_KEY> \
  --treasury <TREASURY_PUBLIC_KEY> \
  --usdc_asset <USDC_CONTRACT_ID> \
  --xlm_asset <XLM_CONTRACT_ID>
```

### 3. Configure Protocol Parameters

```bash
# Set risk parameters
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source admin \
  --network testnet \
  -- set_risk_params \
  --max_vault_exposure 10000000000 \
  --max_single_trade 1000000000 \
  --max_slippage_bps 100 \
  --execution_timeout 300
```

### 4. Register Supported Assets

```bash
# Register USDC
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source admin \
  --network testnet \
  -- register_asset \
  --asset <USDC_CONTRACT_ID> \
  --symbol "USDC" \
  --max_trade_amount 10000000000 \
  --min_trade_amount 1000000

# Register XLM
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source admin \
  --network testnet \
  -- register_asset \
  --asset <XLM_CONTRACT_ID> \
  --symbol "XLM" \
  --max_trade_amount 10000000000 \
  --min_trade_amount 1000000
```

## Verification

### Test Deployment

```bash
# 1. Query protocol config
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network testnet \
  -- get_protocol_config

# 2. Create test vault
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source test_user \
  --network testnet \
  -- create_vault

# 3. Test deposit (requires USDC balance)
stellar contract invoke \
  --id <CONTRACT_ID> \
  --source test_user \
  --network testnet \
  -- deposit \
  --asset <USDC_CONTRACT_ID> \
  --amount 1000000

# 4. Query vault balance
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network testnet \
  -- get_balance \
  --user <TEST_USER_PUBLIC_KEY> \
  --asset <USDC_CONTRACT_ID>
```

## Integration Testing

### With Backend

1. Configure backend with testnet contract address
2. Test opportunity discovery and execution requests
3. Validate execution authorization
4. Test profit distribution

### With Frontend

1. Configure frontend with testnet contract address
2. Test wallet connection
3. Test deposit/withdrawal UI
4. Test vault balance display

## Monitoring

### Contract Activity

```bash
# Monitor contract transactions
stellar contract events \
  --id <CONTRACT_ID> \
  --network testnet \
  --start-ledger <LEDGER>
```

### Balance Tracking

```bash
# Check contract balance
stellar contract invoke \
  --id <CONTRACT_ID> \
  --network testnet \
  -- get_treasury_balance \
  --asset <USDC_CONTRACT_ID>
```

## Test User Onboarding

### For Beta Testers

1. **Get Testnet Account**
   - Use existing testnet account or generate new one
   - Fund with Friendbot

2. **Acquire Test USDC**
   - Use testnet USDC faucet or swap XLM for USDC

3. **Connect to Arbellar Testnet Frontend**
   - Use testnet.arbellar.io (placeholder)
   - Connect Stellar wallet (Freighter, Albedo, etc.)

4. **Create Vault and Deposit**
   - Create vault via UI
   - Deposit test USDC

5. **Monitor Arbitrage Execution**
   - Backend discovers opportunities
   - Watch executions and profit accumulation

6. **Withdraw Funds**
   - Test withdrawal functionality
   - Verify balance updates

## Known Testnet Limitations

- Testnet can be reset (data loss possible)
- Lower liquidity than mainnet
- Testnet tokens have no real value
- Network may experience downtime
- Rate limits may apply

## Troubleshooting

### Transaction Failures

```bash
# Check transaction status
stellar transaction info <TX_HASH> --network testnet
```

### Insufficient Balance

```bash
# Fund account with Friendbot
curl "https://friendbot.stellar.org?addr=<PUBLIC_KEY>"
```

### Contract Not Found

Verify contract ID is correct and deployment succeeded.

## Recording Deployment

Document deployment in `deployments/testnet/addresses.json`:

```json
{
  "network": "testnet",
  "deployed_at": "2026-XX-XX",
  "contracts": {
    "arbellar_vault": {
      "address": "CBXXX...",
      "version": "1.0.0",
      "wasm_hash": "abc123..."
    }
  },
  "admin": "GAXXX...",
  "treasury": "GBXXX...",
  "supported_assets": {
    "USDC": "CCXXX...",
    "XLM": "native"
  }
}
```

## Testnet Maintenance

### Contract Updates

For testing contract updates:

1. Build new version
2. Deploy new contract instance
3. Migrate test data if needed
4. Update frontend/backend configuration
5. Notify beta testers

### Reset Procedure

If testnet reset or complete redeployment needed:

1. Back up deployment records
2. Follow deployment steps again
3. Update all integration points
4. Notify users of reset

---

**Status:** Testnet deployment procedures documented. Actual deployment pending contract implementation and testing.

**⚠️ Note:** Testnet contracts should be thoroughly tested before proceeding to mainnet deployment.
