# Forge

**The stage before the spec.** Every AI-native development lifecycle —
AWS AI-DLC, GitHub Spec Kit, Kiro, BMAD — starts at *business intent already
granted*. None of them ask whether the thing is worth building, and none read
the system before deciding. Forge is the part that comes first: evidence to
case to judgement to a spec an agent can actually execute.

A Claude Code plugin.

> **Interim README.** Forge is mid-transition from a product-strategy research
> skill into the full framework described below. [What works today](#what-works-today)
> is explicit about which parts are built and which are designed. Expect this
> document to change.

## The gap

| | AI-DLC | Spec Kit | Kiro | BMAD | Forge |
|---|---|---|---|---|---|
| Live signal intake | — | — | — | — | **owns** |
| Market & competitive research | — | — | — | thin | **owns** |
| Business case & sizing | — | — | — | thin | **owns** |
| Go / no-go with a kill record | — | — | — | — | **owns** |
| Current-system delta analysis | partial | partial | partial | partial | **owns** |
| PRD · stories · acceptance criteria | full | full | full | full | **owns** |
| Technical architecture | full | full | full | full | defers |
| Implementation | full | full | full | full | defers |
| Post-ship reconciliation | — | — | — | — | **owns** |

Forge ends where those tools begin, and emits what their intake already
expects — Units, Stories, and acceptance criteria. An organization running
AI-DLC or Kiro gains Forge without changing anything downstream.

## Six stages

| | Stage | Role | Done when |
|---|---|---|---|
| 1 | **Frame** | Triage the ask, declare a path, name a decider | A path is declared and a decider is named |
| 2 | **Ground** | Establish what's true — three lanes: signal, market, system | Every claim the case rests on has a source and tier, or is marked a gap |
| 3 | **Decide** | Build the case, record a verdict against it | A verdict carries a name and a date, and the no-go condition is written down |
| 4 | **Define** | Shape → Prototype → Specify | Every Story passes all nine Ready-for-Agent checks |
| 5 | **Assign** | Hand the spec to whoever implements it | Every passing Story has a ticket, an assignee, and a link back to its Decision Record |
| 6 | **Reconcile** | Compare what happened to what was predicted | The difference is written down — including when they match |

**Reconcile is what makes this a cycle rather than a funnel.** None of the
reference methodologies close the loop; nothing checks whether the shipped
thing moved the metric the case promised. Its output re-enters Ground, so the
next ask is argued against a record of how the last one landed.

## Three paths

Not every ask earns six stages. A framework that puts a market-sizing exercise
in front of a CSV escaping bug deserves to be abandoned. Two questions at
Frame pick the route:

- **Is the correct behavior already settled** — by a promise, a spec, a
  regulation, a contract?
- **Where does the uncertainty live** — in the system, or in the market?

| Path | For | Runs |
|---|---|---|
| **Trace** | Bugs, regressions, compliance mandates | System lane only · severity call · full Define |
| **Weigh** | Enhancements, performance, tech debt, migrations | System + scoped market · case-lite, one decider · full Define |
| **Full** | New capabilities, new products, market entry | All three lanes · PR-FAQ + full gate · full Define |

A third question — *if this is wrong, what does it cost to undo?* — sets how
much ceremony the path gets. **Ceremony scales with reversibility and blast
radius, never with story points.**

Paths are a starting hypothesis, not a verdict. The most valuable thing the
loop does is catch an ask that isn't what it was filed as: a reported bug that
turns out to be a missing capability, or an "enhancement" that only pays off
for a segment you don't serve. Asks that close without being built get
counted — a loop that regularly closes asks is paying for itself.

## Two delivery modes

The spec pack is **byte-identical in both**. Mode is a late-binding decision
made at Assign, chosen per ask, not once per organization.

| | Handoff | Resident |
|---|---|---|
| Who implements | Another AI-DLC — Kiro, Q Developer, Linear coding sessions, another team | Claude Code |
| Assign writes | Tickets, or payload files | A local work queue |
| Fits | A team with ticketing and parallel work | A solo builder or small team |

Because the format is shared, switching costs nothing in either direction, and
both can run at once — a Trace-path bug resident, a Full-path capability handed
off. Handoff is the mode that matters more: it's what makes Forge useful to
people who don't use Claude Code at all.

## The Ready-for-Agent contract

A Story that fails any of nine checks doesn't get assigned, because a spec an
agent has to guess at produces confident, plausible, wrong work:

1. Acceptance criteria in **EARS** (*Easy Approach to Requirements Syntax*) —
   `WHEN <trigger> THE SYSTEM SHALL <response>`, `IF <condition> THEN…`,
   `WHILE <state>…`. No "should", no "handle gracefully"
2. Every criterion independently verifiable
3. Open questions resolved, or deferred with an owner
4. **Non-goals stated** — the highest-leverage defence against agent scope creep
5. Touch surface named, or a spike declared
6. Test strategy stated and locally runnable
7. Constitution inherited — standards referenced, not restated
8. Rollback or flag plan
9. Traceability chain intact — Story → Unit → Intent → Decision Record → signal IDs

An RFA-passing Story turns out to be precisely a well-scoped subagent task.
That wasn't designed in; the checks that make work delegable to a person are
the ones that make it delegable to an agent.

## What works today

Forge began as a product-strategy research skill and that part is real. The
rest is designed, not built.

**Built** (`0.1.0`)

- The research engine — company and strategy context, product audit,
  competitive landscape, market trends, TAM/SAM/SOM per opportunity, and a
  five-risk assessment weighted by company stage. This is now **Ground's
  market lane** plus most of **Decide**
- **Blackbox** mode (public sources only) and **Grounded** mode (internal
  materials as source of truth), with every claim tagged by provenance
- A six-tier evidence hierarchy and a free, ToS-safe sourcing policy —
  official filings and public pages, never scraped or paywalled data. See
  [`evidence-sourcing.md`](skills/forge/references/evidence-sourcing.md)
- Two agents, five reference guides, and `/forge:research`, packaged as a plugin

**Designed, not built** — see [ROADMAP.md](ROADMAP.md)

- Frame and its triage · Ground's signal and system lanes · the explicit
  judgement gate and Decision Record · Define in full · Assign · Reconcile
- Seven of the eight commands

Treat `0.1.0` as untested pending real-world QA.

## Install

```
/plugin marketplace add ovyas/forge
/plugin install forge@uncommon
```

Develop against a local checkout:

```
claude plugin marketplace add /path/to/forge
claude plugin install forge@uncommon
```

Or load it for one session without installing:

```
claude --plugin-dir /path/to/forge
```

Verify with `/plugin`, or `claude plugin details forge` for the component
inventory and token cost.

Forge activates on natural language — ask it to research a company, analyze a
product's gaps, or size a market. See the trigger phrases in
[`skills/forge/SKILL.md`](skills/forge/SKILL.md).

## Commands

Commands are for explicit control; the skill triggers on natural language.
Lanes and passes take arguments rather than their own commands, because each
command costs always-on context whether used or not.

| Command | Stage | What it does | |
|---|---|---|---|
| `/forge:frame` | 1 | Triage, declare a path, name a decider | planned |
| `/forge:ground` | 2 | Run the evidence lanes the path calls for | planned |
| `/forge:decide` | 3 | Build the case, record the verdict | planned |
| `/forge:define` | 4 | Shape → Prototype → Specify, ending at the RFA gate | planned |
| `/forge:assign` | 5 | Assign passing Stories — tickets, queue, or payloads | planned |
| `/forge:reconcile` | 6 | Outcome against prediction | planned |
| `/forge:research` | 2 | Evidence pass — verify a claim, or explore an idea or signal theme | **works** |
| `/forge:delta` | 2 | What the code does now, and what it must do | planned |

Six stages, six commands, plus the two questions worth asking with no loop
around them. Both of those are Ground lanes reached directly: `research` is
the market lane, `delta` the system lane. A PM wondering whether an idea has
legs, and an engineer asking what a module actually does today, should not
have to know they are entering stage 2.

Everything else is an argument or a sentence. Passes take flags
(`define --pass prototype`), the RFA gate is Define's exit rather than its own
command, and "where are we on this?" or "update the TAM and trace what it
affects" are things you say, not commands you memorize — the skill triggers on
natural language, so that is the real front door.

`/forge:research` carries two modes, because the two questions a PM actually
arrives with are different shapes. **Verify** tests a claim you already have.
**Explore** maps a space you don't — a product idea, or a theme derived from
usage data and the sales/CS funnel — and returns a landscape plus a proposed
triage, so it feeds Frame rather than dead-ending in a document. The mode is
inferred from the input; `--explore`, `--verify`, and `--from-theme <id>`
override it.

Explore mode is the practical front door. Most product work does not start at
Frame with a well-formed ask; it starts at "I think X might be worth doing," or
at a pattern somebody noticed in the funnel. It is also allowed to come back
negative — "there is nothing here" is a successful outcome, and far cheaper
here than after Define.

## Prior art

Forge borrows deliberately. [AWS AI-DLC](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
for the *AI proposes, human validates* loop and the Intent → Unit of Work →
Story vocabulary; [Kiro](https://kiro.dev/docs/specs/) for EARS notation;
[GitHub Spec Kit](https://github.com/github/spec-kit) for the constitution;
[BMAD](https://github.com/bmad-code-org/BMAD-METHOD) for role-specialized
agents with real handoff contracts. The four risks come from
[SVPG](https://www.svpg.com/four-big-risks/), and the PR-FAQ from Amazon's
working-backwards process.

## License

MIT
