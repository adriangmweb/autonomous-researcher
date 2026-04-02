---
id: "K001"
type: knowledge-card
source_mission: "codex/startup-revival-experiment"
domain: "startup-analysis"
confidence: 0.85
created: "2026-04-02"
valid_from: "2026-04-02"
last_validated: "2026-04-02"
status: ACTIVE
superseded_by: null
related_cards: ["K002", "K003"]
description: "Compound root-cause analysis prevents oversimplified failure narratives — use when analyzing why a startup or project failed"
tags: ["failure-analysis", "root-cause", "startup", "methodology"]
---

# K001 — Compound Root-Cause Analysis for Startup Failures

> **Source mission**: codex/startup-revival-experiment
> **Date**: 2026-04-02
> **Domain**: startup-analysis
> **Confidence**: 0.85

## Key Finding

Startup failures almost never have a single root cause. Analyzing compound structural weaknesses (typically 3–5 interacting factors) produces far more actionable diagnoses than single-cause narratives.

## Context

When analyzing Lotus (open-source billing startup, YC W21), initial narratives suggested "no market" or "no product." Systematic multi-source evidence analysis revealed 5 interacting structural causes, none of which alone was fatal.

## What Works

- **Multi-source triangulation**: Use 4+ independent evidence families (product artifacts, market comparables, team signals, financial indicators) to cross-validate each proposed cause.
- **Distinguish value-creation from value-capture failures**: A product with traction (stars, commits, user activity) that still fails has a capture problem, not a creation problem. This distinction completely changes the revival strategy.
- **Name each cause explicitly**: For Lotus: (1) permissive licensing, (2) undercapitalization, (3) team too small for scope, (4) weak commercial packaging, (5) no GTM bandwidth. Each becomes a design constraint for any revival.

## What Doesn't Work

- **Single-cause narratives** ("they ran out of money" or "no market fit") — too reductive to guide action.
- **Ignoring comparable survivors**: If a company in the same space is thriving (Lago vs Lotus), the market isn't dead. The failure is structural, not categorical.

## Conditions

Applies when: analyzing any failed venture, project, or product where public evidence exists.
Does NOT apply when: the failure is genuinely exogenous (regulatory shutdown, force majeure) or when no comparable survivor exists for triangulation.

## Pitfalls

- **Survivorship bias in comparables**: The surviving company may have succeeded for reasons unrelated to the failed company's weaknesses. Use comparables as existence proofs for market demand, not as playbooks.
- **Recency of repo activity can be misleading**: Bot activity, dependency updates, or forks can create false signals of active development.

## Evidence

- F001: Lotus failed from value-capture deficiency, not value-creation failure
- E001: Four evidence families converge on monetization/GTM mismatch
- D002: Decision documenting the 5 compound structural weaknesses
