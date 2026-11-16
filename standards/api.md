# API: API style

How HTTP APIs are shaped, so clients can rely on the same conventions everywhere: versioned
paths, JSON bodies, errors a person can read, and nothing secret in a URL.

## Rules

- **API-1** (blocking) — Every endpoint is versioned in its path (`/api/v1/…`); a breaking change
  is a new version, never a change to an existing one.
- **API-2** (blocking) — Request and response bodies are JSON (`application/json`) unless the
  endpoint's purpose is a file.
- **API-3** (blocking) — No secret, token or personal data goes in a URL path or query string.
- **API-4** — An error answers with the right 4xx or 5xx status and a body with a human-readable
  `detail`; it never leaks a stack trace or internal identifiers.
- **API-5** — Collections are plural nouns (`/work-items`, `/repos`); actions that are not plain
  reads or writes are sub-resources with a verb (`/work-items/{id}/approve`).
- **API-6** — Times are ISO 8601 in UTC with an offset (`2026-11-16T07:00:00Z`); money is a
  decimal string with its currency, never a float.
- **API-7** — A list that can grow without bound is paginated with a cursor, and says how to ask
  for the next page.
- **API-8** — A request that creates something costly or irreversible accepts an idempotency key,
  so a retry does not do it twice.
- **API-9** — Every endpoint is described in the service's OpenAPI document, kept in step with
  the code.

## Why

Clients are written by other teams and by agents; the same shape everywhere saves each of them
learning a service's quirks.
