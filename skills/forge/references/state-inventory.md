# State Inventory

The highest-leverage thing design does in this framework, and the thing agents
most reliably get wrong.

An agent builds the happy path and stops. Loading, empty, partial, error,
offline, over-limit, permission-denied, stale, mid-migration — these are where
products feel broken, and they're exactly what gets dropped when a spec says
"show the user their reports."

So the deliverable in Define's shape pass is **an enumerated state list, not a
screen.** Each state becomes one acceptance criterion, which means a missing
state is a visibly missing line in the spec rather than something discovered
in production three weeks later.

## The states to walk

Not every one applies to every story. Walk the list anyway — the point is to
rule each out deliberately rather than forget it.

| State | Ask |
|---|---|
| Empty | First run, nothing created yet. Is this different from zero results? |
| Zero results | A query that legitimately matched nothing |
| Loading | First load, and reload with stale content on screen |
| Partial | Some data arrived, some didn't |
| Error — recoverable | Retry is meaningful. What does the user do? |
| Error — terminal | Retry won't help. What do they do instead? |
| Offline | No connection, or a connection that drops mid-action |
| Permission denied | Authenticated but not authorized. Hidden, or visible-and-refused? |
| Unauthenticated | Session expired mid-action |
| Over limit | Quota, rate limit, file size, row count. What's the limit and what happens at it? |
| Stale | Content valid when fetched, now outdated |
| Conflict | Two writers, or a change underneath the user |
| In flight | Submitted, not yet confirmed. Is the control disabled, optimistic, or blocking? |
| Mid-migration | Old and new shapes both present |
| Truncated | More data than can be shown or returned |

For non-visual work the same discipline applies with different names: a job
has queued, running, retrying, dead-lettered, and partially-applied; an API has
unauthenticated, rate-limited, malformed, and version-mismatched.

## Durable IDs

Give every state an ID: `results-list.empty`, not "the empty state". Assign at
the shape pass and carry it unchanged through prototype, spec, and ticket.

The inventory does three jobs at once — it's the gate between wireframe and
prototype, the source of the acceptance criteria, and the address space for
review feedback on a prototype. All three break if the names are prose.

## How states become criteria

Nearly mechanical, which is the point:

- A state the system sustains → `WHILE <state> THE SYSTEM SHALL <response>`
- A state entered on a condition → `IF <condition> THEN THE SYSTEM SHALL <response>`
- A transition → `WHEN <trigger> THE SYSTEM SHALL <response>`

Nine states enumerated is nine criteria you can no longer forget to write.
That's the whole argument for doing this before writing criteria rather than
after.

## Auditing an existing spec

Reading a spec for missing states is the fastest useful audit there is, because
the gaps are almost always in the same places.

Work the table above against what the spec covers and report what's absent.
Then check two things that hide:

**Error states that exist but aren't differentiated.** A spec that says "shows
an error" has one state where it needs two — recoverable and terminal lead to
different user actions, and an agent given one will build one.

**Limits named without behavior at the limit.** "Supports files up to 50MB"
doesn't say what happens at 51MB. Rejected before upload, or after? With what
message? That's an unwritten state wearing a number.

Report absences as a list of specific states, not a count. "Missing: offline,
permission-denied, over-limit" is actionable. "Several states are missing"
isn't.

## What this is not

Not a demand that every story handle every state. Plenty of states are
legitimately not applicable, and a spec that says "no offline handling — this
is an admin-only screen behind VPN" has done the work. The requirement is
deliberate, recorded exclusion rather than silence.
