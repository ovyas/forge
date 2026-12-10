---
id:          # sequential number or slug, matching house convention
title:       # what ships, in a few words
status:      # proposed | accepted | shipped
ticket:      # link, if work is tracked outside the repo
decision:    # link to the Decision Record this implements
created:     # YYYY-MM-DD
---

<!--
Forge's default handoff template.

This is the shape handed to a coding agent. Its sections exist to satisfy the
nine Ready-for-Agent checks, so a spec written into it should pass the contract
by construction rather than by luck.

Adapt it: copy to .forge/template.md and change it there, so the project owns
its own template rather than inheriting Forge's. Keep the fields even where you
rename the headings — each one is load-bearing for a check, noted below.

Delete these comments in a real spec.
-->

## Problem

Why this exists. Trace to the signal, the delta, or the decision rather than
restating the request. One or two paragraphs.

## Current behavior

What the code does today — each claim cited to `path/file.ts:142`, a function
name, or a test name, and marked **observed** (you read it) or **inferred** (you
reasoned about it). From `/forge:delta`, where the project has existing code in
this area. Write `none — new surface` if there is nothing to read.

<!-- Check 5 (touch surface) leans on this. Everything downstream treats it as fact. -->

## Required behavior

What must be true when this is done. Behavior, not implementation — say what
the product does, not how the system is built.

## Non-goals

What this must **not** change. Not scope: things a reasonable implementer might
otherwise touch and should leave alone.

<!-- Check 4. The highest-leverage defence against agent scope creep, and the field most often left blank. -->

## Touch surface

The modules, services, endpoints or screens in play. `unknown` is a legitimate
answer and converts this spec into a spike — different work, different review.

<!-- Check 5. -->

## States

Every state this must handle, each with a durable id:

- `results-list.empty` — …
- `results-list.loading` — …
- `export.over-limit` — … and what happens *at* the limit

Record deliberate exclusions rather than leaving them silent:
`offline — not applicable, admin-only screen behind VPN`.

<!-- Feeds the criteria below. A state with neither a criterion nor an exclusion is the commonest gap. -->

## Acceptance criteria

One per state and per behavior, each naming the observable that proves it.

- [ ] WHEN `<trigger>` THE SYSTEM SHALL `<response>`
- [ ] WHILE `<state>` THE SYSTEM SHALL `<response>`
- [ ] IF `<condition>` THEN THE SYSTEM SHALL `<response>`

House format is fine where its criteria already name their observable. No
"should", "appropriately", "gracefully", "as expected" — each defers a decision
to whoever implements it, which in an agent-built system means to nobody.

<!-- Checks 1 and 2. Check 2 is the real requirement; EARS is the reliable route to it. -->

## Verification

Which tests prove this, and the command that runs them locally.

<!-- Check 6. An agent that cannot verify its own work hands you unverified work. -->

## Standards

The constitution this inherits — coding conventions, design system, security
and data-handling rules — referenced, never restated. Declare any provisional
component as provisional.

<!-- Check 7. Three legal states: inherits, provisional-and-declared, or undeclared (fails). -->

## Rollback

How this gets turned off if it is wrong. A flag, a revert, a migration-down.

<!-- Check 8. Agent-built work ships faster than human judgement about it arrives. -->

## Traceability

Story → Unit → Intent → Decision Record → signal ids.

<!-- Check 9. What lets Reconcile ask whether what shipped is what the evidence asked for. -->

## Open questions

Each resolved, or carrying an owner and a date. Empty is the goal.

<!-- Check 3. An agent treats silence as permission to invent. -->

## Outcome

*Filled in after shipping.* What shipped, what it cost, what was learned, what
was wrong — including where this spec was wrong. Reconcile's input, and the
loop's memory.
