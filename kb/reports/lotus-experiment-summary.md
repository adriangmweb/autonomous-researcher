---
id: ""
type: report
status: Shared
created: "2026-04-02"
tags: ["lotus", "team-summary", "experiment", "limina"]
---

# Lotus Experiment Summary

> **Date**: 2026-04-02
> **Status**: Shared

## Summary

We ran Limina end to end on a failed startup from `startups.rip` to test whether it could autonomously reconstruct a viable modern company from a dead one. The target was Lotus, an open-source billing and pricing infrastructure startup.

The mission completed successfully. Limina did not simply recommend "Lotus but better." It diagnosed Lotus as a company that failed to capture value from a real market opportunity, then proposed a stronger adjacent company thesis: an AI-native pricing intelligence platform ("PriceScope") that sits on top of billing systems instead of competing directly with billing infrastructure vendors.

## Context

The purpose of this experiment was to evaluate Limina itself, not to validate a real startup in market. We wanted to see how far the system could go autonomously when given:

- a failed startup with substantial public evidence,
- a clear mission,
- a persistent KB process,
- and enough freedom to research, reason, compare strategies, and produce artifacts.

Lotus was selected because it offered a strong benchmark mix of evidence richness, identifiable failure modes, market relevance, and room for a credible resurrection thesis.

## What Limina Produced

- A failure-mode diagnosis:
  Lotus failed from value-capture weakness, not lack of demand.
- A structured research chain:
  literature -> hypotheses -> experiments -> findings -> review -> strategic plan
- A strategy comparison:
  rebuilding Lotus as COSS billing infrastructure vs. repositioning into AI-native pricing intelligence
- A final resurrection plan:
  `PriceScope`, an AI pricing intelligence layer for SaaS companies using Stripe, Lago, Chargebee, or Orb
- A concrete downstream artifact:
  landing-page copy for PriceScope
- Reusable knowledge:
  3 Knowledge Cards plus a mission summary in `shared-knowledge/`

## Core Conclusions

1. Limina can carry a mission from problem framing to strategic recommendation without needing step-by-step human prompting.
2. The strongest output came from diagnosis before ideation. Limina performed best when it had to explain the original failure before proposing the revival.
3. The system showed useful strategic creativity. It did not anchor too literally on the original startup and instead reframed Lotus around its most differentiated insight.
4. The KB discipline helped. The H -> E -> F structure made the output much easier to audit than a normal agent conversation.

## Main Result

The most important substantive conclusion from the mission was:

**Do not revive Lotus as an open-source billing competitor.**
That recreates the same structural fight Lotus already lost.

Instead:

**Revive the opportunity as an AI-native pricing intelligence company.**
The recommended thesis was to build a layer above billing infrastructure that helps SaaS companies optimize pricing, run experiments, estimate revenue impact, and improve monetization.

## What Worked Well

- Clean autonomous progression through the KB workflow
- Strong synthesis from sparse but meaningful public evidence
- Good reframing from "billing infrastructure" to "pricing intelligence"
- Delivery of both analytical and concrete output artifacts
- Successful mission closure with reusable knowledge extraction

## Limitations

- The experiment was desk-research only, not market validation.
- Competitive analysis leaned heavily on Lago as the main comparator.
- Some artifacts were stronger than others; the strategic narrative is more convincing than the quantitative rigor of the scorecard.
- A few content-level inconsistencies remain across files even though validator checks passed.

## Takeaway For The Team

This was a successful Limina benchmark.

The system demonstrated that, given a well-scoped mission and rich enough evidence, it can autonomously:

- diagnose why a company failed,
- separate demand failure from execution failure,
- generate multiple revival paths,
- choose among them,
- produce strategy and artifact outputs,
- and preserve the full reasoning trail in reusable form.

The experiment suggests Limina is already strong at **opportunity reconstruction and strategic synthesis**. The next question is whether it performs equally well on:

- less documented opportunities,
- greenfield ideas,
- and missions that require more original data gathering or implementation work.

## Follow-up

- [ ] Share this summary and the linked core artifacts with the team
- [ ] Run a second benchmark on a startup with a different failure pattern
- [ ] Review the Lotus artifacts critically to score output quality, rigor, and novelty
