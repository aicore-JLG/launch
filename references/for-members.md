# For members

Read this once. Your agent reads `SKILL.md`, not this page.

## The idea

You do not write the code. You decide what the app is, who it is for, who can see what, and what "working" looks like. The agent writes those decisions down, you approve them, and only then does it build, one phase at a time, showing you each phase working before it moves on.

## What to say

| You want to | Say |
|---|---|
| Start a new app | "Run launch. Plan a new app: <two or three sentences about it>." |
| See what is missing | "Run launch check." |
| Approve the plan (after the check shows nothing left) | "I accept the spec pack." If you use the security-audit skill too: "I accept the spec pack, including spec/DECISIONS.md." |
| Build the next part | "Build phase 0." then 1, 2… Before each new phase, try the last one yourself and tell the agent "Phase N passed" or what went wrong. |
| Change your mind about something | "I want to change <thing>." The agent writes a change request; you accept it before it builds. |
| Get ready to go live | First "Build the launch-readiness phase.", then "Run launch. Are we ready to go live?" |

## What you will be asked

About five questions to size the app, then rounds of up to eight questions with suggested answers. Pick a letter or say "use your default". The agent keeps asking rounds until nothing is missing or contradictory, then asks you to accept the plan. Anything you leave to the agent is listed in `spec/00-assumptions.md` so you can see what you did not choose.

## What you approve

You read these properly: the brief, the user stories, the screens and flows, who can see and change each record, the cost budget, the build plan, and the acceptance script. The agent's technical files (conventions, definition of done, AGENTS.md) are standard and you do not need to read them line by line.

## How you check the work

After each phase the agent tells you what to click. Follow the acceptance script for that phase yourself. If something is wrong, say what you saw. Never accept a phase because the agent says the tests pass: tests passing means the code was checked, not that it does what you wanted.

## What the agent will not do

Write code before you accept the plan. Invent your prices, your rules, or your legal position. Deploy, push, or change your domain. Say the app is "secure" or "ready" without evidence. Build for data about children, health, identity documents, precise location or money held for others until a specialist has reviewed it.

## Going live

The agent writes a launch record: every check with its evidence, and a list of 20 things that each stop a launch on their own. You sign the GO line. Nobody else can.
