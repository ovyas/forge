# Delta Statement

The output of Ground's system lane. Answers two questions: what does the code
do today, and what would it have to do to serve this request?

On the Trace route the delta *is* the specification — Define writes itself
from it. On Weigh and Full it's the feasibility input the case rests on.

## Why this exists

None of the spec-driven tools read the system before deciding. They read it
during implementation planning, which is too late: by then you've already
committed to a shape. Reading first is how you discover the request is already
satisfied, or that the bug is intentional behavior, or that the "two-line fix"
touches a contract three other callers depend on.

## The five fields

**Today** — what the code actually does, with citations. Every claim needs a
`file:line`, a function name, or a test name. No citation means it's a guess,
and it should be in Unknowns instead.

**Asked** — what it would have to do to serve the request. Behavior, not
implementation. "Exports every row regardless of field content," not "add a
quote-escaping branch to the serializer."

**Delta** — the gap between the two, stated as the minimal change that closes
it. If the minimal change isn't obvious, say so; that's a finding.

**Blast radius** — what else touches this code. Other callers, scheduled jobs,
public API surface, data migrations, anything downstream that inherits the
change. This is the field that catches "small" changes that aren't.

**Unknowns** — what you couldn't determine, and what it would take. Each one
is either a question for a human or a spike. An empty Unknowns list on
anything non-trivial usually means the survey wasn't thorough.

## Citations: code beats documentation

Code is Tier 1c in the evidence hierarchy, and it outranks every document
including internal ones. Documentation drifts; code can't.

So when a spec, a help-centre article, or a confident engineer disagrees with
the code about current behavior, the code wins and the delta says so
explicitly. That disagreement is worth reporting on its own — if the docs say
one thing and the code does another, somebody's mental model is wrong and
that's load-bearing information.

**Tests are evidence of intent.** What a test asserts is the clearest
available statement of what the behavior was supposed to be. A gap in the test
suite is also evidence: if nothing covers the case in the bug report, that
absence is part of why the bug exists, and worth stating.

## Observed versus inferred

Mark every claim as one or the other. "Observed" means you read it. "Inferred"
means you reasoned about it from surrounding evidence.

This distinction matters more here than anywhere else in Forge, because a
confident-sounding inference about current behavior is the most expensive kind
of wrong. Everything downstream — the case, the verdict, the acceptance
criteria — treats the delta as fact.

## Re-route signals

The system lane is where triage gets corrected. Flag any of these explicitly:

| Signal | Re-route |
|---|---|
| The current behavior is intentional — there's a test asserting it, or a comment explaining why | Trace → Weigh. It's not a bug; changing it is a product decision |
| The reported defect is the absence of a capability, not a break in one | Trace → Full |
| The fix changes a signature, a response shape, or anything another caller depends on | Trace → Weigh, at minimum |
| The capability already exists, possibly behind a flag or a config | Any → closed. Becomes documentation or enablement |
| The request mostly exists; what's missing is a seam, not a surface | Full → Weigh |

A re-route is a successful outcome of this stage. Finding out at Ground that a
request was filed wrong costs an hour; finding out after Define costs a sprint.

## What this is not

Not an implementation plan. The delta says what must change, not how to
structure the change. Architecture belongs downstream, with whoever owns the
codebase.

Not a code review. Don't report style, coverage, or debt unless it's in the
blast radius of this specific request.

Not a fix. The survey reads; it does not edit. If the fix is obvious, that
goes in Delta as a description, and the actual change happens after Define and
Assign like everything else.
