---
name: browserbase-fetch
description: Use when the task requires retrieving webpage content through Browserbase Fetch API (without a full browser session), including handling proxies, redirects, SSL bypass, and fallback to browser sessions for JavaScript-heavy, slow, or >1 MB pages.
---

# Browserbase Fetch Skill

Use this skill when a user wants fast URL retrieval through Browserbase Fetch and does not need interactive browsing.

## Quick Start

1. Read [Browserbase Fetch Reference](references/browserbase_fetch_reference.md) for exact parameters and limits.
2. If the user asks for docs discovery, first fetch `https://docs.browserbase.com/llms.txt`.
3. Use Fetch for raw HTTP content retrieval.
4. Use a Browserbase browser session if:
- page requires JavaScript rendering
- response is too large (>1 MB)
- repeated timeouts or complex loading behavior

## Operating Rules

- Prefer Fetch for simple content reads because it is lower overhead.
- Mention that Fetch does not execute JavaScript.
- Mention hard limits when relevant:
- content max: 1 MB
- timeout: 10 seconds
- If blocked with `403`, retry with `proxies: true`.
- If TLS verification fails and target is trusted, set `allowInsecureSsl: true`.
- If `502` indicates content too large, switch to browser session.
- If `504` timeout persists, switch to browser session.

## Minimal Request Patterns

### Node.js

```ts
import Browserbase from "@browserbasehq/sdk";

const bb = new Browserbase({ apiKey: process.env.BROWSERBASE_API_KEY! });
const response = await bb.fetchAPI.create({
  url: "https://example.com",
});
```

### Python

```python
from browserbase import Browserbase
import os

bb = Browserbase(api_key=os.environ["BROWSERBASE_API_KEY"])
response = bb.fetch_api.create(url="https://example.com")
```

### cURL

```bash
curl -X POST https://api.browserbase.com/v1/fetch \
  -H "Content-Type: application/json" \
  -H "X-BB-API-Key: $BROWSERBASE_API_KEY" \
  -d '{"url":"https://example.com"}'
```

## Output Expectations

When using Fetch, report:
- `statusCode`
- important response headers (if relevant)
- whether content is text (`utf-8`) or binary (`base64`)
- any limit-driven fallback decision

## Escalation Decision

Switch to browser session when any of these apply:
- JavaScript-rendered content required
- payload exceeds 1 MB (`502` content-too-large)
- repeated `504` timeout
- complex auth/navigation requirements

