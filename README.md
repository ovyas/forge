# Forge

Forge is a Claude Code plugin that helps you work out what to build, decide
whether to build it, and then write it down precisely enough to hand to a
coding agent.

It stops at the handoff. Forge doesn't write your code.

## Why I built it

Every spec-driven tool I tried starts after the hard part. Kiro opens at
`requirements.md`. GitHub's Spec Kit opens at `/specify`. AWS's AI-DLC takes
"business intent" as an input you already have. They're all good at turning a
decision into working software, and none of them help you make the decision.

That's backwards from how the work actually goes. In a real team the question
isn't "how do I specify this," it's "should we do this at all, and how would we
know?" The evidence that would answer it is sitting in Productboard, in Linear,
in support tickets and sales calls, and none of those tools look at it.

The second gap bothered me more. Nobody reads the code before deciding. So you
get specs for things the product already does, or "bugs" that turn out to be
missing features nobody ever built, or a two-line fix that quietly breaks three
other callers. Reading the system first is cheap and almost nobody does it.

So Forge covers the part before the spec, and emits what the spec-driven tools
already expect.

## What it does

Six stages. Most asks don't run all of them.

1. **Frame** — triage the request. What's being decided, by whom, and how much
   process does it deserve?
2. **Ground** — find out what's true. Three lanes: customer signals, the market,
   and what the code does today.
3. **Decide** — make the call and write it down, including what would have made
   it a no.
4. **Define** — shape it, prototype it, then specify it as stories with
   acceptance criteria an agent can't misread.
5. **Assign** — hand it off. Tickets, or a local work queue.
6. **Reconcile** — after it ships, check whether the thing you predicted
   actually happened.

A bug fix and a new product line shouldn't cost the same. Frame picks one of
three routes:

- **Trace** — bugs, regressions, compliance work. The right behavior is already
  settled, so there's no case to argue. Read the code, write the criteria, go.
- **Weigh** — enhancements, performance, tech debt. The capability exists; the
  question is whether this change to it earns a slot.
- **Full** — new capabilities and new products. Nothing is settled and the
  evidence is outside the building. Everything runs.

Define and the acceptance criteria are the same on all three. The judgement
work flexes; the specification work doesn't. A bug handed to an agent needs
criteria just as badly as a feature does, arguably more, because nobody is
watching it closely.

## Goals

- Make the decision explicit, recorded, and owned by a named person, so that
  six months later you can tell why you built something.
- Keep "no" available. A request that gets closed without being built is a
  good outcome, and Forge counts those.
- Read the system before specifying changes to it.
- Produce specs a coding agent can execute without asking a question, because
  an agent that has to guess produces confident, plausible, wrong work.
- Stay proportionate. If this framework makes a CSV escaping bug feel like a
  product launch, it has failed and you should stop using it.

## What it isn't

- **Not a coding tool.** Forge stops at a ticket or a work queue.
  Implementation belongs to Claude Code, or Kiro, or your team.
- **Not project management.** No boards, no estimates, no velocity.
- **Not a replacement for AI-DLC, Kiro, or Spec Kit.** It runs before them and
  emits what their intake already reads. If your team has standardized on one
  of those, keep it.
- **Not a research report generator.** Forge started as a product-strategy
  research skill and that part still works, but it's now one lane of one stage
  rather than the point.
- **Not an approval workflow.** The gate at Decide is a record, not a
  permission system.

## Status

Version `0.1.0`. Be skeptical.

**What works today.** The research engine: company and strategy context,
product audit, competitive landscape, market trends, market sizing per
opportunity, and a five-risk assessment weighted by company stage. It runs in
two modes, Blackbox (public sources only) and Grounded (your internal
materials as source of truth), and tags every claim with where it came from.
Sourcing is free and ToS-safe throughout: official filings and public pages,
never scraped or paywalled data.

In the six-stage model above, that's Ground's market lane plus most of Decide.

**Also working.** Frame, Decide, and the system lane.

- `/forge:frame` triages a request, picks a route, names who decides, writes a
  charter.
