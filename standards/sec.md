# SEC: Secrets and dependencies

Keeping credentials out of code and logs, and knowing what the code depends on.

## Rules

- **SEC-1** (blocking) — No secret (key, token, password, connection string with a password) is
  committed, logged, printed, or put in an error message, event or test output; secrets come
  from the environment or a secret store.
- **SEC-2** (blocking) — A new or upgraded dependency has no known critical or high advisory
  for the version used, unless an advisory exception is recorded with a reason and an expiry.
- **SEC-3** (blocking) — Dependencies are pinned by a committed lock file; builds use it
  (`--frozen`, `npm ci`, `cargo --locked`).
- **SEC-4** — Each credential has the narrowest scope that works: one repository, read-only
  where reading is enough, and an expiry.
- **SEC-5** — Input from outside (requests, files, model output, issue text) is validated
  before use and treated as data, never as instructions or code.
- **SEC-6** — Containers run as a non-root user with a read-only root file system where the
  service allows it.

## Policy

- ci.required: dependency advisory scan
