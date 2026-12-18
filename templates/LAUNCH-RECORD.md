# Launch record

## Release

- App:
- Version / commit:
- Size (Small / Business) and strict launch (on / off):
- Date of this record:
- Scope (stories included):

## Critical journeys

| Journey | Walked on this build? | Evidence | Date |
|---|---|---|---|

## No-go screen

Copied word for word from references/no-go.md. TRUE means a blocker. Answer TRUE, FALSE, NOT CHECKED (counts as TRUE) or N/A with the reason. These cannot be accepted as risks.

| # | Condition | Result | Evidence |
|---|---|---|---|
| 1 | The spec pack was never accepted, or code was built against a spec file changed after acceptance without a new acceptance. | | |
| 2 | A critical user journey from the owner acceptance script has not been walked through on the build being released. | | |
| 3 | Any Definition of Done gate is failing or `NOT RUN` on the release build. | | |
| 4 | Evidence for a control is older than the last change to the code it covers. | | |
| 5 | An open critical or high finding from the security audit. | | |
| 6 | A user can read or change another user's record (tested with a second account). | | |
| 7 | A secret is in the repo, the browser bundle, or the logs. | | |
| 8 | Production uses the same secrets or database as preview or development. | | |
| 9 | Restoring from backup has never been done for this app. | | |
| 10 | Rolling back a release has never been done for this app. | | |
| 11 | There is no alert that reaches a named person when the app is down or erroring. | | |
| 12 | Nobody is named to respond in the first 48 hours after launch. | | |
| 13 | An AI, SMS or other paid feature has no hard spend cap in code. | | |
| 14 | Payments are switched on but a verified webhook is not the only thing that changes a plan. | | |
| 15 | Legal pages required by the catalogue are missing or still marked `NEEDS LEGAL REVIEW`. | | |
| 16 | Email is sent from the app's domain without SPF, DKIM and DMARC set. | | |
| 17 | A step in `spec/MANUAL-STEPS.md` is not confirmed done. | | |
| 18 | A control FAIL has been accepted as a risk without a named owner and a review date. | | |
| 19 | The app handles a stop-case data type (children, health, identity documents, precise location, money held for others) without the specialist review recorded. | | |
| 20 | The release cannot be traced to a commit that passed the gates. | | |

## Controls

PASS, FAIL, BLOCKED or N/A, with evidence and date. Fill in the paths each control covers; evidence older than the last commit touching those paths is BLOCKED.

| Area | Control | Paths covered | Result | Evidence | Date |
|---|---|---|---|---|---|
| Gates | All Definition of Done commands on release commit | | | | |
| Security | Security audit report at spec/evidence/security-audit.md, no open critical/high | | | | |
| Access | Second-account test: cannot read or change other users' data | | | | |
| Secrets | Prod separate from preview/dev; none in repo, bundle, logs | | | | |
| Targets | Speed and uptime targets measured against 20 | | | | |
| Load | Load test at expected peak (required with strict launch) | | | | |
| Backup | Restore drill done, time recorded | | | | |
| Rollback | Rollback rehearsed | | | | |
| Alerts | Test alert reached a named person | | | | |
| Spend | Hard caps in code for AI and paid features; spend alert tested | | | | |
| Payments | Webhook-only plan changes; test-mode purchase and refund | | | | |
| Email | SPF, DKIM, DMARC pass | | | | |
| Legal | Required pages live and reviewed | | | | |
| Accessibility | Automated check passes; keyboard walk-through done | | | | |
| Manual steps | Every MANUAL-STEPS line confirmed | | | | |
| Support | Responder named for first 48 hours; support channel live | | | | |


## Accepted risks

Control FAILs only. Never a no-go condition.

| Risk | Why accepted | Owner | Review by |
|---|---|---|---|

## Decision

- Agent's recommendation: GO / GO WITH ACCEPTED RISKS / NO-GO
- Blockers (if NO-GO):
- Owner decision and signature: ______________________ Date: ________
