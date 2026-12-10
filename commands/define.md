---
description: Turn a decision into a spec an agent can execute, or audit an existing spec against the Ready-for-Agent contract. Stage 4 of the loop.
argument-hint: [--audit <path>] [--template <path>] [--pass shape|spec]
---

Run Define. $ARGUMENTS

Define converts a verdict into instructions an agent can execute without
asking a question. Two modes.

## Choosing the template

The template decides what the audit measures against and what an authored spec
is shaped like, so **it is never resolved silently.** Both modes settle it
before doing anything else, and both state which template was used in their
output.

**Skip the prompt in exactly two cases:**

- `--template <path>` was given. Use it. Say so.
- `.forge/template.md` exists. The project has already adopted a template, and
  re-asking every run is the kind of friction that gets a tool switched off.
  Use it and say so.

**Otherwise ask, once per run,** via AskUserQuestion. Build the options from
what is actually present:

- **Forge's default** — `${CLAUDE_PLUGIN_ROOT}/skills/forge/templates/spec.md`.
  Fourteen sections, each mapped to a contract check. Always offered.
- **A template the project already maintains** — offer this first when you find
  one at `docs/templates/spec.md`, `TEMPLATE.md` in a spec directory, or
  wherever the constitution points. Name the path you found.
- **Infer from existing specs** — offer only when the project has two or more
  specs to read. Say that you will show the inferred shape for approval before
  using it.
- **Supply a path** — the user gives their own.

When auditing several specs in one run, ask once and reuse the answer. Do not
re-prompt per file.

After the choice, offer to persist it to `.forge/template.md` so the next run
needs no prompt — and make clear that adopting it means the project owns the
shape from then on, rather than inheriting Forge's. Never write it without
being asked.

If the session cannot prompt — headless, or a `-p` run — fall back to the
resolution order in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/handoff-template.md` (supplied, then adopted, then
project-maintained, then Forge's default) and **state prominently that the
template was auto-selected and which one**, so a reader knows the choice was
not confirmed.

## Audit mode — `--audit <path>`

Read an existing spec critically and report what would stop an agent executing
it, or stop a human knowing whether it's done.

This is the mode to reach for on a project that already writes specs. It
doesn't require a charter, a decision record, or anything else from Forge —
point it at a file and it works.

1. Read the project's conventions, per `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md`.
2. **Resolve the template — asking, not guessing.** See *Choosing the
   template* below. The template decides what the audit judges against, so it
   is never picked silently.
3. Invoke `forge:spec` via the Agent tool (`subagent_type: "forge:spec"`) in
   audit mode, passing the spec path, the resolved template and its source,
   the sibling examples, and the constitution's location.
4. Present the findings ranked by cost of being wrong — see the order in
   `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/rfa-contract.md`. Lead with the one that matters most, not with
   check 1.

**The audit has two referents and they answer different questions.** The
template is the shape: *is a required section missing?* The contract is the
quality bar: *could an agent execute what's here?* Report them distinctly. A
spec can match the template perfectly and still fail the contract, and that is
the more common case.

Where the house template is thinner than the contract — no Non-goals section,
no rollback line — report the gap against the contract and say the template
never asked for it. That is a finding about the template, not about whoever
wrote the spec, and if it recurs across specs it is worth raising once rather
than repeating.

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

**Pass one: shape.** Resolve the template first, then enumerate the states per
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/state-inventory.md`, with durable IDs. This comes before any
criteria. Record deliberate exclusions rather than leaving them silent.

Also settle: the journeys and their failure paths, non-functional
requirements, non-goals, and the constraint envelope. Stay above
implementation — what the product does and must never do, not how the system
is built.

**Pass two: specify.** Decompose into units and stories if the project has
that notion, divided by journey rather than by data model. Write criteria from
the states. Then run the nine checks in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/rfa-contract.md` and report
which pass.

`--pass shape` or `--pass spec` runs one pass alone.

**The prototype pass is not built yet.** It belongs between shape and specify —
a wireframe published for editing, then a clickable prototype once the state
inventory is agreed. Until it exists, say so rather than skipping silently: the
states get enumerated but nobody looks at them, which is where the missing ones
usually surface.

## Where it goes, and in what shape

The project's own spec directory and format if it has one, per
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md`. Match the numbering, the frontmatter, the criteria
style. `.forge/<slug>/` only when the project has no convention.

**Author into the chosen template** — settle it first, per *Choosing the
template* above, including the prompt. Read Forge's default from
`${CLAUDE_PLUGIN_ROOT}/skills/forge/templates/spec.md` rather than
reconstructing it; its fourteen sections exist to satisfy the nine contract
checks, so a spec written into it passes the contract by construction rather
than by luck.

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
