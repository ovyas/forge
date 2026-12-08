---
description: On-demand board member/partner stress test of the current opportunity synthesis, focused on the 12/18-month horizon.
---

Run a board member/partner stress test on the current opportunity synthesis.

1. Confirm a Forge artifact exists for this session. If not, tell the user there's nothing to review yet.
2. Run the pre-prompt: which opportunity/opportunities to focus on, any specific concern to weight, and confirm the 12 vs. 18-month horizon. Do not skip this even if it seems obvious.
3. Invoke `forge:board-reviewer` via the Agent tool (`subagent_type: "forge:board-reviewer"`), passing the target opportunity content and the pre-prompt answers.
4. Present the findings to the user as a set of directives. For each one, the user decides: accept, reject, or defer.
5. Accepted directives are ready to hand to `/forge:revise` — offer to run it, batching all accepted directives into one revision pass rather than one call per directive.
