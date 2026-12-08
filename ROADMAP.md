# Roadmap

Seven increments, each one leaving Forge in a working state. Sequenced so
everything needing no credentials lands before anything that does.

**A is done.** The judgement half of the loop runs: triage a request, route
it, build a case at the right depth, and record a verdict somebody owns.

**B + C completes the first useful milestone** — the Trace path end to end,
minus the ticket write. Trace is where most of the volume is.

| | Delivers | New dependency |
|---|---|---|
| **A** | ✅ **Done.** Six-stage structure, **Frame** with triage and a charter, **Decide** with the gate questions and a Decision Record. The research engine became Ground's market lane, unchanged | none |
| **B** | **Ground's system lane.** The delta statement — what the code does today, cited to files and tests; blast radius; promotion/demotion triggers | none |
| **C** | **Define.** Shape pass with the state and copy inventories, Prototype pass, Specify pass with EARS, and the RFA contract as a runnable gate | none |
| **D** | **Ground's signal lane** over file ingest. Signal schema, dedupe, theme clustering, the Tier 1a/1b/1c split | none |
| **E** | Live connectors behind the same reader interface — Productboard and Linear, read-only first | API tokens |
| **F** | **Assign**, both modes. Payload files first, then ticket writes and agent delegation behind explicit confirmation; plus the resident work queue, `/forge:build`, and `/forge:verify` | write scopes |
| **G** | **Reconcile** and the loop back into Ground | analytics access |

## Why B before C

The delta statement is what the spec gets written *from*. Building Define
first means hand-feeding it current-behavior context that Ground should be
producing. B also front-loads the promotion/demotion check — the thing that
catches an ask that isn't what it was filed as — which pays for itself before
any spec tooling exists.

## What happens to the existing skill

Nothing is thrown away.

- `forge:researcher` becomes Ground's market lane and extends to read the new
  internal evidence tiers
- `forge:revision`'s cascade-tracing becomes *more* important — a changed
  signal weight now ripples through theme → case → verdict → spec
- `forge:board-reviewer` and `forge:brief` are **removed**. Both existed to
  serve v1's output — a persuasion document for a board conversation. An
  AI-DLC produces a Decision Record and a spec pack, and neither needs a
  condensed restatement or a standalone strategy critique. The board-review
  challenge dimensions survive as the six gate questions in
  `risk-framework.md`, asked at Decide on every path and scaled to the ask

## Open design questions

1. **Where does the spec pack live?** Writing into the target repo makes the
   PRD reviewable in a pull request, which is the point — but it means Forge
   needs to be pointed at a codebase, which it currently never is. Ground's
   system lane needs the same pointer, so this blocks B as well as C.
2. **Whose constitution?** The RFA contract inherits organizational standards,
   and for design that means the design system. Forge needs somewhere to read
   both from, or C has to generate starters.
3. **Can a provisional component ship in a prototype?** Proposed default:
   invent, but declare it — a provisional component is allowed where the design
   system is incomplete, must be labelled outside the system, and becomes
   tracked design-system debt. The alternative blocks cheap validation on slow
   governance.
4. **Linear or Jira first?** Linear's delegation model — human stays assignee,
   agent recorded as delegate — maps onto the role design cleanly, so it goes
   first with Jira as a second emitter.
5. **One skill or two?** A plugin holds both, so this is an authoring question.
   The natural line is judgement (Frame, Ground, Decide) in one skill and
   definition (Define, Assign, Reconcile) in the other, joined by the
   traceability file.

## Related

A companion project, **Proto**, covers hosting and feedback for the prototypes
Define generates — object storage, versioned URLs, and comments anchored to
stable region IDs rather than DOM paths. Deliberately out of scope here: it's
a hosting and identity problem, useful to anyone with a static prototype,
and better built separately.
