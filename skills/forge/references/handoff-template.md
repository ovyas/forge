# The Handoff Template

The spec pack is what reaches the coding agent. A template is the **shape** of
that handoff: which sections exist, which fields are required, what order they
come in.

This is distinct from the Ready-for-Agent contract, and both are needed:

- The **template** is the shape. It catches *"there is no Non-goals section."*
- The **contract** is the quality bar. It catches *"criterion 3 can't be verified."*

A template with no contract gives you well-formed specs that still can't be
executed. A contract with no template gives you a judgement with nothing
concrete to point at, which is why audits against principles alone read as
vague. Audit against both.

## Precedence

Find the template in force before auditing or authoring. Three sources, in
order, and **say which one you used** — the reader needs to know what standard
was applied.

**1. Explicit.** A template the project maintains. Look for:

- `.forge/template.md` — Forge's own convention, if the project adopted one
- `docs/templates/spec.md`, `docs/spec-template.md`, `TEMPLATE.md` inside a
  spec directory
- `.github/ISSUE_TEMPLATE/` — if the handoff is a ticket rather than a file
- Anything the project's constitution points at as the spec format

**2. Inferred.** No template file, but existing specs clearly share a shape.
Read two or three recent ones and take the structural intersection — the
sections they all have, in the order they all use. Treat that as the template
and say that you inferred it. Do not infer from one example; one spec is a
document, not a convention.

**3. Forge's default**, below. Used only when a project has neither a template
nor enough existing specs to infer one.

An inferred or explicit template always wins. Forge's default is a starting
point for projects with nothing, not a standard to impose on projects that
already work. See `conventions.md` — the same rule, one level down.

## What to do when the house template is thinner than the contract

Common, and it is not a conflict. A project's template may have no Non-goals
section, no rollback plan, no traceability line. The template is what the
project asks for; the contract is what an agent needs.

So: **audit against the template for shape, against the contract for
executability, and report gaps in the contract as gaps rather than as template
violations.** A missing Non-goals section in a project whose template never had
one is a finding about the template, not about the spec's author — say so that
way, and offer the section rather than marking the spec non-compliant.

If the same contract gap appears across several specs, that is a template
problem worth raising once instead of repeating per spec.

## Forge's default template

Minimal shape that satisfies the nine contract checks, plus a current-behavior
section for the delta and an outcome section for Reconcile. Adapt the headings
to house style; keep the fields.

```markdown
---
id:            <sequential or slug, matching house convention>
title:         <what ships, in a few words>
status:        proposed | accepted | shipped
ticket:        <link, if the project tracks work outside the repo>
decision:      <link to the Decision Record this implements>
created:       <date>
---

## Problem

Why this exists, in a paragraph. Traces to the signal or the decision rather
than restating the request.

## Current behavior

What the code does today, cited to `file.ts:142`, a function, or a test name.
Each claim marked observed or inferred. From `/forge:delta`, where the
project has existing code in the area.

## Required behavior

What must be true when this is done. Behavior, not implementation.

## Non-goals

What this must not change. Not scope — things a reasonable implementer might
otherwise touch and should leave alone.

## Touch surface

Modules, services, endpoints or screens in play. "Unknown" is legitimate and
converts this into a spike.

## States

The enumerated state inventory, each with a durable id (`results-list.empty`).
Deliberate exclusions recorded, not left silent.

## Acceptance criteria

One per state and per behavior, each naming the observable that proves it.
EARS by default; house format where its criteria already pass check 2.

## Verification

Which tests prove this, and the command that runs them locally.

## Standards

The constitution this inherits — coding conventions, design system, security
rules — referenced, never restated. Provisional components declared as such.

## Rollback

How this gets turned off if it is wrong.

## Traceability

Story → Unit → Intent → Decision Record → signal ids.

## Open questions

Resolved, or each carrying an owner and a date. Empty is the goal.

## Outcome

*Filled in after shipping.* What shipped, what it cost, what was learned, what
was wrong. This is Reconcile's input and the loop's memory.
```

## Adopting it

If a project has no template and wants one, write this to `.forge/template.md`
and adapt it there rather than carrying Forge's copy around. From then on it is
an explicit template — source 1, not source 3 — and the project owns it.

Do not write a template into a project that already has one, and do not write
one as a side effect of an audit. Offer it; let a human decide.
