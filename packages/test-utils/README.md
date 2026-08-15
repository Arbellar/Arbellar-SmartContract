# Test Utilities Package

Shared testing utilities and helper functions for Arbellar smart contract tests.

## Purpose

This package provides:
- Test fixtures and mock data
- Contract deployment helpers
- Transaction builders
- Assertion utilities
- Test account management

## Usage

```toml
[dev-dependencies]
arbellar-test-utils = { path = "../../packages/test-utils" }
```

## Test Helpers

### Account Creation

```rust
pub fn create_test_accounts(env: &Env, count: u32) -> Vec<Address> {
    (0..count)
        .map(|_| Address::generate(env))
        .collect()
}

pub fn fund_test_account(env: &Env, account: &Address, amount: i128) {
    // Fund account with test tokens
}
```

### Contract Deployment

```rust
pub fn deploy_arbellar_vault(env: &Env) -> ContractClient {
    let contract_id = env.register_contract_wasm(None, WASM);
    ContractClient::new(env, &contract_id)
}

pub fn deploy_and_initialize(
    env: &Env,
    admin: &Address,
    treasury: &Address
) -> ContractClient {
    let contract = deploy_arbellar_vault(env);
    contract.initialize(admin, treasury);
    contract
}
```

### Asset Mocks

```rust
pub fn create_mock_usdc(env: &Env) -> Address {
    // Create mock USDC token contract
}

pub fn create_mock_xlm(env: &Env) -> Address {
    // Create mock XLM asset
}
```

### Execution Helpers

```rust
pub fn create_test_execution_params(
    vault_id: VaultId,
    input_amount: i128,
) -> ExecutionParams {
    ExecutionParams {
        vault_id,
        input_asset: mock_usdc(),
        output_asset: mock_xlm(),
        input_amount,
        min_output_amount: input_amount * 101 / 100, // 1% profit
        route: ExecutionRoute::SDEXToSoroswap,
        deadline: current_time() + 300,
    }
}
```

### Assertion Utilities

```rust
pub fn assert_vault_balance(
    env: &Env,
    contract: &ContractClient,
    user: &Address,
    asset: &Address,
    expected: i128
) {
    let actual = contract.get_balance(user, asset);
    assert_eq!(actual, expected, "Vault balance mismatch");
}

pub fn assert_event_emitted<T>(env: &Env, event: &T) {
    // Assert that specific event was emitted
}
```

### Time Utilities

```rust
pub fn advance_time(env: &Env, seconds: u64) {
    env.ledger().set_timestamp(env.ledger().timestamp() + seconds);
}

pub fn current_time(env: &Env) -> u64 {
    env.ledger().timestamp()
}
```

### Snapshot Testing

```rust
pub fn take_balance_snapshot(
    env: &Env,
    contract: &ContractClient,
    accounts: &[Address]
) -> HashMap<Address, i128> {
    // Capture current balances
}

pub fn assert_balance_changes(
    before: &HashMap<Address, i128>,
    after: &HashMap<Address, i128>,
    expected_changes: &HashMap<Address, i128>
) {
    // Assert balances changed as expected
}
```

## Example Test

```rust
use arbellar_test_utils::*;

#[test]
fn test_deposit_and_withdraw() {
    let env = Env::default();
    let admin = Address::generate(&env);
    let treasury = Address::generate(&env);
    let user = Address::generate(&env);
    
    // Deploy contract
    let contract = deploy_and_initialize(&env, &admin, &treasury);
    
    // Create test assets
    let usdc = create_mock_usdc(&env);
    
    // Fund user
    fund_test_account(&env, &user, 1_000_000_000);
    
    // Create vault
    contract.create_vault(&user);
    
    // Deposit
    let deposit_amount = 100_000_000;
    contract.deposit(&user, &usdc, deposit_amount);
    
    // Assert balance
    assert_vault_balance(&env, &contract, &user, &usdc, deposit_amount);
    
    // Withdraw
    contract.withdraw(&user, &usdc, deposit_amount);
    
    // Assert balance is zero
    assert_vault_balance(&env, &contract, &user, &usdc, 0);
}
```

---

**Status:** Test utilities package structure defined. Implementation pending.
