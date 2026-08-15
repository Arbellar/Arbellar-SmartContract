# Security Tests

Adversarial scenario and attack prevention testing.

## Test Scope

- Unauthorized vault access attempts
- Principal theft during execution
- Backend compromise scenarios
- Fee manipulation attempts
- Treasury hijacking prevention
- Reentrancy attack prevention
- Overflow/underflow edge cases
- Emergency admin abuse prevention

## Critical Tests

```rust
#[test]
fn test_failed_execution_protects_principal()
#[test]
fn test_backend_cannot_bypass_constraints()
#[test]
fn test_emergency_admin_cannot_confiscate_funds()
#[test]
fn test_fee_calculation_cannot_be_manipulated()
```

See [`../../docs/security/README.md`](../../docs/security/README.md) for threat model.

---

**Status:** Awaiting implementation.
