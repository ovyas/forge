---
description: Evidence deep-dive — verify a claim you have, or explore a space you don't. Runs standalone, outside the full workflow.
argument-hint: [claim to verify, or --explore <idea>, or --from-theme <id>]
---

Run an evidence pass using the `forge:researcher` agent on: $ARGUMENTS

## Pick the mode first

This command has two modes. They use the same agent and the same evidence hierarchy, but they answer different questions and produce different outputs.

**Verify** — the default. The input is a claim or a specific question, and the job is to find evidence for or against it.

**Explore** — the input is an idea, a hunch, or a theme derived from internal signals, and the job is to map the space and report whether there is anything there.

Infer the mode from the input rather than asking: a claim or a question that can be true or false means verify; a direction, a product idea, or a market means explore. Only ask when the input genuinely reads both ways. These flags override inference:

- `--explore <idea>` — force explore mode
- `--from-theme <theme-id>` — explore mode, seeded by a theme from Ground's signal lane rather than by a user-supplied idea. Read the theme and its underlying signal IDs first, and treat the signals as Tier 1b evidence the external research must corroborate or challenge
- `--verify <claim>` — force verify mode

## Running it

Invoke `forge:researcher` via the Agent tool (`subagent_type: "forge:researcher"`), passing the input, the resolved mode, and any company/product context already established in this session. The agent follows the evidence hierarchy and the sourcing policy in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/evidence-sourcing.md`.

Persist the findings to `.forge/<slug>/research/` when a charter exists for this request, so the market lane's output sits alongside the charter, the delta, and the decision record. Standalone runs with no charter persist to `./research/` instead — explore mode usually has no charter yet, which is the point.

## Presenting the result

**Verify mode** — the finding, its source and tier, and confidence. If nothing free or authorized covers it, say so plainly rather than guessing.

**Explore mode** — the landscape (who is already in this space, what public customer voice says about the problem, whether the market is growing), then a **proposed triage**: a suggested path (Trace / Weigh / Full), a reversibility read, and a plain recommendation on whether this is worth taking into Frame or dropping.

The recommendation must be allowed to be negative. "There is nothing here" is a successful outcome of explore mode and is cheap at this point in the lifecycle — far cheaper than discovering it after Define. Never soften it into a list of possibilities to keep the idea alive.

Explore mode runs before there is an ask, so it does not require a charter and does not create one. Its output feeds Frame, where the proposed triage gets confirmed or overridden.
