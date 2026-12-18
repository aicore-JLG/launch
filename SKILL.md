---
name: launch
description: >
  Plan, build and launch a complex app with an AI coding agent, from idea to
  go-live. Use when the user says "launch", "run launch", "plan this app",
  "new app", "before we build", "is this ready to build", "build phase N",
  "are we ready to launch", "go live", "go/no-go", or asks to start a new app
  or a large feature. Four modes: Plan writes the spec pack in spec/ and
  stops; Check tests the pack for gaps and contradictions; Build implements
  one accepted phase and proves it; Launch writes a go/no-go record from
  evidence. Never writes application code before the pack is accepted. Never
  says the app is ready without evidence. Security decisions and the security
  audit are delegated to the security-audit skill when it is installed.
---

# Launch

One skill, four modes. The person approves documents and watches the app work. The agent writes the code.

Read `references/rules.md` before anything else. Those rules win over any later step.

## Pick the mode

"Run launch" is only a prefix. Route on the words after it.

| The rest of the message is about | Mode |
|---|---|
| a new app, planning, "before we build", a new large feature, or nothing else | Plan |
| answers to the questions from the last Plan round | Plan (continue the loop) |
| check, anything missing, is this ready to build | Check |
| accepting the spec pack | Accept (below) |
| build phase N, continue the build | Build |
| ready to launch, go live, go/no-go, ship it, deploy | Launch |

If the user asks to build and the pack is not accepted or is stale (see Accept), run Check instead and say why.

## Security-audit hand-off

The security-audit skill is installed when a folder with a `SKILL.md` whose `name:` is `vibe-coding-security-audit-skill` exists in `.claude/skills/` or `~/.claude/skills/`. Look; do not assume.

- Installed: security decisions live in `spec/DECISIONS.md`, written by that skill's spec mode. It uses the headings Users, Records, Roles, Sessions, Payments, Files, AI, Jobs, Secrets, Agent limits, Sensitive data, Defaulted. What it does not cover (permissions matrix, threat notes, rate limits) goes in `spec/17-security-extras.md`. Pre-launch, its audit is run with "Run a security audit. Do not change code." and the report is saved to `spec/evidence/security-audit.md`.
- Do not use that skill's checkout mode in a launch project: it appends to `spec/DECISIONS.md`, which is locked here. This skill's Build replaces it.
- Not installed: write `spec/17-security.md` from the catalogue. At Launch, no-go 5 is NOT CHECKED unless `spec/evidence/security-audit.md` exists, written in the launch-readiness phase by walking every section of the catalogue's file 17 against the code, with a file and line for each finding.

## Plan

