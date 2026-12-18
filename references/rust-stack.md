# Rust stack defaults

The default for a complex app is Rust everywhere: a Rust back end, a Rust web front end compiled to WebAssembly, Postgres, hosted on Vercel. The user can change any line through an ADR. Pin the *resolved* versions from `Cargo.lock` in `spec/27-resolved.md` during phase 0, so the agent writes code for the versions actually installed, not the ones it remembers.

## Shape

- One Cargo workspace:
  - `crates/shared` holds the types both sides use: requests, responses and errors. Both sides compile against the same definitions, so a mismatch fails the build instead of reaching users.
  - `crates/domain` holds the business rules, with no I/O.
  - `crates/db` holds queries and migrations.
  - `crates/api` is the Axum app.
  - `api/` holds the Vercel function entry point.
  - `web/` is the Leptos front end.
- Toolchain pinned in `rust-toolchain.toml` (stable, edition 2024, with the `wasm32-unknown-unknown` target). `Cargo.lock` committed.

## Back end

- These crates are allowed without an ADR:
  - Web: `axum`, `tokio`, `tower`, `tower-http`
  - Database: `sqlx` (Postgres)
  - Data: `serde`, `serde_json`, `uuid`, `validator`
  - Errors and logging: `thiserror`, `anyhow` (binaries and scripts only), `tracing`, `tracing-subscriber`
  - API spec: `utoipa`
  - Dates: `time` or `chrono` (pick one in an ADR)
  - Auth and secrets: `argon2`, `tower-sessions` with `tower-sessions-sqlx-store` (sessions in Postgres), `secrecy`
  - Webhook signatures: `hmac`, `sha2`, `hex`
  - Rate limits: `tower_governor`
  - Outbound calls: `reqwest`
  - Hosting: `vercel_runtime` (with its `axum` feature)

  Anything else needs an ADR the user accepted.
- Auth: ADR-002 picks one of two options:
  - server-side sessions with `tower-sessions` and `argon2` (the default), or
  - a hosted auth provider.

  Never hand-rolled tokens. If the security-audit skill is in use, its supported providers decide this.
- Errors:
  - Domain errors use `thiserror`.
  - One `AppError` (in `crates/shared`) turns into an HTTP response using the error format in the API contract.
  - No `unwrap`, `expect` or `panic!` outside tests.
- Async:
  - Tokio only.
  - Blocking work goes through `spawn_blocking`.
  - Every outbound call has a timeout.
  - Never hold a lock across `.await`.
- `#![forbid(unsafe_code)]` in every crate, unless an ADR says why and a `// SAFETY:` comment explains each block.
- Database:
  - `sqlx` with compile-time checked queries and migrations in the repo. Migrations are forward-only.
  - Every table with user data has an owner or tenant column, and every query filters on it.
- Logging: `tracing` with a request ID on every line. Never log secrets, tokens, passwords or personal data.
- API: an OpenAPI file generated with `utoipa` keeps `spec/09-api.md` honest, and serves any outside caller. The Leptos front end uses `crates/shared` directly.
- Config: environment variables, loaded at start-up and checked once. The app refuses to start if one is missing.

## Front end

- Leptos in client-side mode, built with Trunk to static files (HTML, WebAssembly, CSS). Dioxus is the alternative, chosen in an ADR.
- Styling uses Tailwind CSS, plus a Leptos component library named in an ADR. No hand-made component set.
- These are allowed without an ADR: `leptos`, `leptos_router`, `serde`, `wasm-bindgen`, `web-sys`, `gloo-net` (calls to our API), `crates/shared`. Anything else needs an ADR.
- No secret in the WebAssembly or JavaScript bundle. The front end talks only to our API.
- Public pages that must rank in search engines need server-rendered or pre-rendered HTML. A client-side app does not give search engines that. Decide it in an ADR: pre-render those pages at build time, or serve them from a server-rendering host.

## Hosting (default: Vercel)

- The back end runs on Vercel Functions through Vercel's Rust runtime, as one Axum app in one function (`vercel_runtime` with `VercelLayer`).
  - This runtime is in public beta. Record that in ADR-001 and in the risk register.
- The front end is the Trunk build, served as static files on the same Vercel project.
- The database is Postgres on Supabase or Neon.
  - Functions start and stop often, so use the provider's pooled connection string and keep the sqlx pool small.
  - Migrations run from CI or a release step, never when a function starts.
- Scheduled work uses Vercel Cron, which calls a protected endpoint.
- Functions have limits:
  - request bodies of about 4.5 MB
  - a maximum run time of a few minutes
  - no always-on process

  Long-running workers, live connections (WebSockets) or large uploads need another host for that part, or direct-to-storage uploads, decided in an ADR. Check the current limits in Vercel's documentation when writing that ADR.
- Secrets live in Doppler (or the store named in `spec/32-environments.md`) and are synced to Vercel per environment. Development, preview and production are separate, and preview never uses production secrets.

## Gates (Definition of Done)

Run all of these. Paste the result. A gate not run is `NOT RUN`.

```
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo clippy -p web --target wasm32-unknown-unknown -- -D warnings
cargo nextest run --workspace      # or cargo test
cargo deny check                   # licences, security advisories, banned and duplicate crates
trunk build --release              # in web/
npx playwright test                # end-to-end against a running build; Node is used only as the test runner
```

The end-to-end suite includes an `@axe-core/playwright` accessibility check.

Suggested clippy extras in `Cargo.toml` `[workspace.lints.clippy]`:

- `unwrap_used = "deny"`
- `expect_used = "deny"`
- `panic = "deny"`
- `await_holding_lock = "deny"`
- `dbg_macro = "deny"`
- `todo = "deny"`

Phase 0 installs everything these gates need:

- the wasm target
- Trunk
- `cargo-nextest`
- `cargo-deny`, with a `deny.toml`
- Playwright and its browsers
- a local Postgres (container or service), with the migration command
- the Vercel project link
- CI that runs the same commands as local

The agent's report for each phase lists each command with its pass or fail line.

## When not to use Rust

Rust is the default, not a rule. Say so in ADR-001 when it does not fit. A plain marketing site is better built with the website tools. A one-afternoon throwaway prototype may be quicker in whatever the agent knows best. Anything with real users, money or data should use this stack.
