# EURelocRadar

> A daily-scraped jobs board surfacing big-tech roles in Europe that explicitly support relocation, built around a tri-state classification rule engine (`Supports` / `Unknown` / `Doesn't`).

**Status**: pre-implementation (SPECCED, 2026-05-11)
**Audience**: software engineers outside the EU, without EU citizenship or pre-existing right to work in Europe, seeking relocation roles.

---

## What this is

EURelocRadar aggregates engineering job ads from EU-headquartered tech companies (starting with Delivery Hero and Glovo) and **extracts the relocation signal** from each job description. Every role is classified into one of three states:

- **Supports** — the job description explicitly says relocation / visa sponsorship is offered.
- **Doesn't** — the description explicitly requires existing right to work, EU/EEA citizenship, or "no sponsorship".
- **Unknown** — no clear signal in the description. This is the default; we never default to `Supports`.

The wedge against LinkedIn / Indeed / Arbeitsamt is the **classification rule engine** — they list the jobs but don't surface relocation as a structured, filterable field.

## Repo layout

```
docs/
├── prd-v0.md                            ← v0 Product Requirements
└── validation/
    └── IDEA-002-validation.md           ← Pre-spec validation (verdict: GREEN)
```

Implementation files will land at the repo root once Phase 2 (Tech Design) completes.

## Current state

- v0 PRD written: [`docs/prd-v0.md`](docs/prd-v0.md)
- Validation passed (GREEN): [`docs/validation/IDEA-002-validation.md`](docs/validation/IDEA-002-validation.md)
- v0 epic: [#1](https://github.com/mrshousha/EURelocRadar/issues/1)
- Story tickets: filed under the `v0` label after `/tickets-batch` completes
- Source idea capture: [mrshousha/apexyard#14](https://github.com/mrshousha/apexyard/issues/14)
- Portfolio management: tracked in the [ApexYard ops fork](https://github.com/mrshousha/apexyard/tree/main/projects/eurelocradar)

## v0 scope at a glance

| | |
|---|---|
| **First scraper targets** | Delivery Hero, Glovo |
| **Classification** | Tri-state: `Supports` / `Unknown` / `Doesn't`. Default `Unknown`. |
| **UX** | Read-only static page with a sortable jobs table |
| **Cadence** | Daily scrape, unattended cron |
| **Out of v0** | Search / filter UI, user accounts, email alerts, RSS, additional scrapers |
| **Kill threshold** | < 50 unique visitors in 30 days post-launch (across 3 seed communities) |
| **Positive signal** | 100+ unique visitors/week sustained for 4 consecutive weeks |

See [`docs/prd-v0.md`](docs/prd-v0.md) for the full requirements (R-1 through R-9), classification rules, success metrics, risks, and open questions.

## Owner

Mohamed Shousha (solo).
