# Build Documentation

Contract build process and artifact generation.

## Build Process

### Development Build

```bash
# Standard debug build
cargo build

# Release build
cargo build --release

# WASM target build
cargo build --target wasm32-unknown-unknown --release
```

### Optimized Production Build

```bash
# Build contracts
cargo build --target wasm32-unknown-unknown --release

# Optimize WASM size
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/*.wasm

# Generate checksums
cd target/wasm32-unknown-unknown/release
sha256sum *.wasm > checksums.txt
```

## Build Artifacts

### Debug Artifacts
- Located in `target/debug/`
- Contains debug symbols
- Not optimized
- For local development only

### Release Artifacts
- Located in `target/wasm32-unknown-unknown/release/`
- Optimized for size and performance
- Production-ready
- Checksums generated for integrity

## Optimization

### Compiler Optimization

Configured in `Cargo.toml`:
```toml
[profile.release]
opt-level = "z"          # Optimize for size
overflow-checks = true    # Keep overflow checks
debug = 0                # No debug info
strip = "symbols"        # Strip symbols
lto = true               # Link-time optimization
codegen-units = 1        # Single codegen unit
```

### WASM Optimization

Using `stellar contract optimize`:
- Removes unused code
- Optimizes instruction sequences
- Reduces contract size
- Improves deployment costs

## Build Verification

### Check Contract Size

```bash
ls -lh target/wasm32-unknown-unknown/release/*.wasm
```

Typical size targets:
- Unoptimized: 200-500 KB
- Optimized: 50-150 KB (depending on functionality)

### Verify Checksums

```bash
sha256sum -c checksums.txt
```

## Build Reproducibility

To ensure reproducible builds:
1. Use specified Rust version (1.74.0+)
2. Use locked dependency versions (`Cargo.lock`)
3. Build with same toolchain configuration
4. Verify checksums match CI artifacts

## Troubleshooting

### Build Failures

**Error: `wasm32-unknown-unknown` target not installed**
```bash
rustup target add wasm32-unknown-unknown
```

**Error: Stellar CLI not found**
```bash
cargo install --locked stellar-cli
```

**Error: Out of memory during build**
```bash
# Reduce codegen-units temporarily
cargo build --release -- --codegen-units=4
```

---

**Status:** Build process documented. Contracts pending implementation.
