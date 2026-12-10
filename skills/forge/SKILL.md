---
name: forge
allowed-tools: Read, Write, Edit, Glob, Grep, Artifact, Agent, AskUserQuestion
description: >
  This skill should be used when the user asks to "forge",
  "research company {x}", "what product(s) does the company have?",
  "what market segment does the company target", "revise product strategy",
  "product strategy research", "who competes with {x}",
  "what is the {TAM, SAM, SOM} of {x} industry",
  "what product gaps exist today with company {x}",
  "what product areas is company {x} weak in",
  "what are strong product areas that company {x} covers",
  "what expansion opportunities should company {x} consider",
  "what are tangential areas for company {x} to expand into",
  "where should product {x} expand?",
  "validate new opportunity {x} to expand product {y}",
  "what are the risks that a board member or partner may see in
  pivoting in direction {x}", "is there a real market for {x}",
  "market validation for {x}", "competitive reality check for {x}",
  "should we build {x}", "is {x} worth building",
  "is there an opportunity in {x}", "explore {x} as an idea",
  "what is the market for {x}", "research the {x} space"
---

# Forge

## Purpose

Help the user build a comprehensive knowledge base for an existing company and/or their product, or explore an opportunity to bring a new product idea to market, so that they can form a concrete viewpoint that is grounded in data and current market prior to enhancing their company or product strategy. The output is a published, interactive artifact — updated in place as the document evolves — with optional export to a Google Doc or Notion page when those are available. The skill is designed to bring clarity in building a concrete viewpoint and decision on whether to forge ahead with a new product or expand into a new area — weighing gaps in the existing market, market size, risk factors, and competitive landscape.

## When to Use

- Auditing an existing company's product against the market to find where it's weak, thin, or missing outright
- Comparing multiple possible expansion directions before committing to one
- Validating whether a new product idea has a real market — before it's specific enough to write a press release about
- Sizing an opportunity and understanding its risk profile before deciding where to focus
- Preparing for a board or investor conversation about a 12–18 month strategic pivot
- Building a living, evidence-backed knowledge base about a company or market that can be revisited as new information comes in

## Modes

Forge operates in one of two modes, determined during Phase 0 intake.

**Blackbox** (default) — an outsider's view, built entirely from public sources (Tiers 2–5 of the evidence hierarchy). Used whenever no internal materials are supplied.

**Grounded** — triggered when the user provides internal materials (a folder path or pasted content) at intake. Internal materials become Tier 1 evidence and are treated as source of truth: product-audit findings, competitive comparisons, and gap analysis are checked against them first. External research (Tiers 2–5) then corroborates or challenges what the internal materials say — it doesn't substitute for them.

In both modes, every claim in the output carries a provenance tag — which source tier it came from, and in Grounded mode, whether it's internally-sourced or externally-inferred — so the reader always knows what's verified versus outside-in analysis.

## Evidence Hierarchy

Forge weighs evidence by source, not just by whether it supports a claim. When sources conflict, the higher tier wins.

| Tier | Source | Notes |
|---|---|---|
| 0 | User-supplied at intake | Ground truth; tagged as user-asserted vs. independently corroborated |
| 1 | Internal materials | Only if supplied — triggers Grounded mode |
| 2 | VC/investor public content | Only if the company is venture-backed |
| 3 | Company's own public presence | Site, product docs, press releases, job postings — open roles are a real roadmap signal |
| 4 | Competitive & industry/market sources | |
| 5 | General web research | Fills whatever gaps remain after Tiers 0–4 |

All evidence-gathering follows the free, ToS-safe sourcing policy in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/evidence-sourcing.md` — official filings and public pages only, never scraped or paywalled data.

## Revise Mode

Before starting the full workflow, check whether a Forge artifact already exists for this company. If one does, enter revise mode instead of starting over.

1. **Read the existing document.** Load the current artifact content to understand what's already been researched and synthesized — company context, product audit, competitive landscape, opportunity synthesis, mode, and stage.
2. **Ask what to revise.** Present the sections found and ask what the user wants to update. Common revision goals:
   - **Refresh evidence** — re-run Researcher against new developments (funding news, a competitor launch, a new product release)
   - **Add or adjust an opportunity** — bring in a new expansion direction, or revise TAM/SAM/SOM and risk ratings for an existing one
   - **Incorporate internal materials** — the user now has internal content to add, flipping the document from Blackbox to Grounded mode
   - **Update company stage** — the company has moved stages (e.g. closed a funding round), which reweights the risk framework
3. **Edit surgically.** Invoke the `forge:revision` agent with the specific directive — there is no command for it; the orchestrator calls it when a change upstream invalidates records downstream. Only the affected sections change — everything else is preserved untouched.
4. **Republish and review.** Republish the artifact in place (same link) and increment the version — minor bump for content edits, major bump for a structural change (opportunity added/removed, mode or stage change). Present what changed to the user.

If the user explicitly asks to start a new Forge document rather than revise, proceed with the full workflow below even if a prior artifact exists.

## Stages

Forge is a six-stage loop: **Frame → Ground → Decide → Define → Assign →
Reconcile**. Three stages are built; the rest are in progress (see the repo's
ROADMAP).

- **Frame** (`/forge:frame`) — triage the request, pick a route, name a
  decider. Writes `charter.md`. See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/triage.md`.
