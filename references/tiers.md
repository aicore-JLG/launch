# Tiers

Size the pack to the app. Ask these five questions in Plan step 1.

1. Will people outside your team use it? (yes / no)
2. Does it take money, or hold anyone's personal data? (yes / no)
3. Does it call an AI model, send email or SMS, or connect to other services? (yes / no)
4. Would an hour of downtime cost you customers or money? (yes / no)
5. Will more than about 1,000 people use it in the first year? (yes / no)

| Tier | When | What the pack needs |
|---|---|---|
| A — Business-critical | Any yes to 2 or 4 | Every CORE file, every CONDITIONAL file whose condition is true, the full launch record |
| B — Standard | Yes to 1, 3 or 5, and no to 2 and 4 | Every CORE file; CONDITIONAL files whose condition is true; full launch record; the load test may be accepted as a risk in writing |
| C — Internal tool or prototype | All no | The 10 files marked ★ in the catalogue (definition of done and conventions as sections of AGENTS.md); the launch record's no-go screen, with conditions 9–12 N/A |

A tier can only go up during a project, never down, unless the user says so and the reason is written in `spec/00-tier.md`.
