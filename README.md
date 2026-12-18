# Launch skill

An Agent Skills (`SKILL.md`) skill that takes an app from idea to go-live with an AI coding agent doing the coding and a person making the decisions.

- **Plan** — sizes the app, interviews the owner, and writes the spec pack (two sizes: Small, 10 files; Business, up to 35) in `spec/`. No code.
- **Check** — finds gaps and contradictions across the pack.
- **Build** — one accepted phase at a time, proven against a Definition of Done and an owner acceptance script.
- **Launch** — a go/no-go record from evidence, with 20 conditions that each block a launch.

Default stack for complex apps: Rust everywhere — Axum back end and Leptos (WebAssembly) front end sharing one set of types, Postgres on Supabase or Neon, hosted on Vercel (Rust runtime, public beta). See `references/rust-stack.md`.

Works alongside the `security-audit` skill: when it is installed, security decisions and the pre-launch audit are delegated to it.

## Install

Copy this folder to `~/.claude/skills/launch/` (personal) or `.claude/skills/launch/` (one project).

## Start

"Run launch. Plan a new app: <two or three sentences about it>."

People read `references/for-members.md`. The agent reads `SKILL.md`.

## Credits

Ideas (not text) drawn from: GitHub Spec Kit (MIT) — clarification markers and cross-artifact checks; Kiro — EARS-style acceptance criteria; MarinJursic/production-readiness-checklist (MIT) — evidence-based no-go launch gate; Mercari production-readiness-checklist (MIT) — tiering; hvrcharon1/launchpad-skills and GSD (MIT) — manual-steps file and assumptions log; rust-intel (Apache-2.0) and BeautifulRust (MIT) — Rust pre-flight and lint gates; Google SRE launch checklist — areas covered (paraphrased).

## Licence

MIT
