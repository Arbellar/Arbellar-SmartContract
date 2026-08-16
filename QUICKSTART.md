# Quick Start Guide

Get started with Arbellar smart contract development.

## Prerequisites

### 1. Install Rust

```bash
# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version  # Should show 1.74.0 or higher
cargo --version
```

### 2. Install Stellar CLI

```bash
cargo install --locked stellar-cli

# Verify installation
stellar --version
```

### 3. Add WASM Target

```bash
rustup target add wasm32-unknown-unknown

# Add required components
rustup component add rustfmt clippy rust-src
```

## Project Setup

### 1. Clone or Navigate to Repository

```bash
cd Arbellar-SmartContract
```

### 2. Verify Structure

```bash
# Should see project structure
tree /F /A  # Windows
# or
ls -R      # Unix/Linux
```

### 3. Check Configuration

```bash
# Verify Cargo.toml exists
cat Cargo.toml

# Verify rust-toolchain.toml exists
cat rust-toolchain.toml
```

## Development Workflow

### 1. Format Code

```bash
cargo fmt
```

### 2. Lint Code

```bash
cargo clippy -- -D warnings
```

### 3. Run Tests

```bash
cargo test
```

### 4. Build Contracts

```bash
# Debug build
cargo build

# Release build for WASM
cargo build --target wasm32-unknown-unknown --release
```

### 5. Optimize WASM

```bash
stellar contract optimize \
  --wasm target/wasm32-unknown-unknown/release/*.wasm
```

## Next Steps

### For Contract Development

1. Read [contracts/README.md](contracts/README.md) for architecture overview
2. Start with vault module: [contracts/vault/README.md](contracts/vault/README.md)
3. Follow security guidelines: [docs/security/README.md](docs/security/README.md)
4. Reference contract specs: [docs/contracts/README.md](docs/contracts/README.md)

### For Testing

1. Read [tests/README.md](tests/README.md) for testing strategy
2. Start with unit tests: [tests/unit/README.md](tests/unit/README.md)
3. Add security tests: [tests/security/README.md](tests/security/README.md)

### For Deployment

1. Read [deployments/README.md](deployments/README.md) for overview
2. Follow testnet guide: [deployments/testnet/README.md](deployments/testnet/README.md)
3. Review security checklist before mainnet

## Common Commands

```bash
# Format and lint
cargo fmt && cargo clippy

# Run all tests
cargo test

# Build for WASM
cargo build --target wasm32-unknown-unknown --release

# Optimize WASM
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm

# Deploy to testnet (when ready)
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/arbellar_vault.optimized.wasm \
  --source admin \
  --network testnet
```

## Documentation Navigation

Start with these key documents:

1. **[README.md](README.md)** — Project overview and features
2. **[PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)** — Repository organization
3. **[SETUP_COMPLETE.md](SETUP_COMPLETE.md)** — What has been created
4. **[contracts/README.md](contracts/README.md)** — Contract architecture
5. **[docs/roadmap/README.md](docs/roadmap/README.md)** — Development roadmap

## Getting Help

- Review documentation in `docs/` directory
- Check contract module README files
- Review testing documentation
- See integration guides for backend/frontend

## Important Reminders

⚠️ **This repository contains:**
- Architecture and documentation ✅
- Project structure and scaffolding ✅

⚠️ **This repository does NOT contain:**
- Production contract implementations ❌
- Deployed contracts ❌
- Private keys or credentials ❌

**Implementation is the next step after reviewing this architectural foundation.**

---

Ready to build secure, auditable smart contracts for Stellar Soroban! 🚀
