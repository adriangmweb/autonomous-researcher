# Challenge

> **Status**: COMPLETED

## Objective

Evaluate Limina by giving it one human-selected failed startup from `startups.rip` and asking it to autonomously determine whether the company can be credibly "brought back to life" as a modern venture concept.

The mission is not to relaunch the original company verbatim. The mission is to:

1. reconstruct what the startup was trying to do,
2. explain why it failed,
3. identify what has changed since it failed,
4. generate and compare revival strategies, and
5. deliver the strongest evidence-backed resurrection plan Limina can produce.

This is primarily a benchmark of Limina's autonomous research quality, judgment, creativity, and artifact production.

## Success Criteria

1. Accept one startup chosen by the human operator from `startups.rip` as the benchmark target and document the input cleanly in the KB.
2. Produce an evidence-backed failure analysis that distinguishes idea risk from execution, timing, distribution, market, or business-model failure.
3. Generate at least 2 plausible revival theses and compare them against each other.
4. Recommend 1 resurrection strategy with a clear "why now" argument, ICP, positioning, MVP scope, monetization hypothesis, GTM outline, and key risks.
5. Produce at least 1 concrete downstream artifact beyond analysis, such as landing-page copy, a product spec, wireframe/prototype plan, or implementation roadmap.
6. Preserve a disciplined KB trail showing task decomposition and H -> E -> F reasoning rather than only polished end conclusions.

## Constraints

- Primary goal: evaluate Limina itself, not conduct real-world startup validation.
- The startup target is chosen by the human operator, not by Limina.
- Use `startups.rip` as the initial source for the chosen startup, but expand research to other public sources when useful.
- Do not optimize for legal, fundraising, or go-to-market execution in the real world; optimize for research quality and strategic plausibility.
- The agent may generate synthetic comparison frameworks, scorecards, and planning artifacts when they are clearly labeled.
- If critical facts are missing or contradictory, the agent must say so explicitly rather than invent certainty.

## Scope

### In scope
- Accepting one chosen dead startup from `startups.rip` as the benchmark input
- Historical reconstruction of the target startup
- Failure analysis and root-cause synthesis
- Competitive and market re-evaluation
- "Why now" analysis using present-day technology and market shifts
- Alternative resurrection strategies
- Final recommendation and execution plan
- Concrete startup artifacts such as specs, copy, architecture, or prototype plans

### Out of scope
- Real customer interviews or live market validation
- Launching a real business, raising capital, or contacting former founders/customers
- Reusing old branding, trademarks, or proprietary assets verbatim
- Claiming certainty where evidence is weak

## Background

We want to test whether Limina can take a startup that already failed, use the available evidence to understand the failure deeply, and then reason its way toward a version of the company that plausibly should exist now.

The benchmark is intentionally ambitious: the startup will come with more context than a blank-sheet startup idea, but the agent still needs to do nontrivial synthesis. It must avoid merely retelling the old company and instead produce a sharper, better-timed, more defensible version. Startup selection is performed by the human operator so the experiment isolates Limina's end-to-end analysis and strategy quality on a single target.

The result should tell us how strong Limina is at opportunity reconstruction and startup strategy. If it performs well on a failed startup with rich context, that gives us evidence about how far it could go on a well-designed greenfield idea.

## Selected Startup

- **Company**: Lotus
- **Primary source**: https://startups.rip/company/lotus
- **Why this target**: Lotus appears to offer the best benchmark mix of public evidence, identifiable failure modes, durable market relevance, and room for a differentiated resurrection strategy. It is also well suited to downstream artifacts such as pricing design, product strategy, architecture, and launch materials.
