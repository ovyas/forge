---
description: Turn a decision into a spec an agent can execute, or audit an existing spec against the Ready-for-Agent contract. Stage 4 of the loop.
argument-hint: [--audit <path to spec>] or [--pass shape|spec]
---

Run Define. $ARGUMENTS

Define converts a verdict into instructions an agent can execute without
asking a question. Two modes.

## Audit mode — `--audit <path>`

Read an existing spec critically and report what would stop an agent executing
it, or stop a human knowing whether it's done.

This is the mode to reach for on a project that already writes specs. It
doesn't require a charter, a decision record, or anything else from Forge —
point it at a file and it works.

1. Read the project's conventions first, per `references/conventions.md`, plus
   two or three sibling specs. You can't tell a gap from a house convention
   without knowing the house format.
2. Invoke `forge:spec` via the Agent tool (`subagent_type: "forge:spec"`) in
   audit mode, passing the spec path, the sibling examples, and the
   constitution's location.
3. Present the findings ranked by cost of being wrong — see the order in
   `references/rfa-contract.md`. Lead with the one that matters most, not with
   check 1.

**Report, don't edit.** The agent has no write tools, and you shouldn't apply
findings either unless asked. Offer to, separately, after the user has read
them.

Say plainly when a spec is good. Two real findings on a solid spec is a better
outcome than nine manufactured ones, and padding an audit destroys its
credibility for the next one.

## Author mode — the default

Produce a spec from what the earlier stages established.

**Before starting**, read the decision record for the verdict and the success
metric, and the delta for current behavior and blast radius. If there's no
verdict, stop and say so — specifying something nobody decided to build is how
you get a spec for work that gets cancelled. If there's no delta and the
project has existing code in the area, run `/forge:delta` first; writing a spec
without reading the system is the gap this framework exists to close.

**Pass one: shape.** Enumerate the states per
`references/state-inventory.md`, with durable IDs. This comes before any
criteria. Record deliberate exclusions rather than leaving them silent.

Also settle: the journeys and their failure paths, non-functional
requirements, non-goals, and the constraint envelope. Stay above
implementation — what the product does and must never do, not how the system
is built.

**Pass two: specify.** Decompose into units and stories if the project has
that notion, divided by journey rather than by data model. Write criteria from
the states. Then run the nine checks in `references/rfa-contract.md` and report
which pass.

`--pass shape` or `--pass spec` runs one pass alone.

**The prototype pass is not built yet.** It belongs between shape and specify —
a wireframe published for editing, then a clickable prototype once the state
inventory is agreed. Until it exists, say so rather than skipping silently: the
states get enumerated but nobody looks at them, which is where the missing ones
usually surface.

## Where it goes

The project's own spec directory and format if it has one, per
`references/conventions.md`. Match the numbering, the frontmatter, the criteria
style. `.forge/<slug>/` only when the project has no convention.

Never create a parallel spec next to a project's existing one. If what Forge
produced doesn't fit the house format, that's a finding to raise, not a reason
to add a second format.

## Exit condition

Every story passes all nine checks, and every state in the inventory has a
criterion or a recorded exclusion. Pass or fail — no partial credit, and don't
report a pass you didn't verify.

## Then stop

Say what passed, what didn't, and what the next step is. Don't implement
anything. Don't assign anything — that's stage 5, and it doesn't exist yet.

## What not to do

Don't write implementation. Don't choose an architecture. Don't estimate. Don't
convert a project's working acceptance criteria into EARS for the sake of it —
check 2 is the requirement, and criteria that already name their observable
pass it.
