# Quality Checks

Automated quality assurance checks for Arbellar contracts.

## Pre-Commit Checks (Local)

```bash
# Format code
cargo fmt

# Lint code
cargo clippy --fix

# Run tests
cargo test

# Check compilation
cargo check
```

## CI Checks

### 1. Formatting Check
```bash
cargo fmt --all -- --check
```
Ensures consistent code formatting across the project.

### 2. Clippy Linting
```bash
cargo clippy --all-targets --all-features -- -D warnings
```
Catches common mistakes and enforces Rust best practices.

### 3. Test Suite
```bash
cargo test --all-features
```
Validates all functionality and catches regressions.

### 4. Security Audit
```bash
cargo audit
```
Identifies known security vulnerabilities in dependencies.

### 5. Build Verification
```bash
cargo build --target wasm32-unknown-unknown --release
```
Ensures contracts compile successfully for deployment.

---

**Status:** Quality checks configured in CI pipeline.
