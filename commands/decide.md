---
description: Build the case and record the verdict — go, no-go, or de-risk first. Stage 3 of the loop.
argument-hint: [--case-only]
---

Run Decide. $ARGUMENTS

Decide turns evidence into a recorded verdict that a named person owns. Two
passes in one stage: build the case, then rule on it. They're one stage
because they're one act — the case exists to be ruled on.

With `--case-only`, do the first pass and stop. Useful when the decider isn't
available and you want the case circulated first.

## Before starting

Read `.forge/conventions.md` first if it exists — it says where this project
keeps decision records and in what format. If it doesn't exist, detect per
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md` before writing anything.

Read the charter for the route, the decider, and the reversibility rating. If there's no charter, run Frame first — Decide without a
route doesn't know how much process to apply, and without a named decider it
produces a document rather than a decision.

Read whatever Ground produced into the same directory: `delta.md` from the
system lane, research findings from the market lane. The delta is the
feasibility input on Weigh and Full, and if it flagged a re-route, resolve that
before building a case on the old route.

If the evidence is thin, say so rather than compensating with confident prose.
A case built on gaps should show its gaps.

## Pass one: the case

Scale this to the route. See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/decision-record.md`.

**Trace** — skip the case. A defect doesn't need a business case. Go to the
severity call.

**Weigh** — short: the problem, who it's affecting and how much, the cost of
not doing it, and what this displaces on the roadmap.

**Full** — the full case: sized per `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/market-sizing.md`, the four
product risks each with a named owner, and a PR-FAQ written *before* the
verdict. If the press release can't be written without hedging, that's a
finding about the case, not a writing problem — report it.

## Pass two: the verdict

Work the six gate questions in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/risk-framework.md` — focus cost,
milestone structure, downside survivability, competitive window, and on Full
also capital fit and narrative fit. Ask them adversarially, as someone looking
for the reason not to do this. A gate that only ever produces "go" isn't one.

Then get a verdict from the decider. Three legal answers:

- **Go** — requires a success metric and its current baseline. Without a
  baseline Reconcile has nothing to measure.
- **No-go** — a successful outcome. Record it so the same request doesn't
  drift back in three months with the same evidence.
- **De-risk first** — name the specific experiment and the result that would
  flip the answer. "More research" doesn't qualify.

Use AskUserQuestion for the verdict rather than inferring it from the
conversation's tone.

## The no-go condition

Before recording a go, ask what would have made this a no, and write the
answer down. If nobody can state it, say plainly that the gate didn't happen —
a meeting that ratifies a decision already made is not a gate. This is the
field people skip and the one that makes the rest honest.

## Record it

Write the verdict where this project keeps decision records — its own
directory and format if it has one, `.forge/<slug>/decision-record.md` if not.
In the house format, keep every required field from
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/decision-record.md`: date, decider, verdict, the no-go condition,
four risks with owners, the gate questions, success metric and baseline on go,
named dissent, revisit triggers, and links to the evidence.

If the house format has no place for the no-go condition, add it rather than
dropping it. That is the one field worth extending a convention for — a
decision record without it cannot be checked later, and Reconcile has nothing
to compare against.

Record dissent by name and position. "Some concern about timeline" is weather;
"the engineering lead thinks the migration is a quarter, not a sprint" is
dissent, and it's the most valuable line in the file when the migration takes
a quarter.

## Then stop

Report the verdict, who owns it, and the no-go condition. On a go or a
de-risked go, the next stage is `/forge:define`. On a no-go, stop — don't
offer to revisit it, the revisit triggers are in the record.

## What not to do

Don't argue the user into a verdict. Don't soften a no-go into a maybe. Don't
record a go you inferred from enthusiasm rather than heard. And don't skip the
case to get to the verdict faster on Full — the case is what the verdict rules
on.
