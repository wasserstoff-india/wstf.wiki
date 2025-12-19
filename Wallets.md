# Wallet Architecture & Security

## 🔒 Security-First Design

WSTFChain implements a **zero-trust wallet architecture** where:
- **Client-side key generation only** - No private keys ever touch the server
- **Validator agnostic** - Validates any properly signed transaction regardless of key origin
- **Account abstraction ready** - Session keys, paymasters, and delegation support
- **Multi-signature algorithms** - Ed25519, secp256k1, and future WebAuthn/P-256 support

## Wallet Types & Usage Patterns

| Wallet Type | Key Location | Security Model | Use Case |
|-------------|-------------|----------------|----------|
| **Paper Wallet** | Offline/Cold storage | Maximum security | Long-term storage, inheritance |
| **Client SDK** | Browser/App memory | User-controlled | DApp interactions, trading |
| **Session Keys** | Limited delegation | Time & scope bounded | Account abstraction, automation |
| **Paymaster Keys** | Server-held delegation | Policy-restricted | Gas sponsorship, high-frequency ops |

## Account Registration Flow

```mermaid
flowchart TB
    subgraph "Client Side (Secure)"
        A1[Generate Keypair<br/>Ed25519/secp256k1]
        A2[Derive Address<br/>from Public Key]
        A3[Sign WSTFAuth Token<br/>for Registration]
    end

    subgraph "Network"
        N1[POST /accounts/register<br/>publicKey, address, sigAlg]
    end

    subgraph "Accounts Service"
        S1[Verify pubkey matches address]
        S2[Store account metadata<br/>NO private key]
        S3[Return registration confirmation]
    end

    subgraph "Validator"
        V1[Accept transactions from<br/>ANY valid address]
        V2[Verify signatures against<br/>registered OR embedded pubkey]
    end

    A1 --> A2 --> A3 --> N1
    N1 --> S1 --> S2 --> S3
    V1 --> V2
```

## Account Abstraction & Session Management

```mermaid
flowchart TB
    subgraph "User Authentication"
        U1[Passkey/WebAuthn Registration]
        U2[Create Session Delegation]
        U3[Sign Permission Grant]
    end

    subgraph "Session Management"
        S1[Store session in KV cache]
        S2[Generate derived signing key]
        S3[Set time & scope limits]
    end

    subgraph "Paymaster Operations"
        P1[Validate session permissions]
        P2[Build & sign transactions]
        P3[Submit to validator]
    end

    subgraph "Security Boundaries"
        B1[🔒 Master key never leaves user device]
        B2[⏱️ Sessions auto-expire]
        B3[🎯 Scope-limited permissions]
        B4[🗑️ Revocable delegations]
    end

    U1 --> U2 --> U3
    U3 --> S1 --> S2 --> S3
    S3 --> P1 --> P2 --> P3
    B1 & B2 & B3 & B4
```

## Enhanced Paper Wallet Generation

The SDK provides **military-grade entropy** for paper wallet generation:

```typescript
import { generatePaperWallet } from '@wstf/sdk';

// Enhanced entropy with multiplication method
const wallet = generatePaperWallet({
  sigAlg: 'ed25519',
  useEnhancedEntropy: true,
  useMultiplicationMethod: true  // Multiplies 2 random numbers
});

console.log(wallet.entropy);
// {
//   sources: ['os-random', 'high-res-timer', 'process-entropy', 'multiplication-method'],
//   totalBits: 512,
//   method: 'enhanced-multiplication'
// }
```

### Entropy Sources
- **OS Random** - Primary cryptographic randomness from operating system
- **High-res Timer** - Microsecond-precision timing variations
- **Process Entropy** - Process-specific memory and state variations
- **Multiplication Method** - Two large randoms multiplied for complex patterns