- **Ground**, system lane (`/forge:delta`) — read the codebase and report what
  it does today versus what the request needs. Writes `delta.md`. See
  `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/delta-statement.md`.
- **Ground**, market lane (`/forge:research`) — verify a claim or explore an
  idea. The research workflow below is this lane.
- **Decide** (`/forge:decide`) — build the case, work the gate questions,
  record a verdict. Writes `decision-record.md`. See
  `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/decision-record.md`.
- **Define** (`/forge:define`) — turn a verdict into a spec an agent can
  execute, or `--audit` an existing spec against the Ready-for-Agent contract.
  **Both modes settle the handoff template first and ask which to use** —
  Forge's default, one the project maintains, one inferred from existing specs,
  or a path the user supplies — unless `--template` was given or the project
  has adopted `.forge/template.md`.
  See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/rfa-contract.md` and `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/state-inventory.md`.

### Conventions come first

Before writing anything into a repository, find out whether it already has a
way of doing this. Many projects have their own spec directory, decision
records, numbering scheme and acceptance-criteria format — and where they do,
**Forge adopts theirs rather than adding a second system.** See
`${CLAUDE_PLUGIN_ROOT}/skills/forge/references/conventions.md`.

The rule that matters most: *don't become another document.* A project with a
stated precedence order between its documents does not need a competitor to
it, and the newest document is the one nobody updates. Forge's stages map onto
house artifacts — the delta into the spec's problem section, the verdict into
the decision-record directory, Reconcile into whatever outcome section already
exists.

Detection is cached in `.forge/conventions.md`, which is configuration rather
than a document: it records where things go, never what was decided.

### Working directory

Only when a project has no convention of its own does Forge use its own
layout: `.forge/<slug>/` holding charter, delta, research and decision record
together, in the repository so the records are reviewable in a pull request
next to the change they justify.

Standalone research with no charter is the exception and persists to
`./research/`, since explore mode usually runs before there's a request at
all.

The research workflow below is Ground's market lane plus the case half of
Decide. When a charter exists, read it first: its route determines how much of
that workflow runs.

### Routing by charter

If `charter.md` exists for this request, honor its route rather than running
the full workflow:

| Route | What runs |
|---|---|
| **Trace** | None of the workflow below. The system lane only (`/forge:delta`) |
| **Weigh** | A scoped subset: the one competitive or market question the request turns on. Not the full audit |
| **Full** | The whole workflow below |

If no charter exists and the user asks for company or market research
directly, run the workflow as written — that's the standalone research entry
point and it doesn't require a charter.

## Workflow

### Phase 0: Intake

If a `charter.md` already exists, read it first — it answers the scope, route,
mode, and decider questions, and re-asking them is the fastest way to make the
loop feel like paperwork. Ask only what the charter doesn't cover.

Otherwise, ask the following questions directly. Only infer an answer when the user leaves it blank — never skip asking outright.

1. **Company name** — the subject of this analysis. If there's no existing company (a standalone idea), note that explicitly; Phase 2 (Product Audit) is skipped.
2. **Goal** — why the user is doing this analysis (e.g. strategic planning, investment evaluation, interview or board preparation). Shapes tone and depth, not scope.
3. **Company stage** — ask directly via AskUserQuestion: Idea, MVP/Bootstrapped, Pre-PMF, Post-PMF, or Scale/Growth (post Series A). If left blank, infer it during Phase 1 from funding evidence rather than asking again — confirm the inferred stage with the user rather than assuming silently.
4. **Recent news or updates** the user is aware of that may not be publicly indexed. Captured as Tier 0 evidence.
5. **Internal notes or content** — a folder path or pasted text. If provided, this triggers Grounded mode (see Modes).
6. **Scope** — the whole company, or a specific product/business unit.
7. **Known competitors** already on the user's radar — seeds Phase 3 rather than starting blind.
8. **Focus angle**, if any — a specific direction the user wants the synthesis to lean into.
9. **Time horizon** — near-term (12 months) or longer-range (3–5 years). Shapes how opportunities in Phase 5 get framed.

Do not proceed until company name, goal, and scope are answered. Everything else can be filled in during research.

### Phase 1: Company & Strategy Context

Invoke the `forge:researcher` agent via the Agent tool, passing the company name, scope, and any Tier 0 answers from Phase 0. The agent walks the evidence hierarchy (Tiers 1–5) and returns:

- The company's stated or implied strategy (mission, strategic pillars, business model)
- Funding status and, if venture-backed, the lead investor(s) and their public commentary
- An inferred company stage, if Phase 0 left it blank — present it to the user for confirmation

Persist findings to `./research/` so later phases and future revisions can reuse them without re-querying.

### Phase 2: Product Audit

Skip this phase entirely if there's no existing product (the standalone-idea case flagged in Phase 0). Otherwise:

1. Build a capability inventory — what the product does today, organized by area.
2. Identify gaps — where the product is thin, weak, or missing something a customer would expect.
3. Mine customer voice — app store reviews, G2/Capterra/Trustpilot, Reddit/forum threads, support-community complaints. Prioritize direct customer language over inferred pain points.
4. Note strengths as well as gaps — a credible audit isn't just a list of weaknesses.

See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/product-audit.md`. In Grounded mode, check internal materials first — if an internal roadmap or backlog already documents a gap, cite that over an inferred one.

