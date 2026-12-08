# The Ready-for-Agent Contract

Nine checks. A story that fails any of them doesn't get assigned, because a
spec an agent has to guess at produces confident, plausible, wrong work — and
reviewing that costs more than writing the spec properly would have.

The contract runs in two directions: as the exit condition when authoring a
spec, and as an audit of a spec that already exists.

## The checks

**1. Acceptance criteria are unambiguous.**

EARS notation is the reliable way there — five patterns, one behavior per
clause:

| Pattern | Template | For |
|---|---|---|
| Ubiquitous | `THE SYSTEM SHALL <response>` | Invariants, always true |
| Event-driven | `WHEN <trigger> THE SYSTEM SHALL <response>` | The normal path |
| State-driven | `WHILE <state> THE SYSTEM SHALL <response>` | Sustained behavior |
| Unwanted | `IF <condition> THEN THE SYSTEM SHALL <response>` | Errors and edge cases |
| Optional | `WHERE <feature is included> THE SYSTEM SHALL <response>` | Config-dependent behavior |

Patterns nest for compound cases, but more than two deep means the story wants
splitting. The unwanted-behavior pattern is the one most often missing from a
real spec, which is also the one an agent will invent if you leave it out.

**EARS is not mandatory.** See check 2 — it's the requirement EARS exists to
satisfy. A house format whose criteria already satisfy it passes.

Reject: "should", "appropriately", "gracefully", "as expected", "properly".
Each is a decision deferred to whoever implements it, which in an agent-built
system means deferred to nobody.

**2. Every criterion is independently verifiable.**

Each one names the observable that proves it. The test: could QA, or a test
suite, say unambiguously whether this holds? If not, it isn't a criterion.

This is the check that actually matters. Check 1 is a means to it.

**3. Open questions are resolved, or deferred with an owner and a date.**

An empty list, or every entry carrying a name and a date. An agent treats
silence as permission to invent.

**4. Non-goals are stated.**

What this story must *not* change. The highest-leverage defence against agent
scope creep, and the field most often left blank.

Note the distinction from scope: non-goals are things a reasonable
implementer might otherwise touch. "Doesn't change the export column set" is a
non-goal. "Out of scope: the mobile app" is scope.

**5. The touch surface is named, or a spike is declared.**

The modules, services, endpoints or screens in play. "Unknown" is a legitimate
answer that converts the story into a spike — different work, different review.

**6. Test strategy is stated and locally runnable.**

Which tests prove this, and the command that runs them. An agent that can't
verify its own work hands you unverified work.

**7. The constitution is inherited.**

Organizational standards — coding conventions, the design system, security and
data-handling rules — referenced, not restated. Three legal states: inherits,
provisional-and-declared where the standard is incomplete, or undeclared,
which fails. Invention is permitted; undeclared invention isn't.

**8. There's a rollback or flag plan.**

How this gets turned off if it's wrong. Required because agent-built work
ships faster than human judgement about it arrives.

**9. The traceability chain is intact.**

Story → Unit → Intent → Decision Record → signal IDs. This is what lets
Reconcile ask whether what shipped is what the evidence asked for.

## Running it as an audit

Auditing an existing spec is the more common case on a project that already
writes them, and it has different discipline from authoring.

**Report, never rewrite.** An audit that silently edits someone's spec is
hostile and destroys the thing being measured. Produce findings; let a human
apply them.

**Be specific or say nothing.** "Criteria could be clearer" is useless.
"Criterion 3 says the export 'handles large files' — there's no size, no
timeout, and no statement of what happens at the limit" is actionable. Every
finding names the criterion or section it's about.

**Rank by cost of being wrong**, not by check order. A missing non-goal on a
story touching a shared serializer matters more than an absent rollback plan
on a copy change.

**Credit what passes.** A spec that enumerates its error states deserves to be
told so. An audit that only lists failures reads as hostile and gets ignored,
and the author loses the information about what to keep doing.

**Distinguish absent from elsewhere.** On a project with a precedence chain,
the constitution may be inherited from a brief rather than restated per spec —
that's check 7 passing, not failing. Look before reporting a gap.

## What a failing check costs

Order of expense, worst first:

1. **Check 2** — an unverifiable criterion means nobody can say whether the
   work is done, so it gets called done
2. **Check 4** — a missing non-goal is how an agent "improves" code nobody
   asked it to touch
3. **Check 3** — an unresolved open question gets answered by invention
4. **Check 5** — an unnamed touch surface means the blast radius is discovered
   during review
5. **Check 1** — ambiguous wording, which is usually check 2 arriving early
6. **Checks 6–9** — real, and recoverable after the fact

Report in this order when everything fails at once.
