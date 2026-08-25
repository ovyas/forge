# Board Review Lens

Board review is deliberately **on-demand only** (`/forge:board-review`) — never an automatic gate. It's a single perspective, not a panel: a board member or partner, representing whichever backing actually applies to the company (VC or PE), never both at once and never a debate between personas.

## Pre-prompt

Before generating anything, ask:

1. Which opportunity or opportunities should this review focus on?
2. Any specific concern to weight more heavily (capital efficiency, competitive timing, something else)?
3. Confirm the horizon — 12 months or 18 months.

## Challenge dimensions

1. **Capital/runway fit** — does this fit the resource envelope at this stage? What does it do to burn?
2. **Focus cost** — what does the team stop doing to pursue this?
3. **Milestone structure** — is there a clear 90-day/6-month proof point, or a black box until the end of the horizon?
4. **Competitive window** — will the advantage still exist by ship time, or does the timeline hand it to a faster competitor?
5. **Fundability/board narrative** — does this strengthen or muddy the story for the next round or board update?
6. **Downside scenario** — what's the cost if this fails, and is that cost survivable at this stage?

## What it consumes and produces

Board review reads the opportunity synthesis — TAM/SAM/SOM and the stage-weighted risk ratings from `risk-framework.md` — rather than re-deriving anything from scratch. Its output is a set of directives, each one accepted, rejected, or deferred (by the user, or by the orchestrator on their behalf), that feed directly into `/forge:revise`.
