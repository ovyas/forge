---
description: Triage a request — decide what's being decided, who decides it, and how much process it gets. Stage 1 of the loop.
argument-hint: [the request, in your own words]
---

Frame the following request: $ARGUMENTS

Frame classifies a request and assigns it an owner. It does not evaluate the
request — that's Ground and Decide. Keep this fast; if it takes more than a
minute or two on a small request, it costs more than it saves.

If no request was given, ask what they want to frame. Don't guess from
whatever was last discussed in the session.

## Triage

Work the three questions in `references/triage.md`:

1. Is the correct behavior already determined — by a promise, a spec, a
   regulation, a contract?
2. Does the uncertainty live in the system, or in the market?
3. If this ships and it's wrong, what does it cost to undo?

Infer the answers from the request where you can, and say what you inferred so
it can be corrected. Ask only what you genuinely can't tell. Question 1 is
usually answerable from the request's wording; question 3 usually needs the
user.

The first two questions give you a route — Trace, Weigh, or Full. The third
sets the weight. Watch for `committed, unvalidated` (a sales promise or exec
directive nobody validated): route it as Weigh, not Trace, and stamp the
charter `commitment precedes evidence`.

## Naming a decider

Ask who makes the call if it isn't obvious, and use AskUserQuestion rather than
leaving it blank. A charter with no decider produces work nobody acts on.

On Trace, the decider is usually whoever owns the affected area, and the
decision is a severity call rather than a go/no-go. On Full, it should be
someone who can actually fund or kill the work.

If the person asking is also the only possible decider, say so plainly rather
than recording a gate that can't fail. Suggest naming an advisor, a
co-founder, or whoever else can genuinely say no.

## Write the charter

Everything Forge produces for a request lives in one directory:
`.forge/<slug>/`, where `<slug>` is a short kebab-case name derived from the
request. The charter, the delta, the decision record, and later the spec pack
all go there. Keep it in the repository rather than outside it — these records
are meant to be reviewable in a pull request alongside the change they justify.

Write `.forge/<slug>/charter.md`:

- The request, restated in one sentence
- Who's deciding, and by when
- Route (Trace / Weigh / Full) and the reasoning in a line
- Reversibility: what it costs to undo if wrong
- Scope boundary — what this explicitly does not cover
- `repo:` — the path to the codebase this concerns. Default to the session's
  working directory if it's a git repository; ask if it isn't, and if the
  request is purely about a market or an idea with no code involved, write
  `repo: none`
- Mode: Blackbox or Grounded, if internal materials were supplied
- Any Tier 0 facts the user supplied that research won't find

If an existing `.forge/<slug>/` already matches this request, read it and ask
whether to update it rather than creating a near-duplicate.

## Then stop

Say which route it took, who's deciding, where the charter landed, and what
the next stage would be — `/forge:delta` on Trace, since a bug needs the
system lane and nothing else; `/forge:delta` then `/forge:decide` on Weigh;
`/forge:ground` on Full.

Do not run the next stage. Frame exists to make a routing decision explicit,
and rolling straight into research defeats that.

## What not to do

Don't start researching. Don't propose a solution. Don't estimate. If the
request is already well understood and obviously small, say so and suggest
skipping to `/forge:delta` rather than ceremonially producing a charter for a
typo fix.
