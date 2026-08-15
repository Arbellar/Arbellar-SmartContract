# Integration Guide

Guide for integrating with Arbellar smart contracts from backend and frontend applications.

## Integration Overview

```
Frontend (Next.js)          Backend (Node.js)          Smart Contract (Soroban)
      │                           │                            │
      │─── Wallet Connection ────│                            │
      │                           │                            │
      │─── Transaction Signing ──┼──────── Submit Tx ────────▶│
      │                           │                            │
      │◀──── Query Balance ──────┼──────── Read State ────────│
      │                           │                            │
      │                           │─── Discover Opportunity ───│
      │                           │                            │
      │                           │─── Execute Request ───────▶│
      │                           │                            │
      │◀──── Result Display ─────┼◀──── Execution Result ─────│
```

## Backend Integration

### Prerequisites

```bash
npm install @stellar/stellar-sdk
npm install soroban-client
```

### Contract Initialization

```typescript
import { SorobanRpc, Contract, Networks } from '@stellar/stellar-sdk';

const contractId = 'CBXXX...'; // Arbellar Vault contract
const rpcUrl = 'https://soroban-testnet.stellar.org';

const server = new SorobanRpc.Server(rpcUrl);
const contract = new Contract(contractId);
```

### Reading Contract State

```typescript
// Get protocol configuration
async function getProtocolConfig() {
  const result = await server.getContractData(
    contractId,
    SorobanRpc.xdr.SCVal.scvSymbol('protocol_config')
  );
  
  return parseContractData(result);
}

// Get user vault balance
async function getVaultBalance(userAddress: string, assetAddress: string) {
  const operation = contract.call(
    'get_balance',
    userAddress,
    assetAddress
  );
  
  const tx = buildTransaction(operation);
  const simulated = await server.simulateTransaction(tx);
  
  return parseBalance(simulated.result);
}

// Check if asset is supported
async function isAssetSupported(assetAddress: string): Promise<boolean> {
  const operation = contract.call('is_asset_supported', assetAddress);
  const tx = buildTransaction(operation);
  const simulated = await server.simulateTransaction(tx);
  
  return parseBoolean(simulated.result);
}
```

### Execution Request

```typescript
interface ExecutionParams {
  vaultId: string;
  inputAsset: string;
  outputAsset: string;
  inputAmount: bigint;
  minOutputAmount: bigint;
  route: ExecutionRoute;
  deadline: number;
}

async function requestExecution(
  executionAuthority: Keypair,
  params: ExecutionParams
) {
  // Build execution operation
  const operation = contract.call(
    'execute_arbitrage',
    executionAuthority.publicKey(),
    {
      vault_id: params.vaultId,
      input_asset: params.inputAsset,
      output_asset: params.outputAsset,
      input_amount: params.inputAmount,
      min_output_amount: params.minOutputAmount,
      route: params.route,
      deadline: params.deadline
    }
  );
  
  // Build transaction
  const tx = new TransactionBuilder(await server.getAccount(executionAuthority.publicKey()), {
    fee: BASE_FEE,
    networkPassphrase: Networks.TESTNET
  })
    .addOperation(operation)
    .setTimeout(30)
    .build();
  
  // Sign transaction
  tx.sign(executionAuthority);
  
  // Submit to network
  const response = await server.sendTransaction(tx);
  
  // Wait for confirmation
  const txResult = await pollTransactionStatus(response.hash);
  
  return parseExecutionResult(txResult);
}
```

### Event Monitoring

```typescript
// Monitor contract events
async function monitorExecutionEvents(
  fromLedger: number,
  callback: (event: ExecutionEvent) => void
) {
  const events = await server.getEvents({
    startLedger: fromLedger,
    filters: [
      {
        type: 'contract',
        contractIds: [contractId],
        topics: [['ExecutionCompleted', 'ExecutionFailed']]
      }
    ]
  });
  
  for (const event of events.events) {
    const parsed = parseExecutionEvent(event);
    callback(parsed);
  }
}
```

## Frontend Integration

### Prerequisites

```bash
npm install @stellar/freighter-api
npm install @stellar/stellar-sdk
npm install soroban-client
```

### Wallet Connection

```typescript
import { isConnected, getPublicKey, signTransaction } from '@stellar/freighter-api';

// Check wallet connection
async function connectWallet(): Promise<string | null> {
  if (await isConnected()) {
    const publicKey = await getPublicKey();
    return publicKey;
  }
  
  // Prompt user to install/connect Freighter
  return null;
}
```

### User Operations

