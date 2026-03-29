# Browserbase Fetch Reference

## Documentation Index

- Index URL: `https://docs.browserbase.com/llms.txt`
- Use this file first to discover documentation pages before deep-diving.

## What Fetch Does

Browserbase Fetch retrieves raw HTTP responses through Browserbase infrastructure without opening a browser session.

- Default request profile uses a real browser User-Agent.
- No JavaScript execution.
- Better for fast, non-interactive content retrieval.

## Core Limits

- Maximum response size: `1 MB`
- Timeout: `10 seconds`
- JS rendering: not supported

If any limit blocks progress, use a Browserbase browser session.

## Request Endpoint

- `POST https://api.browserbase.com/v1/fetch`

## Request Parameters

- `url` (`string`, required): target URL.
- `allowRedirects` (`boolean`, default `false`): follow redirects.
- `allowInsecureSsl` (`boolean`, default `false`): bypass TLS verification for trusted targets with invalid certs.
- `proxies` (`boolean`, default `false`): route through Browserbase proxy network.

## Recommended Retry Logic

1. Attempt standard fetch.
2. If `403`, retry with `proxies: true`.
3. If TLS failure and site is trusted, retry with `allowInsecureSsl: true`.
4. If `502` due to content size or `504` timeout persists, fall back to browser session.

## Success Response Shape

```json
{
  "statusCode": 200,
  "headers": {
    "Content-Type": "text/html; charset=utf-8"
  },
  "content": "<!doctype html>...",
  "contentType": "text/html; charset=utf-8",
  "encoding": "utf-8"
}
```

## Response Fields

- `statusCode`: HTTP status code from target.
- `headers`: response headers from target.
- `content`: response body; UTF-8 text or base64 for binary.
- `contentType`: MIME type.
- `encoding`: `utf-8` or `base64`.

## Error Cases

### 502 Content Too Large

When body exceeds 1 MB, fetch returns `502` and should be escalated to a browser session.

### 504 Gateway Timeout

When target does not respond within 10 seconds, fetch returns `504`. Repeated timeout should escalate to browser session.

### 502 SSL Error

When certificate validation fails, fetch returns SSL-related `502`. If target is trusted, use `allowInsecureSsl: true`.

## Security Note

Only disable SSL verification (`allowInsecureSsl`) for trusted destinations because it reduces TLS protections.
