---
name: market-research
description: >
  Use when the user wants to research an industry, market, domain, or segment
  to find evidence-backed opportunities — e.g. "research the market for X",
  "map the landscape for X", "find opportunities in [industry]", "build an
  evidence map for X", "who else is solving X", "is there a gap in the X
  market", "do a market scan on X". Runs a structured opportunity-discovery
  workflow that scopes the domain, discovers the domain's authoritative
  source lanes, builds an evidence map and solution landscape from real web
  research, detects gaps, and produces testable hypothesis cards with a
  validation backlog. Domain-agnostic by design — works for any industry,
  technical field, consumer market, or B2B segment, not just tech or
  education. Triggers on explicit invocation via /market-research or
  $market-research, or naturally when the user asks for evidence-based
  market/opportunity research rather than a thinking session.
---

# Market Research — Domain Opportunity Discovery

Turn a broad domain into an evidence-backed map of problems, existing
solutions, gaps, and testable opportunity hypotheses. This is a research
*executor*, not a Socratic partner: it goes out via `WebSearch`/`WebFetch`,
gathers real sources, and produces cited artifacts. (If the user wants a
guided thinking session instead — decomposing a problem with no external
research — that's the `design-science` skill, not this one.)

## Activation

Use for explicit invocation (`/market-research`, `$market-research`) or when
the user clearly wants evidence gathered from outside sources about a
market/domain/industry, not just help thinking through one they already
understand.

On activation:

1. Check for an existing `research/<domain-slug>/` directory before asking
   questions that might already be answered.
2. Determine the domain and run Phase 0 (Scope) before any searching.
3. Work phase by phase — don't jump to hypotheses before an evidence map and
   solution landscape exist.
4. Keep every update chunk-sized: lead with the finding, not the process.
   Surface assumptions you made explicitly so the user can correct them.
5. Cite a real source (URL) for every claim in every artifact. If you can't
   find one, say so — don't fabricate a source or a study.

## Phase Router

Read the linked reference before executing a phase for the first time in a
session.

| Phase | Purpose | Reference |
|---|---|---|
| 0. Scope | Establish domain, purpose, audience, and depth with the user. | [references/scoping.md](references/scoping.md) |
| 1. Dimension | Decompose the domain along actor/outcome/context/barrier/mechanism/stakeholder axes so search doesn't collapse onto the first idea. | [references/scoping.md](references/scoping.md) |
| 2. Source Discovery | Find the domain's own authoritative source lanes (its equivalent of a registry, clearinghouse, standards body, or analyst firm) and check for existing domain-specific skills. | [references/sources.md](references/sources.md) |
| 3. Evidence Map | Search each lane and extract structured findings per source. | [references/evidence-map.md](references/evidence-map.md) |
| 4. Solution Landscape | Map existing commercial/OSS/institutional solutions as a separate evidence class. | [references/solution-landscape.md](references/solution-landscape.md) |
| 5. Gap Detection | Cross the dimension matrix against evidence + solutions to find plausible, important, underserved gaps. | [references/gap-analysis.md](references/gap-analysis.md) |
| 6. Hypotheses | Turn gaps into falsifiable opportunity hypotheses. | [references/hypotheses.md](references/hypotheses.md) |
| 7. Validation Backlog | Convert hypotheses into cheap, prioritized tests with durable-outcome metrics and kill criteria. | [references/validation.md](references/validation.md) |

Backtrack whenever new evidence changes an earlier phase's conclusions —
say which phase you're returning to and why. The scope and dimension
definitions are hypotheses too; expect to revise them as sources surface.

## Hard Gates

Ask for explicit user confirmation before:

- moving from Phase 0/1 into open-ended web research (confirm scope and
  dimensions first — wrong scope wastes every later phase);
- committing to a set of source lanes in Phase 2 if any lane is uncertain,
  paywalled, or requires an account/subscription to access properly;
- fetching large numbers of PDFs or paywalled documents that will burn
  significant time/tokens;
- treating a product's mere existence as evidence that a problem is solved
  (always ask/flag whether efficacy evidence actually exists);
- writing the full artifact set to disk if the user only asked for a quick
  scan (offer the summary first, ask if they want it persisted).

If permission isn't granted, keep working within what's already approved
(dimensioning, reasoning about known sources, drafting) rather than stalling.

## Canonical Artifacts

```text
research/<domain-slug>/
├── README.md              # index + one-paragraph executive summary
├── 00-scope.md             # Phase 0-1 output
├── evidence-map.md         # Phase 3 output
├── solution-landscape.md   # Phase 4 output
├── gap-matrix.md           # Phase 5 output
├── hypothesis-cards.md     # Phase 6 output
└── validation-backlog.md   # Phase 7 output
```

Copy templates from `assets/` and fill them in — don't invent a different
structure per run. Only write files the user's requested depth actually
warrants (see Hard Gates); a quick scan may stop at `00-scope.md` +
`evidence-map.md` + a chat summary.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Treating the domain as a single search term | Decompose into actor/outcome/context/barrier/mechanism/stakeholder combinations first (Phase 1) before searching |
| Only using general web/academic search | Actively look for the domain's own registry/clearinghouse/standards-body/analyst-firm equivalent (Phase 2) |
| Treating product existence as evidence the problem is solved | Log products in the solution landscape separately; ask whether they demonstrably work, not whether they exist |
| Filling a gap-matrix cell just because it's blank | Every gap needs importance + plausibility + user demand + a credible mechanism, not just an empty cell |
| Skipping straight to hypotheses | An evidence map and solution landscape must exist first — hypotheses without evidence are guesses with formatting |
| Making adoption/engagement the primary success metric | Primary metrics are durable outcomes (retention, task success, cost avoided); engagement/usage is secondary at best |
| Fabricating or guessing a source | Every evidence-map/solution-landscape row must cite a real URL found via search; if none exists, say "no evidence found" |
| Running all 8 phases regardless of what was asked | Match phase depth to the user's stated purpose — a "who are the competitors" ask doesn't need hypothesis cards |
