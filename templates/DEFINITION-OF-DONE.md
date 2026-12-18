# Definition of Done

A task or phase is done only when every line below is RUN with its result line saved in `spec/evidence/phase-N.md`, or N/A with a reason.

## Every task

- [ ] NOT RUN — Code matches the accepted spec files it touches. No accepted file was edited.
- [ ] NOT RUN — Every acceptance criterion in scope has a test, and it passes.
- [ ] NOT RUN — Each role that must be refused was tested and refused.
- [ ] NOT RUN — Every gate command in spec/27-conventions.md passes.
- [ ] NOT RUN — Unit and integration tests pass against a real database.
- [ ] NOT RUN — Dependency licence and advisory checks pass.
- [ ] NOT RUN — No secret, token or personal data in code, logs or the browser bundle.
- [ ] NOT RUN — New config values are listed in the environments map.

## Every phase, as well

- [ ] NOT RUN — End-to-end tests for the phase's journeys pass against a running build.
- [ ] NOT RUN — The owner acceptance steps for this phase were run as Playwright tests against a running build, with screenshots or traces saved and their paths listed.
- [ ] NOT RUN — AI evals pass their mark (if the phase touches an AI feature).
- [ ] NOT RUN — SESSION-STATE.md updated with evidence and next action.
- [ ] NOT RUN — The owner has been told exactly what to click to see it working.

The owner's own pass of the acceptance script is recorded in `spec/29-acceptance-results.md`. The agent writes PASSED there only when quoting an owner message that says the phase passed, and the next phase does not start until it says PASSED.
