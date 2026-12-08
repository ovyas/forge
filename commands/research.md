---
description: Standalone evidence deep-dive for a specific claim or question, outside the full Forge workflow.
argument-hint: [question or claim to investigate]
---

Investigate the following claim or question using the `forge:researcher` agent: $ARGUMENTS

Invoke `forge:researcher` via the Agent tool (`subagent_type: "forge:researcher"`), passing the question above along with any company/product context already established in this session. The agent follows the evidence hierarchy and the sourcing policy in `references/evidence-sourcing.md`, and persists findings to `./research/`.

Present the result to the user: the finding, its source and tier, and confidence — or, if nothing free/authorized was found, say so plainly rather than guessing.
