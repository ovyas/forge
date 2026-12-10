# Conventions

Forge writes records into a repository, so it arrives somewhere that may
already have a way of doing this. Where a project has a working convention,
**adopt it**. Imposing a second one is how a tool gets uninstalled.

Detect once per repository and cache the result. Re-detect when the user says
the project moved, not on every command.

## The rule that matters most

**Do not become another document.**

A mature project usually has a small set of documents with a stated order of
precedence. Adding one more means adding a competitor to that order, and the
newest document is the one nobody updates. If Forge's output doesn't fit an
existing artifact, that's a finding to raise, not a reason to create a file.

So Forge's stages map onto house artifacts rather than producing their own:

| Forge produces | Goes into |
|---|---|
| Charter (route, decider, reversibility) | Frontmatter or a short section of the house spec, or a ticket |
| Delta statement | A section of the house spec — usually under Problem or Design |
| Decision record | The house decision-record directory, in the house format |
| Spec pack | The house spec directory, in the house format |
| Reconcile | The house outcome section, if one exists |

## What to detect

| Look for | Typical locations |
|---|---|
| Spec directory | `docs/specs/`, `docs/aidlc/`, `specs/`, `.kiro/specs/`, `rfcs/`, `docs/rfcs/` |
| Decision records | `docs/decisions/`, `docs/adr/`, `adr/`, `doc/adr/` |
| Constitution | `CLAUDE.md`, `CONTRIBUTING.md`, `AGENTS.md`, a build-loop or working-practices decision record |
| Product requirements | A brief, a PRD, a vision document the specs defer to |
| Identity scheme | Read existing filenames. Sequential (`0004-slug`) or slug-only? Zero-padded to what width? |
| Ticket linkage | A `linear:`, `jira:`, or `issue:` field in spec frontmatter |
| Handoff template | A template file the project maintains, or the shape its existing specs share. See `handoff-template.md` |
| Criteria style | The acceptance section of two or three existing specs |
| Outcome practice | Do shipped specs carry an outcome, retro, or result section? |
| Gates | Does the project name its review points? |
| Glossary | A vocabulary section, especially one that retires words |

Read two or three real examples rather than inferring from directory names. The
format is in the files, not the folder.

## Precedence

If the project states an order of precedence between its documents, honor it
exactly. Forge's records are never the top of that order — a decision record
refines the brief, it does not override it.

When Forge's evidence contradicts a higher-precedence document, that is a
finding to surface to a human, not a conflict for Forge to resolve by writing
its own version down.

## Identity and vocabulary

Follow the project's numbering. A slug sitting beside four hundred
sequentially numbered records reads as a foreign object, and the next person
has to learn two schemes.

Use the project's words. If there's a glossary, especially one that retires
terms, it outranks Forge's vocabulary — write "feature spec" if that's the
house word for what Forge calls a Unit of Work. The framework's terms are
scaffolding for thinking, not names anyone owes allegiance to.

## Acceptance criteria: the real requirement

The RFA contract asks for EARS notation. Its actual requirement is check 2,
not check 1: **every criterion independently verifiable, each naming the
observable that proves it.** EARS is the most reliable way to get there, not
the only one.

Checkbox criteria like *"writing an agent id to `decider_id` fails"* name
their observable and are directly testable. They pass check 2. Converting them
to EARS syntax buys nothing and costs the project fluency in its own
documents.

So: **keep the house format where its criteria already pass check 2, and bring
EARS discipline to the ones that don't.** Rewriting "handles errors
gracefully" is the work that matters, whatever syntax replaces it.

## The conventions file

Cache what you detect in `.forge/conventions.md`. This is configuration, not a
document — it records *where things go*, never what was decided. It holds no
product content and sits outside the project's precedence chain, which is what
keeps it from being the extra document this file warns about.

Record: the resolved paths, the identity scheme, the criteria style, the
constitution's location, the precedence order if stated, and anything you
looked for and didn't find.

Show the user what you detected before relying on it. Detection from a handful
of files will get something wrong, and the cheapest moment to fix that is
before anything has been written in the wrong place.

## When nothing exists

Then `.forge/<slug>/` applies, holding charter, delta, research and decision
record together. It is a fallback for projects with no convention — not a house
style, and not something to introduce alongside one that already works.

## What Forge adds to a project that already has specs

A project with a mature spec convention has usually solved definition and left
the stages before it implicit. Be specific about the contribution rather than
claiming the whole loop:

- **Triage is usually missing.** Specs exist, so everything gets a spec —
  including requests that should have been closed unbuilt, and bugs that need
  no case at all. Many projects have this as an open question phrased as
  "which issues need a spec?", which is a binary where three routes serve
  better.
- **The system lane is usually missing.** Specs get written from intent rather
  than from a reviewed statement of current behavior. Early on that's fine,
  because everyone remembers. By the fortieth spec it isn't.
- **The no-go condition is usually missing.** Decision records record what was
  chosen, and often what is explicitly out of scope — which is not the same
  thing as what would have changed the answer.
- **Reconcile is sometimes already there.** An outcome or retro section on
  shipped specs is Reconcile, and a project doing that is ahead of most. Don't
  add a stage to replace it; feed it, and check whether it compares results to
  the prediction that justified the work rather than only recording what
  happened.

Adopt a stage at a time, in that order. Wholesale adoption of a framework by a
project that already works is a bad trade for the project.
