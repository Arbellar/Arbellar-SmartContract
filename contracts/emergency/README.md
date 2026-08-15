# Emergency Module

**Phase:** MVP (Phase 1)  
**Status:** 📋 Architectural Documentation

## Overview

The Emergency module provides circuit breaker functionality to pause protocol operations during security incidents while preserving user ability to withdraw funds.

## Core Principle

**Emergency controls cannot be used to confiscate user funds.**

The emergency module is designed for defensive actions only:
- Pause new deposits
- Pause arbitrage execution
- Allow user withdrawals
- Prevent further exposure during incidents

It CANNOT:
- Arbitrarily take user principal
- Redirect treasury funds to unauthorized addresses
- Bypass user authorization for withdrawals
- Freeze user funds permanently

## Responsibilities

✅ **Protocol Pause** — Halt new deposits and executions  
✅ **Selective Operation Control** — Pause specific features independently  
✅ **Emergency Withdrawal** — Ensure users can withdraw during pause  
✅ **Administrative Actions** — Limited defensive emergency actions  
✅ **Incident Response** — Coordinate emergency protocol responses

## Key Operations (Conceptual)

### `pause_protocol() -> Result<()>`

Pauses all protocol operations except user withdrawals.

**Authorization:** Emergency admin

**Effects:**
- New deposits blocked
- New arbitrage executions blocked
- User withdrawals still allowed
- In-progress executions complete atomically

**Events:** `ProtocolPaused(admin, timestamp, reason)`

---

### `resume_protocol() -> Result<()>`

Resumes normal protocol operations.

**Authorization:** Emergency admin

**Validations:**
- Incident resolved
- Security review completed
- Safe to resume

**Events:** `ProtocolResumed(admin, timestamp)`

---

### `pause_deposits() -> Result<()>`

Pauses only deposit operations.

**Use Case:** Prevent further exposure while allowing existing operations to complete

---

### `pause_executions() -> Result<()>`

Pauses only arbitrage executions.

**Use Case:** Stop execution if backend compromised or market anomaly detected

---

### `emergency_withdraw(user: Address, asset: Address, amount: i128) -> Result<()>`

Allows users to withdraw funds even during protocol pause.

**Authorization:** User signature (vault owner)

**Constraint:** Cannot be blocked by emergency admin

**Purpose:** Ensure users maintain fund access during incidents

---

### `is_paused() -> PauseStatus`

Returns current protocol pause status.

```rust
pub struct PauseStatus {
    pub deposits_paused: bool,
    pub executions_paused: bool,
    pub fully_paused: bool,
    pub paused_since: Option<u64>,
    pub reason: Option<String>,
}
```

---

## Authorization Model

| Operation | Required Authorization |
|-----------|----------------------|
| `pause_protocol()` | Emergency admin only |
| `resume_protocol()` | Emergency admin + security review |
| `pause_deposits()` | Emergency admin |
| `pause_executions()` | Emergency admin |
| `emergency_withdraw()` | User (vault owner) — Cannot be blocked |
| `is_paused()` | Public (read-only) |

## Emergency Admin Role

### Phase 1 (MVP)
- Designated admin address (multi-sig recommended)
- Limited to defensive actions
- Cannot confiscate user funds
- Transparent emergency actions

### Phase 4 (Governance)
- Emergency admin role controlled by governance
- Time-locked admin replacement
- DAO oversight of emergency actions
- Community accountability

## Security Considerations

### Threat: Admin Abuse

**Attack:** Emergency admin uses pause to harm users

**Defense:**
- User withdrawals cannot be paused
- Pause actions are temporary (protocol should resume)
- Events emitted for transparency
- Phase 4: Governance can replace abusive admin

---

### Threat: Permanent Freeze

**Attack:** Protocol paused indefinitely

**Defense:**
- Withdrawals remain active during pause
- Users can exit with their funds
- Governance can replace admin (Phase 4)
- Community pressure for resolution

---

### Threat: Unauthorized Pause

**Attack:** Non-admin triggers protocol pause

**Defense:**
- Strict authorization checks
- Only emergency admin can pause
- All pause actions logged with events

---

## Invariants

