# Core Engine & Auth

## WSTFAuth System

### Token Format

```
<base64url(JSON payload)>.<signature hex>
```

### Payload Claims

| Claim | Type | Required | Description |
|-------|------|----------|-------------|
| `sub` | string | Yes | Subject (gc1... address) |
| `aud` | string | Yes | Audience (program ID) |
| `iat` | number | Yes | Issued at (Unix timestamp) |
| `exp` | number | Yes | Expiry (Unix timestamp) |
| `jti` | string | No | Unique token ID (replay protection) |
| `method` | string | No | HTTP method binding |
| `path` | string | No | Path binding |
| `scope` | string[] | No | Permission scopes |

### Example Usage

```typescript
import { signToken, validateToken } from './auth/wstf';
import { generateKeypair } from './crypto/keys';
import { deriveAddress } from './crypto/address';

// Generate identity
const keypair = generateKeypair(SigAlgId.ED25519);
const address = deriveAddress(exportPubDER(keypair.publicKey), ...);

// Sign token
const token = signToken(keypair.privateKey, SigAlgId.ED25519, {
  sub: address,
  aud: 'my.program/v1',
  iat: Math.floor(Date.now() / 1000),
  exp: Math.floor(Date.now() / 1000) + 300, // 5 min
});

// Validate token
const result = validateToken(token, keypair.publicKey, SigAlgId.ED25519, 'my.program/v1');
// result: { valid: true, payload: {...}, caller: 'gc1...' }
```

### Security Features

- **Signature verification**: Ed25519/secp256k1 cryptographic signatures
- **Audience binding**: Token only valid for intended program
- **Expiry enforcement**: Automatic rejection of expired tokens
- **Clock skew tolerance**: 30-second grace period
- **Replay protection**: Optional JTI claim for uniqueness
- **Address binding**: Subject must match derived address from public key

## Transaction Flow

```mermaid
flowchart LR
    subgraph Client
        A[Sign Token<br/>with Key]
    end

    subgraph WSTFAuth
        B[Validate<br/>Signature]
    end

    subgraph Mempool
        C[Rate Limit<br/>+ Prioritize]
    end

    subgraph Builder
        D[Execute<br/>Instructions]
    end

    subgraph Block
        E[State<br/>Update]
    end

    A -->|Submit| B
    B -->|Admit| C
    C -->|Include| D
    D -->|Commit| E
```

## Instruction Execution

```mermaid
flowchart TD
    subgraph Runner["Instruction Runner"]
        A[1. Decode IR<br/>ULEB128 + CBOR] --> B[2. Validate<br/>module/method exists]
        B --> C[3. Check caller<br/>permissions]
        C --> D[4. Execute with<br/>gas metering]
        D --> E[5. Collect effects<br/>writes, events, logs]
        E --> F[6. Return<br/>deterministic result]
    end
```

## Event System

### Event Structure

```typescript
interface EventLog {
  module: string;              // e.g., 'SYS.PROG'
  key: EventKey;               // 32-byte event identifier
  topics: Topic[];             // Up to 4 indexed topics (32 bytes each)
  data: EventData;             // Arbitrary hex-encoded data
}
```

### Event Keys (Predefined)

| Key | Module | Description |
|-----|--------|-------------|
| `PROGRAM_REGISTERED` | SYS.PROG | New program registered |
| `PROGRAM_UPDATED` | SYS.PROG | Program metadata/policy updated |
| `PROGRAM_STATUS_CHANGED` | SYS.PROG | Status changed (active/paused/etc) |
| `CALL_LOCAL` | RUNNER | Instruction call started |
| `CALL_RESULT` | RUNNER | Instruction call completed |
| `CALL_FAILED` | RUNNER | Instruction call failed |

### Querying Events

```typescript
import { filterLogs, hasTopicPrefix } from './events/logs';

// Find all events for a specific program
const logs = filterLogs(allLogs, {
  module: 'SYS.PROG',
  key: EVENT_KEY_PROGRAM_REGISTERED,
});

// Check if event has a topic
const matches = hasTopicPrefix(log, topicFromString('my.program/v1'));
```
