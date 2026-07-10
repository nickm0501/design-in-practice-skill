# Phase 0-1: Scope and Dimension

## Phase 0: Scope

Never start searching on a bare domain name. Get four things from the user
first — ask directly, don't guess silently:

1. **Domain** — the industry, market, technical field, or segment. If the
   user gave something broad ("healthcare", "developer tools"), ask whether
   they already have a narrower angle or want you to explore broadly first.
2. **Purpose** — why they want this. The purpose changes what "evidence"
   even means:
   - *Investment thesis* → weight market size, growth, funding activity,
     competitive moats.
   - *Product/feature opportunity* → weight unmet user needs, workflow
     gaps, willingness to pay.
   - *Competitive intelligence* → weight the solution landscape more than
     the academic evidence map.
   - *Academic/technical curiosity* → weight the evidence map, treat the
     solution landscape as secondary.
   - *Policy/regulatory* → weight practitioner and government sources over
     vendor marketing.
3. **Audience** — who this is for (just the user, a team, an investor memo,
   a customer-facing doc). Affects tone and how much to persist to disk.
4. **Depth** — a quick scan (one pass, chat summary, maybe one artifact) vs.
   a deep dive (full artifact set, multiple source lanes, hypothesis cards).
   If unstated, default to a quick scan and offer to go deeper.

If the user already supplied enough for one of these in their request,
don't re-ask it — restate your understanding compactly and ask only for
what's missing. This is a confirmation step, not an interview.

Write `00-scope.md` from `assets/scope-template.md` only once these four
are settled, and only if the depth warrants a persisted artifact.

## Phase 1: Dimension

The dimensioning step exists because "research healthcare" or "research
developer tools" collapses onto whatever the first search result surfaces.
Decompose the domain into axes *before* searching so the search can explore
combinations deliberately, the same way you'd avoid jumping straight to "AI
tutor" in an education-domain search.

Generic axes (adapt names to the domain — these are starting lenses, not a
fixed schema):

```text
Actor / Beneficiary:  who experiences the problem (persona, role, org type, size)
Outcome:               what result they're trying to get (job-to-be-done)
Context / Setting:     where/when this happens (channel, environment, workflow stage)
Barrier:                what's currently blocking the outcome (cost, skill, access, trust, regulation)
Mechanism / Technology: what kind of intervention could plausibly help
Stakeholder:            who else is affected (payer, regulator, decision-maker, downstream user)
```

Concrete example (developer tools domain):

```text
Actor:      solo indie dev | platform team at a mid-size company | SRE on-call
Outcome:    ship faster | reduce incident MTTR | pass a compliance audit
Context:    CI/CD pipeline | local dev loop | production incident response
Barrier:    tool sprawl | alert fatigue | unclear ownership | cost of switching
Mechanism:  observability | policy-as-code | AI code review | automated rollback
Stakeholder: eng manager (buyer) | security team | finance (cost owner)
```

Don't pick one combination and lock in — the point is to have the axes
available so Phase 2-5 can explore several cells, not to prematurely
converge on "AI code review for SREs" before there's evidence.

Present the dimension table back to the user compactly and ask if it
matches how they think about the space, or if an axis is missing/wrong.
This is a fast check, not a full Socratic session — one round is usually
enough before moving to Phase 2.
