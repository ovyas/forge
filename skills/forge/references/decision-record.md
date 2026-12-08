# Decision Record

The output of Decide. One file per decision, written at the moment the call is
made, and never edited to look better in hindsight.

Its job is to let someone six months from now understand why you built
something, what you believed at the time, and what would have changed your
mind. Reconcile reads it later and compares what you predicted to what
happened, so vague predictions make that comparison worthless.

## Three legal verdicts

**Go.** Build it. Requires a success metric and a current baseline — without
a baseline there is nothing for Reconcile to measure against.

**No-go.** Don't build it, and say why. This is a successful outcome, not a
failure of the process. Record it rather than letting the request drift back
in three months with the same evidence.

**De-risk first.** The case isn't decidable yet. Name the specific experiment
that would decide it and the result that would flip the answer. "Do more
research" is not a de-risk; "interview five enterprise admins about whether
they'd accept a 24-hour export delay" is.

Anything else is not a verdict. "Maybe later" and "let's keep an eye on it"
are no-gos that nobody wanted to write down.

## Required fields

| Field | Why |
|---|---|
| Date and decider | A verdict nobody owns isn't one |
| The ask, restated in one sentence | If you can't, the case isn't ready |
| Route and reversibility | From the charter, so the reader knows how much process this got |
| Verdict | Go, no-go, or de-risk first |
| **The no-go condition** | What would have made this a no. See below |
| Four risks, each with an owner | Value, usability, feasibility, viability |
| Six gate questions | See `risk-framework.md`. Scaled to the route |
| Success metric and baseline | Required on go. What number proves this worked, measured how, and what it reads today |
| Dissent | Who disagreed and on what grounds, named |
| Revisit triggers | What new information should reopen this |
| Evidence links | Signal IDs, the delta, research findings |

## The no-go condition

This is the field that makes the rest honest, and the one people skip.

Before recording a go, write down what would have made it a no. If nobody can
state it, the gate didn't happen — you held a meeting that ratified a decision
already made. A real answer sounds like "if the delta had shown this touches
the billing path, we'd have said no" or "if fewer than three enterprise
accounts had asked for it."

It also gives Reconcile something to check. If the no-go condition turns out
to have been true all along and nobody noticed, that's a process failure worth
knowing about, separate from whether the feature worked.

## Recording dissent

Name it. "Some concern was raised about timeline" is not dissent, it's
weather. "The engineering lead thinks the migration is a quarter, not a
sprint" is dissent, and when the migration takes a quarter that record is the
most valuable thing in the file.

Dissent is not a veto. A decider can go ahead over a recorded objection, and
often should. The point is that the objection survives the decision.

## By route

**Trace.** Not a go/no-go at all — a severity call. One or two lines: what
severity, who's fixing it, and the gate questions answered briefly if at all.
Don't manufacture a business case for a defect.

**Weigh.** A short case: the problem, who it's affecting, the cost of not
doing it, and what it displaces. One decider. Gate questions 1–4, briefly.

**Full.** The full record, plus a PR-FAQ written *before* the verdict rather
than after. A press release you can't write without hedging is a case you
don't have. All six gate questions, argued.

## Writing rules

Write it at decision time. A record reconstructed a week later records what you
wish you'd thought.

Be specific enough to be wrong. "Improves the onboarding experience" can never
be falsified, which means it can never be learned from. "Reduces time-to-first-
export from 11 minutes to under 3" can be checked.

Don't edit to improve it. If the prediction was wrong, Reconcile says so and
the original stays. A decision log that only contains good decisions is a log
nobody can learn from.
