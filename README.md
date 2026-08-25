# Forge

Evidence-grounded product strategy research for Claude Code — point Forge at a
company and it researches the product, the competitors, the market, and (if
venture-backed) the investors behind it, then synthesizes a sized, risk-rated
point of view on where the product should go next.

## What It Does

A product strategy without evidence is a guess. Forge starts from research —
the company's own public presence, investor commentary, competitive
positioning, market and industry data — and builds an opportunity thesis
grounded in that evidence, not vibes.

**Two modes:**

- **Blackbox** (default) — an outsider's view, built entirely from public
  sources. No internal access assumed.
- **Grounded** — point Forge at a folder of internal materials (strategy
  docs, roadmaps, internal metrics) and it treats those as source of truth.
  External research is used to corroborate or challenge what's there, not
  replace it. Every claim in the output is tagged by which mode produced it.

**Evidence hierarchy**, in priority order:

1. **User-supplied at intake** — direct answers, ground truth
2. **Internal materials** — if supplied, triggers Grounded mode
3. **VC/investor public content** — if the company is venture-backed
4. **Company's own public presence** — site, product docs, press, job
   postings (open roles are a real roadmap signal)
5. **Competitive & industry/market sources**
6. **General web research** — fills whatever's left

All evidence-gathering follows a free, ToS-safe sourcing policy: official
filings and public pages, never scraped or paywalled data. See
[`references/evidence-sourcing.md`](.claude/skills/forge/references/evidence-sourcing.md).

## Workflow

1. **Intake** — company name, your goal, company stage, any news/updates or
   internal materials you already have, scope, known competitors, focus
   angle, time horizon. Asked directly; inferred (from funding research)
   only when left blank.
2. **Company & strategy context**
3. **Product audit** — capability inventory, gaps, real customer-voice
   evidence (skipped when there's no existing product yet — the
   idea-validation case)
4. **Competitive landscape** — positioning, analogous-company pattern
   matching
5. **Market & industry trends**
6. **Opportunity synthesis** — TAM/SAM/SOM per opportunity, a five-risk
   assessment (market/timing, adoption, execution, competitive,
   regulatory/compliance) weighted by company stage, with a regulatory
   floor in regulated industries
7. **Publish** — a browser-viewable artifact, versioned and updated in place
   on revision

## Commands

| Command | What it does |
|---|---|
| `/forge:research [question]` | Standalone evidence deep-dive on a specific claim |
| `/forge:board-review` | On-demand board member/partner stress test of the 12–18 month plan |
| `/forge:revise [directive]` | Apply a directive, tracing cascading effects, surgical edit |
| `/forge:export` | Push the artifact to Google Doc/Notion if available |
| `/forge:brief` | Generate a separate condensed artifact distilled from the full document |

## Installation

Copy `.claude/` into your project root. Forge activates automatically when
you ask to research a company, analyze a product's gaps, size a market, or
similar — see the trigger phrases in
[`.claude/skills/forge/SKILL.md`](.claude/skills/forge/SKILL.md).

## Status

First full draft complete — SKILL.md, all four agents, all six reference
guides, and all five companion commands have real content, not
placeholders. Not yet run end-to-end against a real company; treat this as
an untested v1 pending real-world QA.

## License

MIT
