# Service Integration

## Service Connector SDK

Build external services that integrate with WSTFChain:

```typescript
import { authorizeRequest, extractRequestContext } from './service/connector';

// In your service handler
async function handleRequest(req: Request) {
  const context = extractRequestContext(req.headers);

  const auth = await authorizeRequest(context, {
    programId: 'my.service/v1',
    resolvePublicKey: async (addr) => lookupKey(addr),
  });

  if (!auth.authorized) {
    return { status: 401, error: auth.code };
  }

  // Proceed with authenticated caller
  const caller = auth.caller;
  // ...
}
```

## Mood Game Test Harness

A complete example service that demonstrates the full auth + trust + balance + external service flow:

```typescript
import { moodHandler, MoodRequest, MoodGameDeps } from './service/connector/moodGame';

const response = await moodHandler(request, deps, config);
// Returns: { mood: 'happy' | 'sad' | 'angry', status: number, code?: string }
```

| Scenario | Auth | Trust | Balance | External | Mood | Status |
|----------|------|-------|---------|----------|------|--------|
| Happy path | OK | OK | OK | OK | happy | 200 |
| Bad signature | FAIL | - | - | - | sad | 401 |
| Tier too low | OK | FAIL | - | - | sad | 403 |
| No balance | OK | OK | FAIL | - | angry | 402 |
| Upstream down | OK | OK | OK | FAIL | angry | 502 |
| Rate limited | OK | OK | OK | - | angry | 429 |
