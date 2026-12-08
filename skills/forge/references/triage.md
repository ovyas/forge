# Triage

Triage happens at Frame and decides how much of the framework a request gets.
It has to be cheap. If triage takes longer than a minute on a small request,
it costs more than it saves and people will skip it.

## Don't use ticket type

The obvious approach is a lookup table: bug goes here, feature goes there. It
breaks immediately, because type doesn't predict the work. A one-line config
change can carry more risk than a new screen, and "small bug" is the most
common disguise a missing capability wears. Type is a label someone applied
before they knew anything.

## Three questions

**1. Is the correct behavior already determined?**

By a promise made to a customer, a written spec, a regulation, or a contract.
If yes, there's no product decision left — only a gap between what the system
does and what it should do. If no, somebody has to decide what it should do.

**2. Where does the uncertainty live — in the system, or in the market?**

System uncertainty means you don't know what the code does today, or what
changing it would break. Market uncertainty means you don't know whether
anyone wants this.

**3. If this ships and it's wrong, what does it cost to undo?**

This sets the weight rather than the route. A change behind a flag gets a
lighter gate than a schema migration or a public API, whatever its ticket says.

Note what question 3 is not asking: size. Ceremony should scale with
reversibility and blast radius, not with story points. That's what keeps a
two-line change to a shared serializer from sliding through on the strength
of being two lines.

## The routes

| | Uncertainty in the system | Uncertainty in the market |
|---|---|---|
| **Behavior already determined** | **Trace** — bug, regression, incident remediation, compliance mandate | **Committed, unvalidated** — a sales promise or exec directive nobody checked |
| **Behavior still open** | **Weigh** — enhancement, performance work, tech debt, migration | **Full** — new capability, new product, market entry |

**Trace.** We know what it should do; we don't know what it does. All the work
is finding the gap and writing it down. No case, no sizing, no gate — a
severity call by one person.

**Weigh.** The capability exists; the question is whether this change to it
earns a slot. The system lane carries most of the load, plus a market lane
scoped to the one question the request turns on. Short case, one decider.

**Full.** Nothing is settled and the evidence is outside the building.
Everything runs.

**Committed, unvalidated** is the uncomfortable one. Someone already said yes
and nobody checked whether it was a good idea. Do not let this route as Trace
just because a commitment exists — a promise is not evidence of value. It
routes as Weigh, with the case stamped `commitment precedes evidence` so the
record shows which way round it happened.

## Routes are a hypothesis, not a verdict

The most valuable thing triage does is get revised. Watch for these during
Ground and re-route when you see one:

| Move | What you found |
|---|---|
| Trace → Weigh | The current behavior is intentional, or the fix changes a contract other callers depend on. It was never a bug; changing it is a product decision someone has to own |
| Trace → Full | The reported defect is the absence of a capability, not a break in one |
| Weigh → Full | The enhancement only pays off if a segment you don't serve today adopts it |
| Full → Weigh | The capability mostly exists. What's missing is a seam, not a surface |
| Any → closed | It already works, or works once configured. Becomes documentation or enablement |

Count the closures. A loop that regularly closes requests without building
anything is doing its job, and that number is the honest argument for keeping
the process.

## Recording it

The route and the reversibility rating go in `charter.md`. Both are revisable,
and a re-route should say what changed rather than quietly overwriting the
original call — the fact that a request was filed as a bug and turned out to be
a feature is information worth keeping.
