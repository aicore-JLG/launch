# Sizes

Size the pack to the app. Ask these five questions in Plan step 1.

1. Will people outside your team use it? (yes / no)
2. Does it take money, or hold anyone's personal data? (yes / no)
3. Does it call an AI model, send email or SMS, or connect to other services? (yes / no)
4. Would an hour of downtime cost you customers or money? (yes / no)
5. Will more than about 1,000 people use it in the first year? (yes / no)

| Size | When | Files |
|---|---|---|
| Small | All five answers no (an internal tool or prototype) | The 10 files marked ★ in the catalogue. Definition of done and conventions are sections of AGENTS.md. |
| Business | Any yes | Every CORE file, plus each CONDITIONAL file whose condition is true. |

**Strict launch** is on when question 2 or 4 is yes. It changes the launch checks, not the files: the load test is required and cannot be accepted as a risk. With strict launch off, a Business app may accept the load test as a risk in writing.

At launch a Small app fills only the launch record's no-go screen, with conditions 9–12 N/A.

The size and strict launch can only go up during a project, never down, unless the user says so and the reason is written in `spec/00-tier.md`.
