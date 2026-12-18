# AGENTS.md

## Where the truth lives

| Question | File |
|---|---|
| What are we building and why, and what words mean | spec/01-brief-prd.md |
| What counts as done for a feature | spec/02-stories.md, spec/26-definition-of-done.md (Small app: section below) |
| Screens and flows | spec/04-ia.md, spec/05-flows.md, spec/06-wireframes.md |
| Data and who owns it | spec/07-data-model.md, and spec/DECISIONS.md + spec/17-security-extras.md, or spec/17-security.md |
| Endpoints | spec/09-api.md |
| Stack and why | spec/10-architecture.md |
| How code is written | spec/27-conventions.md (Small app: section below) |
| What to build next | spec/25-build-plan.md, spec/SESSION-STATE.md |
| How the owner checks it | spec/29-acceptance.md, results in spec/29-acceptance-results.md |
| What is locked | spec/ACCEPTED.md |

If two files disagree, or the generated OpenAPI file disagrees with spec/09-api.md, stop and ask. Do not pick one.

## Commands (working section, filled in phase 0; not part of the locked hash)

<fill in: build, run, test, lint, typecheck, e2e, migrate (local only)>

## Hard limits

- Do not edit any file listed in spec/ACCEPTED.md. Write a change request in spec/SESSION-STATE.md and stop.
- Write PASSED in spec/29-acceptance-results.md only when the owner's message says that phase passed, and quote their words.
- Do not use the security-audit skill's checkout mode here.
- No production secrets. No commands against production. No deploys, pushes or DNS changes.
- No destructive migration. Forward-only migrations.
- No new dependency outside the conventions allowlist without an accepted ADR.
- One build phase per request.
- Never mark a check passed that you did not run.

## Stop and ask when

- A decision the owner owns is missing: price, plan, who owns a record, a target, a legal point.
- The work needs a change to an accepted spec file.
- A gate fails twice for the same reason.

## Small app only: Definition of Done and conventions

<paste the launch skill's templates/DEFINITION-OF-DONE.md and references/rust-stack.md here, adjusted>

## Report format

What was built, in plain words. What the owner can click to see it. Each gate with RUN/NOT RUN and its result line, and the path in spec/evidence/. Open items. Next action.
