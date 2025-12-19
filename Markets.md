# Markets & Economy

## Markets Module

The Markets module provides an on-chain orderbook system with LP liquidity grids, escrow management, and bounded matching operations.

### Core Features

| Feature | Description |
|---------|-------------|
| **Orderbook** | Price-time priority matching with bid/ask sides |
| **LP Grids** | Automated liquidity placement (arithmetic or geometric spacing) |
| **Escrow** | Per-user per-market token locking |
| **OCC** | Optimistic Concurrency Control with version fields |
| **Bounded Ops** | `MAX_LEVELS_PER_SIDE=64`, `MAX_MATCHES_PER_CALL=100` |

### Market Operations

```typescript
import { InMemoryMarketStore } from './markets/store';

const store = new InMemoryMarketStore();

// Create a market
await store.createMarket({
  marketId,
  baseTokenId: makeTokenId('BTC'),
  quoteTokenId: makeTokenId('USDT'),
  tickSize: 100n,           // $1 tick
  lotSize: 100000n,         // 0.001 BTC
  feeBps: 30,               // 0.3% fee
  status: 'active',
  creator: ownerAddress,
  createdAtHeight: 1n,
  version: 1n,
});

// Place an order
await store.createOrder({
  orderId,
  marketId,
  owner: traderAddress,
  side: 'bid',              // 'bid' or 'ask'
  price: 50000_00n,         // $50,000
  size: 100000n,            // 0.001 BTC
  remaining: 100000n,
  status: 'open',
  flags: [],                // 'post_only', 'ioc', 'fok'
  createdAt: 1n,
  version: 1n,
});
```

### Liquidity Provision (LP Grids)

```typescript
// Create LP grid
await store.createGrid({
  gridId,
  marketId,
  owner: mmAddress,
  centerPrice: 50000_00n,
  halfWidth: 5000_00n,      // ±$50 spread
  levelsPerSide: 10,        // 10 bids + 10 asks
  mode: 'arith',            // 'arith' or 'geom'
  totalBaseSize: 1_000_000n,
  sideBias: 'both',         // 'both', 'bid_only', 'ask_only'
  status: 'active',
  orderIds: [],
  createdAt: 1n,
  version: 1n,
});
```

### Escrow Management

```typescript
// Lock tokens for trading
await store.adjustEscrow(marketId, traderAddress, quoteTokenId, 10000_000000n);

// Release tokens
await store.adjustEscrow(marketId, traderAddress, quoteTokenId, -5000_000000n);

// Check escrow balance
const escrow = await store.getEscrow(marketId, traderAddress, quoteTokenId);
console.log(escrow?.lockedAmount); // 5000_000000n
```

## Token Showcase (VaultService)

A reference implementation of a protected service is available in `src/service/demo/vaultService.ts`.

- **`TOK_DEPLOY`**: Allows any user to deploy a new token.
- **`TOK_MINT_PROTECTED`**: A restricted operation that uses the "Closed Box" model to access a treasury key for minting.

## Zk-RPC & Modular Identity

WSTFChain v1.0 introduces a **Zero-Knowledge RPC** architecture designed for privacy and modularity.

### 🌐 Username DNS Resolver
Usernames are no longer just aliases; they are mapped to specific RPC endpoints via the `globalDns` resolver. This allows the network to route transactions to the correct execution environment based on the recipient's "@username".

### 📦 "Closed Box" Execution
Services operate as "Closed Boxes" using the `SecureContext`. Sensitive data (like private keys or API secrets) are protected and only accessible to authorized callers after cryptographic verification.

### 🛡️ Opaque Transaction Relaying
The Validator acts as an **Opaque Relay**. It verifies the sender's signature on a `BasicTx` but does not need to decrypt or understand the `Data` payload. It simply forwards the blob to the target RPC resolved via DNS.