- `/forge:delta` points Forge at your codebase and reports what it does today
  versus what the request needs, with file-level citations, a blast-radius
  read, and explicit unknowns. The agent behind it has no write tools, so it
  can't modify the code it reads.
- `/forge:decide` builds the case at whatever depth the route calls for, works
  six gate questions adversarially, and records a verdict along with the
  condition that would have made it a no.
- `/forge:define` turns a verdict into a spec, or audits one you already have.
  `--audit <path>` is the useful one if you already write specs: it reads the
  spec and its siblings, works nine checks, and reports what would stop an
  agent executing it — unverifiable criteria, missing states, absent non-goals.
  It reports and never edits.

If your project already has a spec directory, decision records, and a
numbering scheme, Forge uses yours. It reads a couple of your existing specs,
works out the format, and writes in it — including your identity scheme and
your acceptance-criteria style. The one rule it holds to is not becoming
another document: a project with a stated order of precedence between its docs
doesn't need a competitor to it, so the delta goes into your spec's problem
section and the verdict into your decision-record directory.

Only when a project has nothing does Forge use its own layout, `.forge/<slug>/`
in the repo, so the records are reviewable in a pull request next to the change
they justify.

**What doesn't exist yet.** Ground's signal lane, Define's prototype pass,
Assign, Reconcile. Three of the eight commands. See [ROADMAP.md](ROADMAP.md) for the build order.

So the judgement half of the loop runs today. The definition half, the part
that produces specs for coding agents, isn't built.

## Setup

Install from this repo:

```
/plugin marketplace add ovyas/forge
/plugin install forge@uncommon
```

Check it loaded:

```
/plugin
claude plugin details forge
```

`details` also shows the token cost, which is worth knowing: Forge adds about
650 tokens to every session whether you use it or not.

To work on Forge itself, point Claude Code at a local checkout:

```
git clone git@github.com:ovyas/forge.git
claude plugin marketplace add ./forge
claude plugin install forge@uncommon
```

Or load it for one session without installing anything:

```
claude --plugin-dir ./forge
```

## Using it

You don't need the commands. Ask in plain language and the skill fires:

```
is there a real market for an audit-log export feature?
what does the billing module actually do today?
where should this product expand next?
```

The commands are for when you want to enter at a specific point, or resume
work from a previous session.

| Command | Stage | | |
|---|---|---|---|
| `/forge:frame` | 1 | Triage, pick a route, name who decides | **works** |
| `/forge:ground` | 2 | Gather evidence across the three lanes | planned |
| `/forge:decide` | 3 | Build the case, record the verdict | **works** |
| `/forge:define` | 4 | Author a spec, or audit one against the contract | **works** |
| `/forge:assign` | 5 | Hand off to tickets or a queue | planned |
| `/forge:reconcile` | 6 | Did what we predicted happen? | planned |
| `/forge:research` | 2 | Verify a claim, or explore an idea | **works** |
| `/forge:delta` | 2 | What the code does now vs. what it needs to do | **works** |

Eight commands, not eighteen. An earlier draft had one per activity, which was
unlearnable. These are the points you'd actually want to jump to.

`/forge:research` has two modes. Give it a claim and it looks for evidence for
or against. Give it an idea and it maps the space instead, then tells you
whether it's worth taking further. It's allowed to say no, and it should.

## Credit where it's due

Forge borrows a lot. [AWS AI-DLC](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
for the idea that AI should propose and humans validate, and for the
Intent/Unit/Story vocabulary. [Kiro](https://kiro.dev/docs/specs/) for EARS
notation, which is the single most useful thing I've imported: acceptance
criteria in the form `WHEN <trigger> THE SYSTEM SHALL <response>`, one behavior
per line, so there's nothing for an agent to reinterpret.
[Spec Kit](https://github.com/github/spec-kit) for the constitution — project
principles written once and inherited everywhere.
[BMAD](https://github.com/bmad-code-org/BMAD-METHOD) for role-specialized
agents with real handoff contracts.

The four product risks are [Marty Cagan's](https://www.svpg.com/four-big-risks/).
The PR-FAQ is Amazon's.

## License

MIT
