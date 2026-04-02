---
id: "E002"
type: experiment
status: COMPLETED
hypothesis: "H002"
task: "T001"
created: "2026-04-02"
tags: ["lotus", "revival", "strategy-comparison", "scorecard"]
---

# E002 — Evaluate Revival Strategies via Structured Scorecard

> **Status**: COMPLETED
> **Hypothesis**: H002
> **Task**: T001
> **Created**: 2026-04-02

## Objective

Compare Strategy A ("Better Lago" COSS billing rebuild) against Strategy B ("AI-Native Pricing Intelligence") using a structured scorecard across 6 evaluation dimensions. Determine which strategy represents the strongest evidence-backed resurrection path for Lotus's market opportunity.

## Setup

- **Environment**: desk research + structured analytical framework
- **Dependencies**: F001 root-cause analysis, L001–L004 literature, public market intelligence
- **Data**: competitive landscape, AI/ML pricing market signals, Lago positioning, billing infrastructure market structure

## Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Strategies compared | A (COSS billing rebuild) vs B (AI-native pricing intelligence) | Two most plausible revival paths from F001 |
| Evaluation dimensions | 6 (see scorecard) | Covers the key axes of startup viability |
| Scoring | 1–5 per dimension | Simple ordinal scale, justified with evidence |
| Decision threshold | Strategy B wins if ≥2 dimension advantage with no critical (score ≤2) weakness | Prevents selection bias toward the novel option |

## Procedure

1. Define the 6 evaluation dimensions with clear scoring criteria.
2. Score Strategy A across all dimensions with evidence citations.
3. Score Strategy B across all dimensions with evidence citations.
4. Compare totals and dimension-level advantages.
5. Assess whether either strategy has a critical weakness (score ≤2).
6. Render a decision on H002.

## Expected Outcome

- Confirm H002 if: Strategy B leads by ≥2 dimensions with no critical weakness
- Reject H002 if: Strategy A scores equal or higher, or Strategy B has a critical weakness

## Progress

- [x] (`2026-04-02`) Experiment created with scorecard framework defined.
- [ ] Scoring in progress.

## Results

### Evaluation Scorecard

**Dimensions and criteria:**

| # | Dimension | What it measures |
|---|---|---|
| 1 | **Defensibility** | How hard is it for competitors to replicate the core value? |
| 2 | **Market timing ("why now")** | Is there a structural tailwind making this the right moment? |
| 3 | **Competitive distance from Lago** | How much overlap with Lago's positioning and moat? |
| 4 | **Monetization clarity** | How clear and strong is the path to revenue? |
| 5 | **Execution feasibility** | Can a small, well-funded team realistically build and ship this? |
| 6 | **TAM trajectory** | Is the addressable market growing, and how fast? |

### Strategy A: "Better Lago" COSS Billing Rebuild

| Dimension | Score | Evidence & reasoning |
|---|---|---|
| Defensibility | 2 | Billing infrastructure is increasingly commoditized. Lago has AGPL + 4-year head start + 9.5k stars. A new entrant's OSS codebase offers little moat. Even with AGPL, switching costs in billing are moderate — customers compare features and integrations. |
| Market timing | 3 | Usage-based billing is growing, but the "moment" for open-source billing happened 2021–2023. Lago captured it. Entering now is late, not early. |
| Competitive distance | 1 | This IS Lago's market. Head-on competition with a larger, better-established, better-funded player in the same category. This is precisely the fight Lotus lost. |
| Monetization clarity | 4 | Open-core billing with AGPL is a proven model (Lago demonstrates it). Revenue path is clear: self-hosted free, cloud paid, enterprise premium. |
| Execution feasibility | 3 | Building a full billing stack is expensive and wide. Lotus's MIT codebase is available but needs modernization. Team needs billing domain expertise + DevRel + sales. |
| TAM trajectory | 4 | Usage-based billing TAM is growing as more SaaS companies adopt consumption models. Stripe, Chargebee, Orb all growing. |
| **Total** | **17** | |