1. **Withdrawal Invariant** — Users can always withdraw their funds (even during pause)
2. **Authorization Invariant** — Only emergency admin can pause/resume
3. **Principal Protection Invariant** — Emergency actions cannot confiscate user principal
4. **Transparency Invariant** — All emergency actions emit events

## Emergency Response Scenarios

### Scenario 1: Smart Contract Vulnerability Discovered

```
1. Security team identifies critical vulnerability
2. Emergency admin triggers pause_executions()
3. Users can still withdraw funds (no new deposits accepted)
4. Team deploys fix or migrates to new contract
5. Security audit validates fix
6. Emergency admin resumes protocol
```

### Scenario 2: Backend Compromise

```
1. Backend shows signs of compromise
2. Emergency admin triggers pause_executions()
3. Prevents malicious execution requests
4. Users can withdraw funds safely
5. Backend secured and validated
6. Protocol resumed with enhanced monitoring
```

### Scenario 3: Market Anomaly

```
1. Unusual market conditions detected (e.g., oracle manipulation)
2. Emergency admin pauses executions
3. Prevents losses from manipulated prices
4. Market conditions stabilize
5. Additional safeguards implemented if needed
6. Protocol resumed
```

### Scenario 4: Liquidity Pool Exploit (Phase 4)

```
1. Flash loan pool exploit detected
2. Emergency admin pauses flash loan operations
3. User vaults unaffected
4. Pool secured or deprecated
5. User funds protected throughout
```

## Events (Conceptual)

```rust
event ProtocolPaused {
    admin: Address,
    timestamp: u64,
    reason: String,
}

event ProtocolResumed {
    admin: Address,
    timestamp: u64,
}

event DepositsPaused {
    admin: Address,
    timestamp: u64,
}

event ExecutionsPaused {
    admin: Address,
    timestamp: u64,
}

event EmergencyWithdrawal {
    user: Address,
    asset: Address,
    amount: i128,
    during_pause: bool,
}
```

## Testing Requirements

### Unit Tests
- [ ] Protocol pause functionality
- [ ] Protocol resume functionality
- [ ] Selective pause (deposits/executions)
- [ ] Emergency withdrawal during pause
- [ ] Unauthorized pause attempt blocked

### Integration Tests
- [ ] Deposit blocked during pause
- [ ] Execution blocked during pause
- [ ] Withdrawal allowed during pause
- [ ] In-progress execution completes during pause

### Security Tests
- [ ] Admin abuse prevention
- [ ] Unauthorized admin action blocked
- [ ] User funds accessible during pause
- [ ] Cannot permanently freeze funds

### Scenario Tests
- [ ] Smart contract vulnerability response
- [ ] Backend compromise response
- [ ] Market anomaly response
- [ ] Full protocol recovery flow

## Implementation Notes

**NOT TO BE IMPLEMENTED NOW — ARCHITECTURAL DOCUMENTATION ONLY**

When implementing:
1. Use multi-signature for emergency admin (Phase 1)
2. Ensure withdrawals never blocked
3. Implement granular pause controls
4. Emit detailed events for all emergency actions
5. Test emergency scenarios thoroughly
6. Document incident response procedures
7. Plan Phase 4 governance transition

## Incident Response Procedures

### Detection
- Automated monitoring systems
- Community reports
- Security research disclosures
- Backend anomaly detection

### Assessment
- Severity evaluation
- Impact analysis
- Affected components identification
- User fund risk assessment

### Response
- Appropriate pause action
- User communication
- Incident mitigation
- Security investigation

### Resolution
- Fix deployment/implementation
- Security validation
- Protocol resume
- Post-mortem and improvements

### Communication
- Transparent incident reporting
- User notifications
- Status updates during incident
- Post-incident disclosure

## Phase 4 Governance Integration

### Emergency Admin Replacement

```
Governance Proposal: Replace Emergency Admin
    │
    ├── Rationale for replacement
    ├── New admin address (multi-sig)
    ├── Community voting
    │
    └── If passed:
        └── Time-locked execution
            └── New admin activated
```

### Emergency Action Review

```
Emergency Pause Event
    │
    └─→ Post-Incident Governance Review
        ├── Was pause justified?
        ├── Was response appropriate?
        ├── Improvements needed?
        └── Admin accountability
```

---

**Status:** Architectural foundation complete. Implementation pending.
