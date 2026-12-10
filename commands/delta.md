---
description: Read the codebase and report what it does today versus what the request needs. Ground's system lane — runs standalone or in the loop.
argument-hint: [what to look at, and optionally --repo <path>]
---

Survey the codebase for: $ARGUMENTS

## Where the codebase is

Forge gets pointed at a repository here. Resolve it in this order:

1. `--repo <path>` if given
2. `repo:` in `charter.md`, if a charter exists for this request
3. The session's working directory, if it's inside a git repository

If none of those resolve, ask for a path rather than guessing. If the session
is in a repo but the request is clearly about a different one, say so and ask.

Once resolved, record it in `charter.md` as `repo:` so later stages don't ask
again. If there's no charter yet, note the path in your output so Frame can
pick it up.

## What to survey

If arguments name an area, start there. If a charter exists, use its restated
request. If neither, ask what to look at — surveying a whole codebase with no
question produces a tour, not a delta.

This command is useful with no loop around it. "What does the billing module
actually do?" is a legitimate standalone question and doesn't need a charter,
a route, or a decider. Answer it and stop.

## Running it

Invoke `forge:surveyor` via the Agent tool (`subagent_type: "forge:surveyor"`),
passing the resolved repository path, the request, and the charter's route if
there is one. The route changes depth, not method:

- **Trace** — go deep on the specific path. The delta becomes the spec, so
  precision matters more than breadth
- **Weigh** — cover the capability and its callers. Blast radius is usually
  the deciding input for whether this earns a slot
- **Full** — survey the surface the new capability would attach to. Skip
  entirely if there's no existing system

The surveyor is read-only by construction — it has no Write or Edit tools, so
it cannot modify the codebase it reads. Persist its output yourself.

## Writing it

Where it goes depends on the project's conventions — read
`.forge/conventions.md` if it exists, or detect per
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md`.

- **Project has a spec convention** — the delta belongs *in* the house spec,
  usually under its problem or design section. A statement of current behavior
  is exactly what those sections are for, and a separate delta file would be
  the extra document `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md` warns about.
- **No convention** — write `.forge/<slug>/delta.md`.

Keep the five fields from `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/delta-statement.md`: Today, Asked, Delta,
Blast radius, Unknowns. Preserve every citation the surveyor returned, and
preserve the observed/inferred marking. Do not tidy an inference into a
statement of fact — that marking is the point.

## Presenting it

Lead with anything that changes the route. If the surveyor found that current
behavior is intentional, or that the capability already exists, or that the
change touches other callers, that's the headline — not the delta.

Then the delta itself, then unknowns. If an unknown needs a human, name who
and what to ask. If it needs a spike, say what the spike would resolve.

If a re-route is warranted, say so and recommend it. Don't silently rewrite
the charter — a request filed as a bug that turns out to be a feature is
information worth keeping, so a re-route records what changed and why rather
than overwriting the original call.

Where the project keeps an outcome or retro section on shipped specs, note
anything the survey found that belongs there. A project already practising
that is doing Reconcile, and the delta is often where the evidence for it
surfaces first.

## Then stop

Say what the next stage is: `/forge:decide` on Weigh and Full, or straight to
Define on Trace once that exists. Don't run it.

## What not to do

Don't fix anything, even something trivial and obviously broken. Don't propose
an architecture. Don't report unrelated problems you noticed along the way —
dead code and missing coverage are real but they're not this request, and
including them buries the finding somebody needs.

Don't claim full coverage of a large codebase. Say what you surveyed and what
you skipped.