1. Read `references/tiers.md` and ask the five size questions. Write the answers, the size (Small or Business) and whether strict launch is on to `spec/00-tier.md`.
2. Read `references/file-catalogue.md`. List the files this app needs (the size's set, plus each conditional file whose condition is true) in `spec/00-index.md`: number, exact file name, locked or working, status `todo`.
3. Interview before drafting. At most 8 questions per round, each with lettered options and a recommended default. Start with the Brief & PRD. Never ask what an earlier answer or the repo already answers.
4. Draft the locked files in the catalogue's drafting order, using `templates/` where a skeleton exists. Draft the data model and security together. If the security-audit skill is installed, run its spec mode at this point and write `17-security-extras.md` beside it.
5. Unknowns are written as `NEEDS CLARIFICATION: <question>`. Choices you made for the user are written as `DEFAULTED: <choice> because <reason>` and copied to `spec/00-assumptions.md`.
6. Human-only steps (accounts, domains, keys into the secret store, DNS) go into `spec/MANUAL-STEPS.md` as soon as they appear, each with how to confirm it.
7. Do not write working files 34–38 or 19 yet. They are written in the build plan's launch-readiness phase.
8. Run Check (the one allowed second mode in a turn).
9. If Check has findings, do not hand over yet. Turn every finding and every `NEEDS CLARIFICATION` into the next round of questions: at most 8, most important first, each with lettered options and a recommended default, in plain words (not file names). Also list the `DEFAULTED` items worth a look. End the turn there.
10. When the user answers, update the files, run Check again, and repeat step 9. The loop ends only when Check shows zero findings. Then tell the user the plan is complete, summarise it in a few plain lines, and ask them to accept the spec pack.
11. If the user says "use your defaults" (for one question or for the rest), fill those items as `DEFAULTED` with a reason, copy them to `spec/00-assumptions.md`, and continue the loop. A blanket "use your defaults" does not cover facts only the user can own (rules.md rule 2: prices, plans, who owns a record, legal positions, targets); ask for those again, and default one only when the user says so for that item.

A message that answers the latest round of questions continues Plan, even without "run launch".

No application code, migrations, SQL, env files, CI files or package installs in Plan. AGENTS.md, conventions and definition of done may be written: they set up the agent, they are not the app.

## Check

Writes only `spec/00-check.md`. Fixes nothing unless the same message names the items to fix.

1. Every locked file in `spec/00-index.md` exists with every section its catalogue entry requires. Working files are not checked here.
2. No `NEEDS CLARIFICATION`, `TODO` or `TBD` in any locked file.
3. Cross-checks, each a finding when it fails:
   - Every user story has acceptance criteria, a phase in the build plan, and a test in the test plan.
   - Every screen in the information architecture appears in a flow and in the owner acceptance script.
   - Every entity in the data model has an owner, a retention rule, and a row in the permissions matrix.
   - Every endpoint names the role allowed, its error codes, and the story it serves.
   - Every integration has an account owner in the environments map and a failure behaviour.
   - Every target in 20 has a way to measure it in the test plan or the launch-readiness phase.
   - Every AI or paid feature has a hard cap in the budget; every AI feature has an eval set.
   - The build plan starts with phase 0 (setup) and ends with the launch-readiness phase.
   - Glossary terms are used the same way in every file.
4. Write `spec/00-check.md`: the SHA-256 of each locked file, PASS lines, FINDING lines (file and section), and the counts.
5. Say plainly: ready for acceptance (zero findings) or what is left.

## Accept

Acceptance is a user message saying they accept the spec pack (when the security-audit skill is installed, it must also say it accepts `spec/DECISIONS.md`).

1. Refuse, and say why, unless `spec/00-check.md` shows zero findings and its hashes match every locked file now.
2. Write `spec/ACCEPTED.md`: date, each locked file with its SHA-256, and the user's words quoted.
3. Stop. Building starts in the next message, not this one.

The pack is stale when any locked file's hash no longer matches `ACCEPTED.md`. A change after acceptance goes: change request in `spec/SESSION-STATE.md` → user agrees → edit → Check → Accept again.

## Build

Only when the pack is accepted and not stale.

1. Read `AGENTS.md`, `spec/SESSION-STATE.md`, the phase in `spec/25-build-plan.md`, `spec/26-definition-of-done.md` and `spec/27-conventions.md` (for a Small app, their sections inside AGENTS.md).
2. Phase 0 passes on its gate evidence alone. For any later phase, the previous feature phase must be PASSED in `spec/29-acceptance-results.md`. If the user's message says the previous phase passed, record PASSED with their words quoted. If neither, stop and say which steps they still need to try.
3. Build only that phase. If it needs a change to a locked file, write a change request and stop.
4. Prove it with the project's Definition of Done. Every gate command run and its result line kept in `spec/evidence/phase-N.md`. Browser checks are Playwright runs with saved screenshots or traces, with their paths. Anything not run is `NOT RUN`, never a pass.
5. Update `spec/SESSION-STATE.md`: phase, what was done, evidence path, open items, next action.
6. Stop. Tell the user what to click or run to see it, and which acceptance steps to try themselves.

One phase per request.

Phase 0 (setup) installs the toolchain and gate tools, the local database, the lint and deny configs, and CI running the same gates. Phase 0 also fills the working sections that only exist once the stack is installed: resolved versions in `spec/27-resolved.md` and the Commands section of AGENTS.md. The launch-readiness phase writes 19, 34–36 and 38 and produces the launch evidence: restore drill, rollback rehearsal, test alert, load test (strict launch), spend-cap test, second-account access test, legal pages live, security audit. For a Small app it covers only the gates, the access test, spend caps, the security audit and manual steps. Both phases are in every build plan.

## Launch

Reads evidence, writes only `spec/LAUNCH-RECORD.md`. Produces no new evidence: if something is missing, it is missing.

1. Read `references/no-go.md` and `templates/LAUNCH-RECORD.md`.
2. Fill the record: release identity, scope, critical journeys, then each control as PASS, FAIL, BLOCKED or N/A with evidence path and date. Each control row names the paths it covers; evidence older than the last commit touching those paths is BLOCKED.
3. Screen all 20 no-go conditions for this size, copied word for word. TRUE or NOT CHECKED on any applicable condition makes the decision NO-GO. No-go conditions cannot be accepted as risks.
4. Control FAILs that are not also no-go conditions may be accepted as risks, each with a named owner and a review date.
5. Decision line: GO, GO WITH ACCEPTED RISKS, or NO-GO with the blockers. Only the user signs. Leave the signature blank.
6. Do not deploy, merge, push or change DNS. Those are the user's actions after they sign.

## Files

- `references/rules.md` — hard rules
- `references/tiers.md` — the two sizes (Small, Business) and strict launch
- `references/file-catalogue.md` — every file, exact names, locked or working, drafting order
- `references/rust-stack.md` — Rust-everywhere defaults, Vercel hosting and gates
- `references/no-go.md` — launch blockers
- `references/for-members.md` — guide for people; not loaded by the agent
- `templates/` — skeletons
