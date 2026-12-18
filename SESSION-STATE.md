# Session state — launch skill

## Now (2026-12-18)

- Built the launch skill (Plan / Check / Accept / Build / Launch) for the AIC "build complex apps" session. Pushed to github.com/aicore-JLG/launch (PRIVATE) on 2026-12-18. Not installed in ~/.claude/skills.
- Independent review: 12 defects in round 1, all fixed. Round 2 found 5 partly open items and 3 new defects, all fixed in c591579. Round 3 not run.
- Plan now loops: question rounds continue until Check is clean, then it asks for acceptance (owner request 2026-12-18).
- Not yet tried on a real app. The next step is a real dry run: plan a Small app with it.

## Decisions

- Default stack: Rust everywhere (owner 2026-12-18): Axum back end on Vercel's Rust runtime (public beta), Leptos front end built with Trunk to static files on Vercel, Postgres on Supabase or Neon, Doppler secrets. ADR-001 can opt out.
- Two sizes (owner 2026-12-18): Small (10 files) and Business (all core + conditional). Strict launch (money/personal data or costly downtime) makes the load test mandatory. Replaced tiers A/B/C, whose A and B had identical files.
- Security decisions and the audit are delegated to the aicore-JLG/security-audit skill (name `vibe-coding-security-audit-skill`, confirmed from its SKILL.md). Its checkout mode is not used.
- Ideas only (no text) taken from: Spec Kit, Kiro EARS, MarinJursic production-readiness (MIT), Mercari tiers, launchpad-skills / GSD manual steps, rust-intel and BeautifulRust. The Google SRE checklist and awesome-claude-code are CC BY-NC-ND: paraphrase only.

## Research notes

- No established "Launchpad" skill exists. Six repos use the name, each with 10 stars or fewer. The closest is hvrcharon1/launchpad-skills (desktop and crates.io, not web SaaS).
- The full research and gap list was in the session transcript (2026-12-18). Not saved elsewhere.

## Open for the owner

- Whether to make the repo public (as security-audit is) so members can clone it.
- Whether to build the slide deck for the session from for-members.md and the catalogue.
