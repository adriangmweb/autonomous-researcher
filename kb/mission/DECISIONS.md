# Decision Log

Significant research and engineering decisions, their rationale, and expected impact.

| # | Date | Type | Decision | Summary |
|---|---|---|---|---|
| D001 | 2026-02-06 | ENGINEERING | Dual-flow project structure | Separate research (hypotheses, experiments, benchmarks) from engineering (features, investigations, implementations) |
| D002 | 2026-04-02 | RESEARCH | Lotus failed from capture, not demand | 5 compound structural weaknesses in monetization/GTM, not product/market failure |
| D003 | 2026-04-02 | RESEARCH | AI pricing intelligence as revival strategy | Strategy B (PriceScope) over Strategy A (COSS billing rebuild) based on 6-dimension scorecard |

---

## D001 — Dual-flow project structure

> **Date**: 2026-02-06
> **Type**: ENGINEERING

**Decision**: Organize the knowledge base into two distinct flows — Research and Engineering — under a shared mission layer.

**Reasoning**: Research work (validate approaches with benchmarks) and engineering work (build features, validate in market) have fundamentally different validation criteria. Mixing them creates confusion about what "done" means.

**Alternatives considered**:
- Single flat structure with tags → Too ambiguous, hard to know which process to follow
- Completely separate projects → Too much overhead, loses the feedback loop between flows

**Expected impact**: Clear process for each type of work. Research findings can trigger engineering features. Engineering work can surface research questions. No confusion about whether we need benchmarks or just need to ship.

---

## D002 — Lotus failed from value-capture deficiency, not value-creation failure

> **Date**: 2026-04-02
> **Type**: RESEARCH

**Decision**: Lotus's shutdown was caused by compound structural weaknesses in commercial capture — not by lack of product demand, technical credibility, or market opportunity.

**Reasoning**: Four independent evidence families (L001–L004) converge on the same diagnosis. The 5 root causes are: permissive MIT license, undercapitalization (~$500K), two-person team carrying enterprise-grade scope, weak commercial packaging, and extreme execution concentration. Meanwhile, product traction (1.8k stars, 1,200+ commits, YC backing) and market viability (Lago thriving in same category with 9.5k stars) confirm demand was real.

**Alternatives considered**:
- "No real product" — rejected by repo depth and multi-surface architecture
- "Dead market" — rejected by Lago's success and growing usage-based billing adoption
- "No developer interest" — rejected by star count, contributions, and Product Hunt visibility

**Expected impact**: This diagnosis shapes the entire revival strategy. A resurrection must fix all 5 capture failures, not just iterate on the product.

---

## D003 — AI-native pricing intelligence as revival strategy (PriceScope)

> **Date**: 2026-04-02
> **Type**: RESEARCH

**Decision**: Build an AI-native pricing intelligence platform (Strategy B: "PriceScope") rather than rebuilding Lotus as a COSS billing infrastructure competitor (Strategy A: "Better Lago").

**Reasoning**: E002 scorecard: Strategy B scores 24/30 vs Strategy A's 17/30 across 6 dimensions. Strategy B leads on defensibility (+2), market timing (+2), and competitive distance from Lago (+4). Strategy A has a critical weakness (competitive distance = 1/5) — it re-enters the exact fight Lotus already lost.

**Alternatives considered**:
- Strategy A: COSS billing rebuild with AGPL licensing, more capital, larger team. Rejected due to Lago's 4-year head start, 9.5k-star moat, and the structural inevitability of competing on the same axis.
- Vertical-specific pricing tool (e.g., API companies only) — less scalable
- Consulting-led with software upsell — less scalable
- Embedded pricing inside billing platforms — dependency risk

**Expected impact**: PriceScope avoids direct competition with Lago, rides the AI wave for "why now", targets a higher-margin intelligence layer, and addresses all 5 of Lotus's failure causes.
