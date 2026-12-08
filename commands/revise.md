---
description: Apply a specific directive to the current Forge artifact, tracing cascading effects and editing surgically.
argument-hint: [directive]
---

Apply a revision to the current Forge artifact: $ARGUMENTS

If arguments were given, treat them as a single directive and invoke `forge:revision` via the Agent tool (`subagent_type: "forge:revision"`) with that directive.

If no arguments were given, look for the most recent `/forge:board-review` output from this session. If accepted directives exist there, invoke `forge:revision` once per directive but batch the result into a single artifact republish and a single version bump — not one publish per directive. If nothing is found either way, ask the user what they want revised.

After the agent returns, confirm the artifact was republished (same link, incremented version) and summarize what changed.
