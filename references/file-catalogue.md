# File catalogue

Every file the spec pack can contain, with its exact name.

- **CORE**: every Business app needs it. **COND**: needed when the condition is true.
- **★**: the 10 files a Small app (or a one-session demo) needs.
- **Locked**: hashed in `spec/ACCEPTED.md`; changed only through a change request and re-acceptance.
- **Working**: updated as the build goes; never part of acceptance.
- **Template**: starts from a skeleton in `templates/`; the user does not need to read it line by line.

Numbers 03, 23 and 33 are kept for reference but live as sections inside 01, 22 and 25.

## Drafting order (Plan mode)

1. 00-tier, 00-index
2. 01 Brief & PRD (with glossary)
3. 02 User stories
4. 04 IA, 05 Flows, 06 Wireframes
5. 07 Data model + 17 Security, together
6. 09 API, 10 Architecture, 11 Integrations
7. 08, 12–16, whichever apply
8. 18 Privacy, 20 Targets, 21 Budget
9. 22 Design (with copy), 24 SEO
10. 25 Build plan (with risks), 28 Test plan, 29 Acceptance script
11. 26, 27, 30 from templates, 32 Environments, 31 Session state

Working files 19 and 34–38 are written in the build plan's launch-readiness phase, not in Plan.

## P0 — Why and what

**01 Brief & PRD** — `spec/01-brief-prd.md` ★ CORE, locked
Problem; users; goals with a number and a date; scope; non-goals; features ranked must / should / later; constraints (budget, deadline, stack); **Glossary** (03): term, plain meaning, name in code and database, words not to use.

**02 User stories & acceptance criteria** — `spec/02-stories.md` ★ CORE, locked
ID (US-001…); role; story; priority; phase; criteria as `WHEN <event> [AND <condition>] THE SYSTEM SHALL <result>`; links to flow, endpoint, test.

## P1 — Shape

**04 Information architecture** — `spec/04-ia.md` CORE when there are screens, locked
Screen list; navigation; roles that see each screen; web address pattern.

**05 User flows & edge cases** — `spec/05-flows.md` ★ CORE, locked
Main paths; empty, loading and error states; duplicates, two people editing at once, timeouts, half-finished flows; a diagram per flow.

**06 Wireframes** — `spec/06-wireframes.md` (plus images in `spec/wireframes/`) CORE when there are screens, locked
Static rough screens only, no front-end code. One per page; its states; phone and desktop; owner sign-off per screen.

**07 Data model, migrations & seed data** — `spec/07-data-model.md` ★ CORE, locked
Entities, fields, types; relationships with an owner or tenant on every row; constraints and indexes; retention and deletion; migration rules (forward only, never edit an applied migration, expand then contract); test and demo data.

**08 Data import** — `spec/08-data-import.md` COND: existing data elsewhere, locked
Sources; field mapping; cleaning rules; dry run with counts that reconcile; cut-over and roll-back.

**09 API contract** — `spec/09-api.md` CORE when there is a separate front end or outside callers, locked
Endpoints with the role allowed; request and response shapes; error format and codes; paging; idempotency keys on anything that creates or charges; versioning. During Build the OpenAPI file generated from the code must match it.

**10 Architecture & decisions** — `spec/10-architecture.md` ★ CORE, stack part from template, locked
Diagram of the parts; repo layout; ADRs, each with options rejected and why: ADR-001 stack (resolved versions go in the working file `spec/27-resolved.md` in phase 0), ADR-002 auth, then database, hosting, rendering, background jobs, tenancy.

**11 Integrations register** — `spec/11-integrations.md` COND: any outside service, locked
Per service: purpose; data sent; how it authenticates; secret name; limits and cost; behaviour when it is down; retries; webhook duplicate handling; owning account.

**12 Payments & billing** — `spec/12-payments.md` COND: takes money, locked
Plans and what each unlocks; checkout flow; verified webhook as the only thing that changes a plan; refunds, disputes, failed payments; tax and invoices; test mode.

**13 Email & notifications** — `spec/13-notifications.md` COND: sends email, SMS or push, locked
Triggers; templates; provider and SPF, DKIM, DMARC; preferences and unsubscribe; transactional versus marketing; no duplicate sends.

**14 Admin & back office** — `spec/14-admin.md` COND: almost always, locked
Admin tasks; acting as a user and its limits; audit log; bulk actions; reports.

**15 AI features & evals** — `spec/15-ai.md` (eval cases in `spec/evals/`) COND: calls an AI model, locked
Provider and pinned model; prompts in the repo with versions; input and output shapes; guardrails (prompt injection, personal data, refusals); 20–50 eval cases with known answers and a pass mark, run on every change; cost and speed per call; fallback.

**16 Analytics & events** — `spec/16-analytics.md` COND: goals in 01 need in-app tracking, locked
Event names and properties; goal each measures; tool; consent; no personal data in events; dashboard.

## P2 — Rules and targets

