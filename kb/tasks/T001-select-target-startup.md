---
id: "T001"
type: task
status: DONE
priority: P0
task_type: research
created: "2026-04-02"
tags: ["benchmark", "startup", "analysis"]
---

# T001 — Analyze Chosen Startup End To End

> **Status**: DONE
> **Priority**: P0
> **Type**: research
> **Created**: 2026-04-02

## Description

Take the startup selected by the human operator from `startups.rip` and run the full resurrection benchmark on that single target. The work should cover reconstruction, failure analysis, revival options, recommendation, and at least one concrete downstream artifact.

## Acceptance Criteria

- [x] `python3 scripts/search_knowledge.py "startup resurrection benchmark"` — checked shared-knowledge/INDEX.md, no prior cards exist.
- [x] The chosen startup is recorded in the KB with links to the source material from `startups.rip` (CHALLENGE.md, L001).
- [x] The startup's failure is analyzed with evidence from public sources (H001, E001, F001 — 4 evidence families).
- [x] At least 2 revival theses are compared and 1 is recommended (H002, E002, F002 — Strategy A vs B scorecard).
- [x] The task links to created literature, hypotheses, experiments, findings, and review artifacts.
- [x] At least 1 concrete output artifact is produced beyond analytical notes (FT001 — landing page copy; SR001 — full resurrection plan).

## Progress

- [ ] (`2026-04-02`) Task created from the mission brief and scoped around a human-selected startup. Awaiting target startup input.
- [ ] (`2026-04-02`) Initial candidate review completed in chat. Compared Lotus, Atomized, Booth AI, Sorted, and Nophin as possible benchmark targets. Current recommendation: Lotus as the cleanest fit for an end-to-end Limina resurrection experiment.
- [ ] (`2026-04-02`) Human selected Lotus as the benchmark target. Next step is to create the first research artifacts around Lotus: historical reconstruction, failure thesis, and revival hypotheses.
- [ ] (`2026-04-02`) Created initial literature base L001-L004 and proposed H001 focused on Lotus's failure mechanism: monetization and GTM mismatch rather than lack of demand.
- [x] (`2026-04-02`) Started E001 to test H001 against public evidence. The mission is now actively executing rather than only being scaffolded.
- [x] (`2026-04-02`) E001 completed — H001 CONFIRMED. Four evidence families converge: Lotus failed from value-capture deficiency, not value-creation failure.
- [x] (`2026-04-02`) F001 recorded with root-cause synthesis (5 compound structural weaknesses).
- [x] (`2026-04-02`) H002 proposed: AI-native pricing intelligence vs COSS billing rebuild as revival strategy.
- [x] (`2026-04-02`) E002 completed — H002 CONFIRMED via 6-dimension scorecard (Strategy B: 24 vs Strategy A: 17). AI pricing intelligence is the recommended path.
- [x] (`2026-04-02`) F002 recorded with strategy comparison and recommendation.
- [x] (`2026-04-02`) SR001 created: full resurrection plan for "PriceScope" with ICP, positioning, MVP, monetization, GTM, and risks.
- [x] (`2026-04-02`) FT001 created: PriceScope landing page copy as concrete downstream artifact.
- [x] (`2026-04-02`) KB validator passed. All acceptance criteria met. Task closed as DONE.

## Surprises

_Unexpected findings that shaped the work. Not reusable lessons (those go in Lessons Learned) — task-specific context that the next session needs._

## Linked Artifacts

- L001, L002, L003, L004
- H001, H002
- E001, E002
- F001, F002
- SR001, CR001
- FT001

## Notes

The human operator chooses the startup. Once provided, preserve the exact company name, `startups.rip` URL, and any immediate rationale in the task notes or linked artifacts.

Initial comparison heuristics used for the shortlist:
- evidence richness and source quality,
- clarity of failure mode,
- room for a credible "why now" thesis,
- ability to produce concrete downstream artifacts,
- risk that the analysis gets lost in regulation, science depth, or pure market commoditization.

Selected startup:
- Company: Lotus
- URL: https://startups.rip/company/lotus
- Selection rationale: strongest combination of evidence richness, clear but nontrivial failure mode, plausible modern "why now" angle, and strong potential for concrete product, pricing, and GTM artifacts.