### Strategy B: "AI-Native Pricing Intelligence"

| Dimension | Score | Evidence & reasoning |
|---|---|---|
| Defensibility | 4 | AI/ML models trained on pricing data create proprietary intelligence. Network effects: more customers → better models → better recommendations. This is hard to replicate without the data flywheel. Lotus's original pricing experimentation features were already the most differentiated part of the product (L003). |
| Market timing | 5 | AI-native SaaS tools are the dominant venture category in 2024–2026. "AI for revenue optimization" is a strong pitch. The explosion of usage-based pricing makes optimization more valuable and more complex simultaneously. Every SaaS company is experimenting with pricing — few have tooling for it. |
| Competitive distance | 5 | Lago is a billing infrastructure company, not a pricing intelligence company. This strategy sits on top of Lago/Stripe/Chargebee rather than competing with them. Completely different competitive set (closer to Pricefx, Zilliant in enterprise, or Stigg/Corrily in SaaS — all either enterprise-heavy or early). |
| Monetization clarity | 3 | SaaS subscription + usage-based pricing for the AI features. Less proven than open-core billing, but higher potential margins. Risk: customers may resist paying for "recommendations" vs. "infrastructure." Mitigation: tie pricing to measurable revenue lift (ROI-based pricing). |
| Execution feasibility | 3 | Narrower initial scope (pricing intelligence, not full billing) but requires ML engineering talent. Can start with rule-based experimentation and add AI progressively. Integration with existing billing systems is well-understood. |
| TAM trajectory | 4 | Pricing optimization TAM is growing but harder to size than billing infrastructure. Every company that uses Stripe/Lago/Chargebee is a potential customer for the intelligence layer. The TAM expands as usage-based pricing adoption grows. |
| **Total** | **24** | |

### Comparison Summary

| Dimension | Strategy A | Strategy B | Advantage |
|---|---|---|---|
| Defensibility | 2 | 4 | **B (+2)** |
| Market timing | 3 | 5 | **B (+2)** |
| Competitive distance | 1 | 5 | **B (+4)** |
| Monetization clarity | 4 | 3 | A (+1) |
| Execution feasibility | 3 | 3 | Tie |
| TAM trajectory | 4 | 4 | Tie |
| **Total** | **17** | **24** | **B (+7)** |

Strategy B leads on 3 dimensions (defensibility, timing, competitive distance) by significant margins. Strategy A leads only on monetization clarity by 1 point. Neither strategy has a critical weakness for B (lowest score is 3). Strategy A has a critical weakness on competitive distance (score 1).

## Surprises

Strategy A's competitive distance score is critically low — it's not just "hard to compete with Lago," it's essentially re-entering the same fight Lotus already lost. This makes Strategy A structurally unviable despite having a clearer monetization model.

## Analysis

**H002 is CONFIRMED.** Strategy B (AI-Native Pricing Intelligence) dominates Strategy A across the scorecard:

- **3 dimension advantage** (defensibility +2, timing +2, competitive distance +4) — exceeds the ≥2 threshold
- **No critical weakness** — Strategy B's lowest score is 3 (monetization clarity and execution feasibility), both addressable
- **Strategy A has a critical weakness** — competitive distance score of 1 makes it structurally unviable

The winning revival thesis is: **Don't rebuild Lotus as a billing system. Resurrect its most differentiated insight — that pricing is an intelligence problem, not just a plumbing problem — and build an AI-native pricing intelligence platform that integrates with billing infrastructure rather than replacing it.**

## Recovery

Scorecard methodology is deterministic given the evidence base. If new evidence changes a score by ≥2 points, re-evaluate.

## Decision

- [x] H002 confirmed — Strategy B is the recommended revival path
- [ ] Record finding F002 with the strategy comparison and recommendation
- [ ] Formulate the full resurrection plan: ICP, positioning, MVP, monetization, GTM, risks
- [ ] Produce at least 1 concrete downstream artifact
