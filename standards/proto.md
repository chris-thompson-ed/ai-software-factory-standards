# PROTO: Protocol buffers

How `.proto` files are written and changed, so messages stay compatible across services that
are deployed at different times.

## Rules

- **PROTO-1** (blocking) — Every file declares a versioned package (`acme.payments.v1`); a
  breaking change goes in a new version's package.
- **PROTO-2** (blocking) — A field number is never reused or changed; a removed field's number
  and name are listed under `reserved`.
- **PROTO-3** (blocking) — Every enum's zero value is `<ENUM_NAME>_UNSPECIFIED` and means "not
  set".
- **PROTO-4** (blocking) — A change passes `buf breaking` against the main branch and `buf lint`.
- **PROTO-5** — Fields are `snake_case`, messages and enums `PascalCase`, enum values
  `UPPER_SNAKE_CASE` prefixed with the enum's name.
- **PROTO-6** — Use the well-known types for times and durations (`google.protobuf.Timestamp`,
  `Duration`), never integers of unspecified units.
- **PROTO-7** — Each RPC has its own request and response message
  (`GetThingRequest`/`GetThingResponse`), so either can grow without breaking the other.
- **PROTO-8** — Every message, field and RPC has a comment saying what it means.

## Policy

- ci.required: buf lint, buf breaking
