# Daily scraper for big-tech job ads with relocation tags — Validation

**Date**: 2026-05-11
**Source**: IDEA-002 (`projects/ideas-backlog.md`)
**Verdict**: **GREEN** — Clear unmet need, defensible differentiator (the relocation-classification rule engine is the moat, not the aggregation), well-scoped 1-2 day first slice. One soft edge to firm up at `/write-spec` time: the kill criterion needs an explicit window + source.

## Starting context

IDEA-002 — Daily scraper for big-tech job ads with relocation tags (New Product, 2026-05-11). Daily-scraped jobs board surfacing big-tech roles that explicitly support relocation, with a tri-state rule (Supports / Unknown / Doesn't) and tags for stack, role, and seniority — aimed at software engineers back home seeking to work abroad.

## Q1. Target user

Engineers outside Europe without EU citizenship or pre-existing right to work in the EU — mainly engineers in countries like Egypt, but the same constraint applies to any engineer without EU work rights. Seniority and tech stack are deliberately NOT scoping axes: company career pages list all seniorities and stacks, so the product's classification rules behave identically regardless of which subsegment uses it.

> *Strong after sharpening. Initial read mistook breadth for vagueness — in fact the cohort is naturally defined by the legal constraint (no EU work rights), and the product's features don't change by sub-segment. Distribution can happen across multiple non-EU engineering communities simultaneously (Reddit `/r/cscareerquestions` + `/r/EuropeMigration`, Telegram groups in Egypt / India / Brazil / SE Asia, X, HackerNews) — no need for a single artificial beachhead.*

## Q2. Current alternative

A mix of every company website + LinkedIn + Indeed + Arbeitsamt. Engineers have to scan each site individually AND read every job description in full to find — usually in a footnote — whether the role offers relocation. Extremely time-consuming. Nothing aggregates *with* the relocation signal surfaced.

> *Strong. The differentiator clarified after pushback: existing aggregators (LinkedIn / Indeed / Arbeitsamt) DO list these jobs, but they don't extract or surface the relocation signal. So the moat is the **classification + tagging**, not the aggregation. That's a defensible BUILD position.*

## Q3. Smallest version

A scraper for a single website.

> *Strong. Well-scoped, fits in 1-2 days, gives a real signal of whether the scraping + classification approach holds up before investing in a multi-source taxonomy.*

## Q4. Kill criteria

< 50 unique visitors (implicit window: first 30 days post-launch).

> *Articulable after one probe. The number is concrete; the window is implicit but reasonable. Soft edge: define the traffic source explicitly at `/write-spec` time — e.g. "< 50 unique visitors in the first 30 days after sharing in 3 specific communities (Reddit r/cscareerquestions, Egypt eng Telegram, /r/EuropeMigration)". This is a spec-time concern, not a validation-blocker.*

## Q5. Build / buy / rent

BUILD. The differentiating asset is the **relocation classification rule engine**, not the scraper itself. Existing tools either don't extract the relocation signal at all (LinkedIn, Indeed, Arbeitsamt) or do it manually + inconsistently (Relocate.me, Arbeitnow rely on company self-tagging).

> *Strong, with a real moat now articulated. The rule engine — tri-state Supports / Unknown / Doesn't classification with the explicit "no mention = Unknown, never Supports" default — is the defensible product surface. Aggregators that don't classify can't compete on the same axis without rebuilding the same engine.*

## Read-out

The idea has a real unmet need (engineers outside the EU drowning in manual cross-site search for relocation-friendly roles), a defensible moat (the relocation-classification rule engine, not the aggregation), and a tight first slice (one scraper, one site). My earlier critique that the target user was "too broad" was wrong — the cohort is naturally bounded by a legal constraint (no EU work rights), and the product's features don't change across sub-segments, so artificially narrowing by seniority or stack would have constrained distribution without sharpening the product. The one remaining soft edge is the kill criterion's traffic source, which is a `/write-spec` concern, not a validation-blocker.

## Next step

**Proceed to `/write-spec IDEA-002`.** At spec time, lock down:

1. The exact tri-state classification rules (what phrases count as "Supports"? what counts as "Doesn't"? what's the default for ambiguous footnotes?).
2. The first scraper target — which company site, why that one, what the success signal looks like after the 1-2 day build.
3. The distribution beachhead and Q4 traffic source: which 3 specific communities will be tested in the first 30 days, with the < 50 unique visitors kill threshold defined against that seed.

Backlog row stays at **NEW** — `/write-spec` advances it to **SPECCED**.
