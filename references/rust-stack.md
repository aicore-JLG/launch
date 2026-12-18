# Rust stack defaults

The default for a complex app: a Rust back end and a TypeScript web front end. The user can change any line through an ADR. Pin the *resolved* versions from `Cargo.lock` and the front-end lockfile in ADR-001 so the agent writes code for the versions actually installed, not the ones it remembers.

## Back end

- Toolchain pinned in `rust-toolchain.toml`, stable channel, edition 2024. `Cargo.lock` committed.
- Cargo workspace: `crates/api` (HTTP), `crates/domain` (business rules, no I/O), `crates/db` (queries and migrations), `crates/jobs` (background work) as the app needs them.
- Allowed crates without an ADR: `axum`, `tokio`, `tower`, `tower-http`, `sqlx` (Postgres), `serde`, `serde_json`, `thiserror`, `anyhow` (binaries and scripts only), `tracing`, `tracing-subscriber`, `utoipa`, `uuid`, `time` or `chrono` (pick one in an ADR), `argon2`, `reqwest`, `validator`, `tower-sessions` with `tower-sessions-sqlx-store` (server-side sessions in Postgres), `hmac`, `sha2` and `hex` (webhook signatures), `tower_governor` (rate limits), `secrecy`. Anything else needs an ADR the user accepted.
- Auth: ADR-002 picks one: server-side sessions with `tower-sessions` and `argon2` (default), or a hosted auth provider. Never hand-rolled tokens. If the security-audit skill is in use, its supported providers decide this.
- Errors: domain errors with `thiserror`; one `AppError` that turns into an HTTP response with the error format in the API contract. No `unwrap`, `expect` or `panic!` outside tests.
- Async: Tokio only. Blocking work goes through `spawn_blocking`. Every outbound call has a timeout. Never hold a lock across `.await`.
- `#![forbid(unsafe_code)]` in every crate unless an ADR says why and a `// SAFETY:` comment explains each block.
- Database: `sqlx` with compile-time checked queries and migrations in the repo. Forward-only. Every table with user data has an owner or tenant column, and every query filters on it.
- Logging: `tracing` with a request ID on every line. Never log secrets, tokens, passwords or personal data.
- API: OpenAPI generated with `utoipa`; the TypeScript client is generated from that file, never written by hand.
- Config: from environment variables loaded at start-up and checked once; the app refuses to start if one is missing.

## Front end

- TypeScript in strict mode. No `any`. Node LTS and package manager pinned.
- Framework chosen in an ADR. Use server rendering for public pages that need search; a single-page app is fine behind login.
- An existing component library. No hand-made component set.
- Allowed without an ADR: the framework and component library named in ADR-001, `zod`, `openapi-typescript` and `openapi-fetch` (the generated client), `@tanstack/react-query` if React, `vitest`, `@playwright/test`, `eslint`, `@axe-core/playwright`. Anything else needs an ADR.
- No secret in the browser bundle. The front end talks only to our API.

## Gates (Definition of Done)

Run all of these. Paste the result. A gate not run is `NOT RUN`.

```
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo nextest run          # or cargo test
cargo deny check           # licences, security advisories, banned and duplicate crates
<pm> run typecheck         # tsc --noEmit
<pm> run lint
<pm> run test
<pm> exec playwright test  # end-to-end, against a running build
```

Suggested clippy extras in `Cargo.toml` `[workspace.lints.clippy]`: `unwrap_used = "deny"`, `expect_used = "deny"`, `panic = "deny"`, `await_holding_lock = "deny"`, `dbg_macro = "deny"`, `todo = "deny"`.

Phase 0 installs everything these need: `cargo-nextest`, `cargo-deny` with a `deny.toml`, Playwright browsers, a local Postgres (container or service) with the migration command, and CI that runs the same commands as local. The agent's report for each phase lists each command with its pass or fail line.

## When not to use Rust

Say so in ADR-001 rather than forcing it: a marketing site, a simple form-to-spreadsheet tool, or a one-week prototype is faster in TypeScript end to end. Rust earns its place for the back end of an app with real users, money, heavy processing, or strict speed and uptime targets.
