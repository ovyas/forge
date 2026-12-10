# The Handoff Template

The spec pack is what reaches the coding agent. A template is the **shape** of
that handoff: which sections exist, which fields are required, what order they
come in.

This is distinct from the Ready-for-Agent contract, and both are needed:

- The **template** is the shape. It catches *"there is no Non-goals section."*
- The **contract** is the quality bar. It catches *"criterion 3 can't be verified."*

A template with no contract gives you well-formed specs that still can't be
executed. A contract with no template gives you a judgement with nothing
concrete to point at, which is why audits against principles alone read as
vague. Audit against both.

## The template is always an explicit file

There is one source of truth for the shape, and it is a file you can open.
Forge ships a default so there is always one; a project can supply its own and
Forge will use it instead. Nothing is applied invisibly.

**The choice is confirmed with the user, not inferred.** Define asks which
template to use unless it was supplied with `--template` or the project has
already adopted one at `.forge/template.md` — see *Choosing the template* in
the command. The order below is what applies when no one can be asked, such as
a headless run, and in that case the output must say the template was
auto-selected.

Order, first match wins — and **always say which one was used**, because the
reader needs to know what standard was applied before acting on findings:

| | Source | Where |
|---|---|---|
| 1 | Supplied at invocation | `--template <path>` |
| 2 | Adopted by the project | `.forge/template.md` |
| 3 | A template the project already maintains | `docs/templates/spec.md`, `TEMPLATE.md` in a spec directory, or whatever the constitution points at |
| 4 | Forge's default | `${CLAUDE_PLUGIN_ROOT}/skills/forge/templates/spec.md` |

Four sources sounds like a lot; in practice a project has either its own or it
has none, and the first two exist so a template can be tried before it is
committed to.

Note what the first two do to the prompt: supplying `--template` or adopting
`.forge/template.md` is itself the answer, so neither path asks again. Adopting
is therefore the way to stop being prompted.

## Inferring a template, when a project has specs but no template file

A project with twenty specs and no template has a shape — it just has not
written it down. Do not treat that shape as an invisible fourth standard. Read
two or three recent specs, take the structural intersection (the sections they
all have, in the order they all use), and **show it to the user as a proposed
template**, offering to write it to `.forge/template.md`.

That turns an inference into source 2, where it is visible, editable and owned
by the project. Never infer from one spec — one spec is a document, not a
convention — and never apply an inferred shape without showing it first.

## What to do when the template is thinner than the contract

Common, and it is not a conflict. A project's template may have no Non-goals
section, no rollback plan, no traceability line. The template is what the
project asks for; the contract is what an agent needs.

So: **audit against the template for shape, against the contract for
executability, and report gaps in the contract as gaps rather than as template
violations.** A missing Non-goals section in a project whose template never had
one is a finding about the template, not about the spec's author — say so that
way, and offer the section rather than marking the spec non-compliant.

If the same contract gap appears across several specs, that is a template
problem worth raising once instead of repeating per spec.

## Forge's default

Shipped at `${CLAUDE_PLUGIN_ROOT}/skills/forge/templates/spec.md`. Read it from
there rather than reproducing it here, so there is one copy and it cannot drift.

Its fourteen sections exist to satisfy the nine contract checks, and each
carries a comment naming the check it serves. Two sections are not contract
requirements and are there for the loop: **Current behavior**, which is where
the delta from `/forge:delta` lands, and **Outcome**, which is Reconcile's
input.

## Adopting it

To adopt a template, copy it to `.forge/template.md` and edit it there — the
project then owns its shape rather than inheriting Forge's, and later Forge
updates cannot move it underneath them. That applies equally to Forge's default
and to an inferred shape.

Do not write a template into a project that already has one, and never as a
side effect of an audit or an authoring run. Offer it; let a human decide.