### Phase 3: Competitive Landscape

1. Identify named competitors — start from what the user provided at intake, then expand via `forge:researcher`.
2. Build a positioning map — the 2–3 axes that best differentiate players in this space, and where each one sits.
3. Compare features and pricing where evidence supports it.
4. Find analogous-company patterns — comparable companies that pursued a similar expansion, and what happened. This is reference-class reasoning that feeds Phase 5, not just a competitor list.

See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/competitive-analysis.md`.

### Phase 4: Market & Industry Trends

1. Identify the growth rate (CAGR) of the relevant market segment — expanding, flat, or contracting.
2. Note regulatory tailwinds or headwinds specific to the segment — this is load-bearing in regulated industries (see the regulatory floor in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/risk-framework.md`).
3. Note any technology or buyer-behavior shifts that create or close the opportunity window.

Findings here directly inform the market/timing and regulatory/compliance risk ratings in Phase 5.

### Phase 5: Opportunity Synthesis

For each opportunity identified (an expansion direction, a new product idea, or a specific gap worth closing):

1. **Size it.** TAM (top-down triangulated with bottom-up where data allows), SAM (narrowed to the reachable segment), and SOM (realistic capture given competitive intensity and company stage). State methodology and sources explicitly, not just a number. See `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/market-sizing.md`.
2. **Rate the five risks** — market/timing, adoption, execution, competitive, regulatory/compliance — each Low/Medium/High with specific evidence. Weight them by company stage per `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/risk-framework.md`, applying the regulatory floor in regulated industries regardless of stage.
3. **Note supporting or undermining data** — analogous-company outcomes, willingness-to-pay signals, unit-economics directionality — anything that reinforces or complicates the case.
4. **Tag provenance** on every claim, per the Evidence Hierarchy — user-supplied, internally-grounded, or externally-inferred.

Rank opportunities relative to each other rather than presenting them as an undifferentiated list. If the user's goal or focus angle (Phase 0) narrows this to one clear opportunity, synthesis can center on that one instead of a ranked set.

### Phase 6: Publish Artifact

Assemble the researched and synthesized content into the artifact, with a visible header showing company name, mode (Blackbox/Grounded), stage, and version (v1.0 for a new document). Publish via the Artifact tool.

Share the published link with the user and summarize what was produced. Before treating any 12–18 month expansion plan as final, work the six gate questions in `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/risk-framework.md` — adversarially, as a skeptic would.

## Related Commands

- `/forge:frame [request]` — stage 1. Triage, route, decider, charter
- `/forge:delta [area]` — stage 2, system lane. What the code does vs. needs to do
- `/forge:decide [--case-only]` — stage 3. Case, gate questions, verdict
- `/forge:define [--audit <spec>]` — stage 4. Author a spec, or audit one
- `/forge:research [input]` — standalone evidence pass, in one of two modes. **Verify** (the default) tests a claim you already have. **Explore** maps a space you don't — an idea, a hunch, or a theme from internal signals — and returns a landscape plus a proposed triage rather than a verdict on a claim. The mode is inferred from the input; `--explore`, `--verify`, and `--from-theme <id>` override it. Explore mode runs before there is an ask and feeds intake rather than requiring it.

## Additional Resources

Reference guides live at `${CLAUDE_PLUGIN_ROOT}/skills/forge/references/`.
**Always reference them by that absolute form, never as a bare `references/…`
path.** The plugin is installed outside the project a session runs in, so a
relative path resolves to nothing and the guide is silently skipped —
`${CLAUDE_PLUGIN_ROOT}` is substituted when the content loads.

- `conventions.md` — detecting and adopting a project's existing convention
- `handoff-template.md` — template resolution order, and the thinner-than-contract case
- **The shipped default template** lives outside `references/`, at
  `${CLAUDE_PLUGIN_ROOT}/skills/forge/templates/spec.md`. It is the handoff
  shape, with each section mapped to the contract check it serves. Read it
  rather than reconstructing it; copy it to `.forge/template.md` to adopt and
  adapt it
- `rfa-contract.md` — the nine checks, EARS patterns, and audit discipline
- `state-inventory.md` — the states to walk, durable IDs, auditing for gaps
- `triage.md` — the three triage questions, the four routes, and re-routing
- `delta-statement.md` — the five fields, citation discipline, re-route signals
- `decision-record.md` — verdict types, required fields, the no-go condition
- `evidence-sourcing.md` — free/ToS-safe sourcing policy for all evidence-gathering
- `market-sizing.md` — TAM/SAM/SOM methodology
- `risk-framework.md` — five-risk framework, stage weighting, regulatory floor, and the six gate questions at Decide
- `product-audit.md` — capability inventory, gap analysis, customer-voice mining
- `competitive-analysis.md` — positioning map, analogous-company pattern matching
