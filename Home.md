# WSTFChain v1.1 🚀

<!-- Version & Release -->
![Version](https://img.shields.io/badge/version-1.1.0-blue?style=flat-square)
![SDK](https://img.shields.io/badge/SDK-Production%20Ready-success?style=flat-square)
![Frontend Kit](https://img.shields.io/badge/Frontend%20Kit-1.1.0-green?style=flat-square)

<!-- CI & Build Status -->
[![CI](https://github.com/wasserstoff-india/wstf/actions/workflows/ci.yml/badge.svg)](https://github.com/wasserstoff-india/wstf/actions/workflows/ci.yml)
[![Benchmark](https://github.com/wasserstoff-india/wstf/actions/workflows/benchmark.yml/badge.svg)](https://github.com/wasserstoff-india/wstf/actions/workflows/benchmark.yml)
[![Check](https://github.com/wasserstoff-india/wstf/actions/workflows/check.yml/badge.svg)](https://github.com/wasserstoff-india/wstf/actions/workflows/check.yml)

> **Production blockchain for cross-chain bridge coordination and access control.**
> The "brain" for multi-chain operations with deterministic instruction processing, competitive bridge marketplace, and gated frontend framework.

---

## 📚 Documentation (Wiki)

We have moved our detailed documentation to the [docs/](./docs/) directory:

- **[Architecture](./docs/Architecture.md)** - System design, components, and directory structure.
- **[Core Engine & Auth](./docs/Core.md)** - WSTFAuth, transaction flow, instruction execution, and event system.
- **[Wallet & Security](./docs/Wallet.md)** - Zero-trust design, account registration, and key management.
- **[Markets & Economy](./docs/Markets.md)** - On-chain orderbook, LP grids, and token economy.
- **[Service Integration](./docs/Services.md)** - Building separate services with the Connector SDK.

---

## 🚀 Quickstart (Local Devnet)

```bash
# Clone and setup
git clone https://github.com/wasserstoff-india/wstfchain.git
cd wstfchain

# One-command setup (installs Node.js if needed)
./scripts/wstfctl.sh setup

# Run interactive setup
./scripts/wstfctl.sh run --interactive
```

**What you get:**
- ✅ **Working bridge system** with route optimization and trust scoring
- ✅ **Access-controlled demos** running on `http://localhost:3000`
- ✅ **Production-ready SDKs** for backend and frontend integration
- ✅ **Complete test flows** demonstrating the bridge system

---

## 📦 SDK & Frontend Integration

### Backend/Node SDK (`@wstf/sdk`)
```bash
npm install @wstf/sdk
```

```typescript
import { WSTFSDK } from '@wstf/sdk';

// Connect to testnet
const sdk = WSTFSDK.createForNetwork('testnet', signer);

// Discover bridge routes
const routes = await sdk.bridge.listRoutes({
  srcChain: 'bsc',
  dstChain: 'polygon',
  token: 'USDT'
});
```

### Frontend/React Kit (`@wasserstoff/wstf-kit`)
```bash
npm install @wasserstoff/wstf-kit
```

```tsx
import { WstfProvider, BridgeForm } from '@wasserstoff/wstf-kit';

function App() {
  return (
    <WstfProvider network="testnet" autoConnect={true}>
      <BridgeForm supportedChains={['bsc', 'polygon', 'eth']} />
    </WstfProvider>
  );
}
```

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License
MIT
