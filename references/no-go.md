# No-go conditions

Any applicable condition that is TRUE means NO-GO, whatever else passes. Record each as TRUE, FALSE, NOT CHECKED, or N/A (only where the size or a missing feature allows it, with the reason). NOT CHECKED counts as TRUE. No-go conditions can never be accepted as risks.

For a Small app, conditions 9–12 are N/A. Conditions 13–16 are N/A when the app has no such feature.

1. The spec pack was never accepted, or code was built against a spec file changed after acceptance without a new acceptance.
2. A critical user journey from the owner acceptance script has not been walked through on the build being released.
3. Any Definition of Done gate is failing or `NOT RUN` on the release build.
4. Evidence for a control is older than the last change to the code it covers.
5. An open critical or high finding from the security audit.
6. A user can read or change another user's record (tested with a second account).
7. A secret is in the repo, the browser bundle, or the logs.
8. Production uses the same secrets or database as preview or development.
9. Restoring from backup has never been done for this app.
10. Rolling back a release has never been done for this app.
11. There is no alert that reaches a named person when the app is down or erroring.
12. Nobody is named to respond in the first 48 hours after launch.
13. An AI, SMS or other paid feature has no hard spend cap in code.
14. Payments are switched on but a verified webhook is not the only thing that changes a plan.
15. Legal pages required by the catalogue are missing or still marked `NEEDS LEGAL REVIEW`.
16. Email is sent from the app's domain without SPF, DKIM and DMARC set.
17. A step in `spec/MANUAL-STEPS.md` is not confirmed done.
18. A control FAIL has been accepted as a risk without a named owner and a review date.
19. The app handles a stop-case data type (children, health, identity documents, precise location, money held for others) without the specialist review recorded.
20. The release cannot be traced to a commit that passed the gates.