```typescript
// Create vault
async function createVault(userPublicKey: string) {
  const operation = contract.call('create_vault', userPublicKey);
  
  const tx = buildTransaction(operation, userPublicKey);
  
  // Sign with user's wallet
  const signedTx = await signTransaction(tx.toXDR(), {
    networkPassphrase: Networks.TESTNET
  });
  
  // Submit transaction
  const response = await server.sendTransaction(signedTx);
  return pollTransactionStatus(response.hash);
}

// Deposit funds
async function deposit(
  userPublicKey: string,
  assetAddress: string,
  amount: bigint
) {
  const operation = contract.call(
    'deposit',
    userPublicKey,
    assetAddress,
    amount
  );
  
  const tx = buildTransaction(operation, userPublicKey);
  const signedTx = await signTransaction(tx.toXDR(), {
    networkPassphrase: Networks.TESTNET
  });
  
  const response = await server.sendTransaction(signedTx);
  return pollTransactionStatus(response.hash);
}

// Withdraw funds
async function withdraw(
  userPublicKey: string,
  assetAddress: string,
  amount: bigint
) {
  const operation = contract.call(
    'withdraw',
    userPublicKey,
    assetAddress,
    amount
  );
  
  const tx = buildTransaction(operation, userPublicKey);
  const signedTx = await signTransaction(tx.toXDR(), {
    networkPassphrase: Networks.TESTNET
  });
  
  const response = await server.sendTransaction(signedTx);
  return pollTransactionStatus(response.hash);
}
```

### Real-Time Balance Updates

```typescript
// Poll for balance updates
async function watchVaultBalance(
  userPublicKey: string,
  assetAddress: string,
  onUpdate: (balance: bigint) => void
) {
  setInterval(async () => {
    const balance = await getVaultBalance(userPublicKey, assetAddress);
    onUpdate(balance);
  }, 5000); // Poll every 5 seconds
}
```

## React Hook Example

```typescript
import { useState, useEffect } from 'react';

export function useArbellarVault(userPublicKey: string | null) {
  const [vaultBalance, setVaultBalance] = useState<bigint>(0n);
  const [isLoading, setIsLoading] = useState(false);
  
  useEffect(() => {
    if (!userPublicKey) return;
    
    const fetchBalance = async () => {
      const balance = await getVaultBalance(
        userPublicKey,
        USDC_ASSET_ADDRESS
      );
      setVaultBalance(balance);
    };
    
    fetchBalance();
    const interval = setInterval(fetchBalance, 5000);
    
    return () => clearInterval(interval);
  }, [userPublicKey]);
  
  const deposit = async (amount: bigint) => {
    setIsLoading(true);
    try {
      await deposit(userPublicKey!, USDC_ASSET_ADDRESS, amount);
      // Refresh balance
      const newBalance = await getVaultBalance(userPublicKey!, USDC_ASSET_ADDRESS);
      setVaultBalance(newBalance);
    } finally {
      setIsLoading(false);
    }
  };
  
  const withdraw = async (amount: bigint) => {
    setIsLoading(true);
    try {
      await withdraw(userPublicKey!, USDC_ASSET_ADDRESS, amount);
      const newBalance = await getVaultBalance(userPublicKey!, USDC_ASSET_ADDRESS);
      setVaultBalance(newBalance);
    } finally {
      setIsLoading(false);
    }
  };
  
  return { vaultBalance, deposit, withdraw, isLoading };
}
```

## Error Handling

```typescript
interface ContractError {
  code: number;
  message: string;
}

function parseContractError(error: any): ContractError {
  // Parse Soroban error codes
  const errorCode = error.result?.error_code;
  
  const errorMap: Record<number, string> = {
    1: 'Unauthorized',
    11: 'Vault not found',
    14: 'Insufficient balance',
    21: 'Invalid asset',
    41: 'Protocol paused',
    // ... see contract specs for full error codes
  };
  
  return {
    code: errorCode,
    message: errorMap[errorCode] || 'Unknown error'
  };
}
```

## Testing Integration

```typescript
// Integration test example
describe('Arbellar Contract Integration', () => {
  it('should deposit and withdraw successfully', async () => {
    const user = Keypair.random();
    
    // Fund test account
    await fundTestAccount(user.publicKey());
    
    // Create vault
    await createVault(user.publicKey());
    
    // Deposit USDC
    const depositAmount = 1000_000000n; // 1000 USDC
    await deposit(user.publicKey(), USDC_ADDRESS, depositAmount);
    
    // Check balance
    const balance = await getVaultBalance(user.publicKey(), USDC_ADDRESS);
    expect(balance).toBe(depositAmount);
    
    // Withdraw
    await withdraw(user.publicKey(), USDC_ADDRESS, depositAmount);
    
    // Check balance is zero
    const finalBalance = await getVaultBalance(user.publicKey(), USDC_ADDRESS);
    expect(finalBalance).toBe(0n);
  });
});
```

## Best Practices

1. **Error Handling** — Always handle contract errors gracefully
2. **Transaction Simulation** — Simulate before submitting real transactions
3. **Fee Management** — Monitor and adjust transaction fees
4. **Retry Logic** — Implement retry for failed submissions
5. **Event Monitoring** — Use events for real-time updates
6. **User Feedback** — Provide clear transaction status to users
7. **Security** — Never expose private keys in frontend code
8. **Rate Limiting** — Respect network rate limits

## Resources

- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Stellar SDK for JavaScript](https://github.com/stellar/js-stellar-sdk)
- [Freighter Wallet API](https://github.com/stellar/freighter)

---

**Status:** Integration guide documented. Actual integration pending contract deployment.
