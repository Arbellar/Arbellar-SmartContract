# CI/CD Documentation

Continuous Integration and Deployment configuration for Arbellar smart contracts.

## CI Pipeline

Located in `.github/workflows/ci.yml`

### Checks Performed

1. **Formatting** — `cargo fmt --check`
2. **Linting** — `cargo clippy`
3. **Testing** — `cargo test`
4. **Building** — `cargo build`
5. **Security Audit** — `cargo audit`

### Trigger Conditions

- Push to `main` or `develop` branches
- Pull requests to `main` or `develop`

## Build Pipeline

Located in `.github/workflows/build.yml`

### Artifacts Generated

1. **WASM Contracts** — Compiled contract binaries
2. **Optimized WASM** — Size-optimized contracts
3. **Checksums** — SHA-256 integrity hashes

### Trigger Conditions

- Version tags (`v*`)
- Manual workflow dispatch

## Quality Standards

All CI checks must pass before merging:
- ✅ Code properly formatted
- ✅ No Clippy warnings
- ✅ All tests passing
- ✅ Contracts build successfully
- ✅ No known security vulnerabilities

---

**Status:** CI/CD configuration complete.
