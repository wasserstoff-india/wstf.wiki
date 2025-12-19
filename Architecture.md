# System Architecture

## Core Components

```mermaid
flowchart TB
    subgraph Applications
        A1[Compiler API]
        A2[Identity RPC]
        A3[Explorer / Indexer]
    end

    subgraph Services["Service Layer"]
        S1[Accounts<br/>:7001]
        S2[Validator<br/>:7002]
        S3[Mempool<br/>:7004]
        S4[Builder<br/>:7005]
        S5[Connectors<br/>SDK]
    end

    subgraph Auth["Auth Layer - WSTFAuth"]
        AU[Token: base64url.signature<br/>Claims: sub, aud, iat, exp, jti<br/>Algorithms: Ed25519, secp256k1]
    end

    subgraph Core["Core Engine"]
        C1[Executor<br/>deterministic]
        C2[Instruction Runner]
        C3[Event Logs<br/>indexed]
        C4[SYS Module<br/>9 opcodes]
        C5[PROG Module]
    end

    subgraph Consensus["Consensus Layer"]
        CO1[Block Types<br/>184B header]
        CO2[PoW Mining<br/>2xSHA256]
        CO3[Fork Choice<br/>cum. work]
    end

    subgraph Network["Network Layer"]
        N1[P2P Gossip<br/>CBOR]
        N2[Rate Limiting]
        N3[Peer Management]
    end

    subgraph Storage["Storage Layer"]
        ST1[Chain Store]
        ST2[State Store]
        ST3[Account Store]
    end

    Applications --> Services
    Services --> Auth
    Auth --> Core
    Core --> Consensus
    Consensus --> Network
    Network --> Storage
```

## Directory Structure

```
src/
├── crypto/              # Ed25519, secp256k1, address derivation
├── auth/                # WSTFAuth token signing/validation
├── tx/                  # Tx v1 (basic) and v2 (instructions)
├── instructions/        # Binary IR, ABI, compiler, decoder
├── executor/            # Deterministic execution engine
│   └── modules/         # SYS, PROG modules
├── events/              # Structured event logging
├── programs/            # Program registry and policies
├── service/             # Service connector SDK
├── trust/               # Trust tiers, confirmation tracking
├── fastpath/            # Hot Window, Preflight, Journal
├── economics/           # Gas metering, fees, rent, balances
├── paymaster/           # Sponsorship, vouchers
├── accounts/            # Account state management
├── validator/           # Transaction validation & opaque relaying
├── rpc/                 # RPC services (DNS Resolver, standard endpoints)
├── p2p/                 # Gossip protocol, peer management
├── mempool/             # Transaction pool with policies
├── block/               # Block types, PoW, Merkle roots
├── chain/               # Chain store, fork choice, block builder
├── storage/             # KVStore abstraction, memory adapter
├── observability/       # Health endpoints, metrics
├── registry/            # INS module registry
├── markets/             # On-chain orderbook module
├── explorer/            # Query service
├── config/              # Feature flags, configuration
├── runner/              # Service orchestration
├── integration/         # E2E and determinism tests
└── test/                # Smoke tests
```

## Key Technologies

- **Language-agnostic**: Binary IR (ULEB128 + canonical CBOR) works with any client
- **Deterministic**: Pure execution—same inputs always produce same outputs
- **Authenticated**: Native WSTFAuth tokens with Ed25519/secp256k1 signatures
- **Event-sourced**: Structured logs with indexed topics for efficient queries
- **Composable**: Service connector SDK for building integrations
- **Auditable**: Git-like state versioning with Merkle proofs
