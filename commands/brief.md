---
description: Generate or refresh the separate condensed artifact distilled from the current Forge strategy document.
---

Generate or refresh the condensed brief artifact from the current Forge strategy document.

1. Confirm a Forge artifact exists for this session. If not, tell the user there's nothing to distill yet.
2. Invoke `forge:brief` via the Agent tool (`subagent_type: "forge:brief"`), pointing it at the current artifact.
3. The agent reads the source fresh each time — don't assume a prior brief is still accurate if the source has been revised since.
4. Share the resulting brief artifact's link with the user, separate from the main strategy artifact's link.
