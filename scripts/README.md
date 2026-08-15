# Scripts

Deployment, utility, and maintenance scripts for Arbellar smart contracts.

## Script Categories

### Deployment Scripts

- `deploy.sh` — Automated contract deployment
- `initialize.sh` — Contract initialization
- `configure.sh` — Protocol configuration
- `verify.sh` — Deployment verification

### Utility Scripts

- `build.sh` — Build and optimize contracts
- `test.sh` — Run test suites
- `format.sh` — Format code
- `lint.sh` — Run linters

### Maintenance Scripts

- `upgrade.sh` — Contract upgrade procedures (future)
- `backup.sh` — Backup contract state
- `monitor.sh` — Monitor contract health

## Deployment Script Example

### `deploy.sh`

```bash
#!/bin/bash

# Arbellar Smart Contract Deployment Script

set -e

NETWORK=${1:-testnet}
ADMIN_KEY=${2:-admin}

echo "🚀 Deploying Arbellar Vault to $NETWORK..."

# Build optimized WASM
echo "📦 Building contracts..."
cargo build --target wasm32-unknown-unknown --release
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/arbellar_vault.wasm

# Deploy contract
echo "📤 Deploying contract..."
CONTRACT_ID=$(stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.optimized.wasm \
  --source $ADMIN_KEY \
  --network $NETWORK)

echo "✅ Contract deployed: $CONTRACT_ID"

# Save contract ID
echo "{\"contract_id\": \"$CONTRACT_ID\", \"network\": \"$NETWORK\"}" > deployments/$NETWORK/latest.json

echo "🎉 Deployment complete!"
```

### `initialize.sh`

```bash
#!/bin/bash

# Contract Initialization Script

set -e

NETWORK=${1:-testnet}
CONTRACT_ID=${2}
ADMIN_ADDRESS=${3}
TREASURY_ADDRESS=${4}

echo "⚙️  Initializing contract $CONTRACT_ID..."

stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network $NETWORK \
  -- initialize \
  --admin $ADMIN_ADDRESS \
  --treasury $TREASURY_ADDRESS

echo "✅ Contract initialized"
```

### `configure.sh`

```bash
#!/bin/bash

# Protocol Configuration Script

set -e

NETWORK=${1:-testnet}
CONTRACT_ID=${2}

echo "⚙️  Configuring protocol parameters..."

# Register USDC
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network $NETWORK \
  -- register_asset \
  --asset $USDC_ADDRESS \
  --symbol "USDC" \
  --max_trade_amount 10000000000 \
  --min_trade_amount 1000000

# Register XLM
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network $NETWORK \
  -- register_asset \
  --asset native \
  --symbol "XLM" \
  --max_trade_amount 10000000000 \
  --min_trade_amount 1000000

# Set risk parameters
stellar contract invoke \
  --id $CONTRACT_ID \
  --source admin \
  --network $NETWORK \
  -- set_risk_params \
  --max_vault_exposure 10000000000 \
  --max_single_trade 1000000000 \
  --max_slippage_bps 100 \
  --execution_timeout 300

echo "✅ Configuration complete"
```

## Build Script

### `build.sh`

```bash
#!/bin/bash

# Build Script

set -e

echo "🔨 Building Arbellar contracts..."

# Format code
echo "📝 Formatting code..."
cargo fmt

# Lint code
echo "🔍 Running clippy..."
cargo clippy -- -D warnings

# Run tests
echo "🧪 Running tests..."
cargo test

# Build release
echo "📦 Building release..."
cargo build --target wasm32-unknown-unknown --release

# Optimize WASM
echo "⚡ Optimizing WASM..."
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm

# Generate checksums
echo "🔐 Generating checksums..."
cd target/wasm32-unknown-unknown/release
sha256sum *.optimized.wasm > checksums.txt
cd -

echo "✅ Build complete!"
```

## Test Script

### `test.sh`

```bash
#!/bin/bash

# Test Script

set -e

echo "🧪 Running Arbellar test suite..."

# Unit tests
echo "Running unit tests..."
cargo test --package unit-tests

# Integration tests
echo "Running integration tests..."
cargo test --package integration-tests

# Security tests
echo "Running security tests..."
cargo test --package security-tests

# E2E tests
echo "Running e2e tests..."
cargo test --package e2e-tests

echo "✅ All tests passed!"
```

## Monitoring Script

### `monitor.sh`

```bash
#!/bin/bash

# Contract Monitoring Script

NETWORK=${1:-testnet}
CONTRACT_ID=${2}

echo "👀 Monitoring contract $CONTRACT_ID on $NETWORK..."

while true; do
  # Query protocol config
  CONFIG=$(stellar contract invoke \
    --id $CONTRACT_ID \
    --network $NETWORK \
    -- get_protocol_config)
  
  # Query treasury balance
  BALANCE=$(stellar contract invoke \
    --id $CONTRACT_ID \
    --network $NETWORK \
    -- get_treasury_balance \
    --asset $USDC_ADDRESS)
  
  echo "[$(date)] Protocol Status: $CONFIG | Treasury: $BALANCE"
  
  sleep 60
done
```

## Usage

### Deploy to Testnet

```bash
./scripts/deploy.sh testnet admin
./scripts/initialize.sh testnet $CONTRACT_ID $ADMIN_ADDR $TREASURY_ADDR
./scripts/configure.sh testnet $CONTRACT_ID
./scripts/verify.sh testnet $CONTRACT_ID
```

### Build and Test

```bash
./scripts/build.sh
./scripts/test.sh
```

### Monitor Contract

```bash
./scripts/monitor.sh testnet $CONTRACT_ID
```

## Best Practices

1. **Error Handling** — Scripts should exit on error (`set -e`)
2. **Validation** — Validate inputs before proceeding
3. **Logging** — Clear output messages for tracking
4. **Idempotency** — Scripts should be safe to run multiple times
5. **Documentation** — Comment script purpose and parameters

---

**Status:** Script structure documented. Scripts to be implemented alongside contract development.