**17 Security & permissions** ★ CORE, locked
With the security-audit skill: `spec/DECISIONS.md` (its file, its headings) plus `spec/17-security-extras.md`. Without it: `spec/17-security.md`.
Required content across those files: worst realistic incident; sign-up, sessions, redirects; **permissions matrix** (role × action × whose record); uploads; payments; input checks; **rate limits** on sign-up, login, password reset and anything that costs money; secrets and what the coding agent must not touch; sensitive fields.

**18 Privacy, data & compliance** — `spec/18-privacy.md` CORE, locked
Personal data held and why; retention and deletion; user export and delete requests; sub-processors and data location; laws that apply (UK GDPR, GDPR, CCPA, card rules, children); nothing personal in logs; anything needing a specialist.

**19 Legal pages** — `spec/19-legal.md` COND: public users or payments, **working**
Terms; privacy notice; cookies; refunds; AI disclosure. Drafted in the launch-readiness phase. Marked `NEEDS LEGAL REVIEW` until a lawyer approves.

**20 Non-functional targets** — `spec/20-targets.md` CORE, locked
Uptime; speed of key actions (95th percentile); page weight and load; expected users and data size; browsers and devices; RPO and RTO.

**21 Cost & AI spend budget** — `spec/21-budget.md` CORE, locked
Monthly cost per service; AI cost per call and a monthly hard cap in code; coding-agent spend during the build; alert levels; cost per user.

## P3 — Look and feel

**22 Design system, accessibility & copy** — `spec/22-design.md` CORE, locked
Colour, type and spacing tokens; component library; component states; WCAG 2.2 AA rules; automated accessibility check; **Copy** (23): voice, error and empty-state patterns, date, money and number formats, languages.

**24 SEO & public pages** — `spec/24-seo.md` COND: pages search should find, locked
Public routes rendered on the server; titles, descriptions, share images; sitemap and robots; structured data; speed targets; app and admin hidden from search.

## P4 — Build control

**25 Build plan & risks** — `spec/25-build-plan.md` ★ CORE, locked
Phase 0 setup (always first); feature phases, each ending in something the owner can see; the launch-readiness phase (always last, see SKILL.md); story IDs per phase; dependencies; a table linking each story to endpoint and test; owner approval per phase; **Risks** (33): risk, likelihood, impact, mitigation, owner, warning sign, including scope creep, vendor lock-in and agent drift.

**26 Definition of Done** — `spec/26-definition-of-done.md` CORE, template, locked. Small app: a section of AGENTS.md.

**27 Engineering conventions** — `spec/27-conventions.md` CORE, template, locked. Small app: a section of AGENTS.md.

**28 Test plan** — `spec/28-test-plan.md` CORE, locked
Unit; integration against a real database; contract tests against the API; end-to-end with Playwright; each acceptance criterion mapped to a test; every role refused what it must not do; test data; link to AI evals.

**29 Owner acceptance script** — `spec/29-acceptance.md` ★ CORE, locked; results in `spec/29-acceptance-results.md`, **working**
Per phase, click-by-click steps in plain words and what should happen. The results file holds the owner's pass or fail per step, notes, and a PASSED line per phase that only the owner writes or confirms.

**30 AGENTS.md** — `AGENTS.md` in the repo root, with `CLAUDE.md` containing `@AGENTS.md` ★ CORE, template, locked except its Commands section
Where the truth lives; commands; hard limits; when to stop; report format.

**31 Session state** — `spec/SESSION-STATE.md` ★ CORE, template, **working**
Phase; decisions with date and who approved; open questions; blockers; pending spec changes; evidence log.

**32 Environments, accounts & secrets** — `spec/32-environments.md` CORE, locked
Local, preview and production addresses; who owns each account (the owner holds domain, hosting, payments, AI keys); secret names per environment and where they are stored, never in the repo; settings and feature flags; who has access.

## P5 — Launch and after (all **working**, written in the launch-readiness phase)

**34 Deployment & rollback** — `spec/34-deploy.md` CORE: path to production; migrations on deploy; rollback rehearsed; versions and changelog; domain, DNS, HTTPS.

**35 Monitoring & incidents** — `spec/35-monitoring.md` CORE: health checks and uptime monitor; error tracking and logs; who gets which alert; first 15 minutes of an incident; telling users; review afterwards; spend alerts.

**36 Backup & recovery** — `spec/36-backup.md` CORE: what is backed up; how often and how long; targets from 20; restore drill with evidence; owner.

**37 Launch record** — `spec/LAUNCH-RECORD.md` CORE (Small app: no-go screen only). Written by Launch mode.

**38 Support & maintenance** — `spec/38-support.md` CORE: support channel and response times; bug sorting; update cadence; maintenance budget; code ownership and licence.

## Always present (all working)

`spec/00-tier.md`, `spec/00-index.md`, `spec/00-assumptions.md`, `spec/00-check.md`, `spec/MANUAL-STEPS.md`, `spec/29-acceptance-results.md` (from `templates/ACCEPTANCE-RESULTS.md`), `spec/27-resolved.md`, `spec/ACCEPTED.md`, `spec/evidence/`.

AGENTS.md is hashed without its Commands section.
