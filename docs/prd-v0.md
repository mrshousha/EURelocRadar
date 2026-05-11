# EURelocRadar — PRD (v0)

**Source idea**: IDEA-002 — Daily scraper for big-tech job ads with relocation tags
**Validation**: [`validation/IDEA-002-validation.md`](validation/IDEA-002-validation.md) (verdict: GREEN, 2026-05-11)
**Owner**: Mohamed Shousha
**Status**: SPECCED (v0 draft, 2026-05-11)

---

## Problem Statement

Software engineers outside the EU — engineers without EU citizenship or pre-existing right to work in Europe — who want to relocate face a fragmented, time-consuming search. They have to:

1. Open every big-tech company's careers page individually (Delivery Hero, Glovo, Booking, Spotify, Klarna, Adyen, N26, GetYourGuide, Zalando, …)
2. Cross-check LinkedIn, Indeed, Arbeitsamt for the same roles
3. Read every job description in full — because the relocation/visa-sponsorship signal usually lives in a single footnote sentence

There is no aggregator that **extracts and classifies the relocation signal explicitly**. Existing job boards (LinkedIn, Indeed, Arbeitsamt) list the jobs but don't surface relocation as a structured field. Existing niche tools (Relocate.me, Arbeitnow) rely on company self-tagging, which is incomplete and inconsistent.

## Goals

1. **Reduce time-to-shortlist** from hours of manual cross-site scanning to minutes of filtered browsing.
2. **Build a defensible classification rule engine** — the tri-state (Supports / Unknown / Doesn't) is the moat, not the aggregation.
3. **Validate demand with a tight v0** — two scrapers, one static site, one classification engine — before investing in UX/search.
4. **Surface structured tags** (stack, role, seniority, location, company) so users can filter to relevant opportunities.
5. **Prove the daily-scrape cadence** is operationally sustainable on a single dev's time.

## Non-Goals (explicitly out of scope)

1. **Not a general job board** — we surface only roles that meet the relocation classification, not all jobs.
2. **Not legal/immigration advice** — no visa cost calculators, no country-by-country guides, no relocation consulting in v0.
3. **Not company submissions** — we scrape direct company career pages; companies don't post.
4. **Not LinkedIn / Indeed / Arbeitsamt scraping** — their ToS prohibit it. We go direct to company sites.
5. **Not user accounts, email alerts, saved searches, or applications in v0** — read-only static site first.

## User Stories

- **US-1** As a software engineer outside Europe without EU work rights, I want to see all big-tech roles that explicitly support relocation, so I don't have to scan every company's careers page.
- **US-2** As a job-hunting engineer, I want to filter the list by stack / role / seniority / company / location, so I focus on relevant opportunities.
- **US-3** As an engineer evaluating a role, I want to see its explicit relocation status (Supports / Unknown / Doesn't), so I can prioritise confident matches and skip ambiguous ones.
- **US-4** As a returning user, I want to see only jobs added since my last visit, so I'm not re-reading the same listings.
- **US-5** As a curious visitor, I want to understand how the classification works, so I trust the "Supports" / "Unknown" / "Doesn't" labels.

## Requirements

### Must-Have — P0 (v0 launch scope)

| ID | Requirement |
|----|-------------|
| R-1 | Scraper for **Delivery Hero** careers site (daily run) |
| R-2 | Scraper for **Glovo** careers site (daily run) |
| R-3 | **Tri-state classification rule engine** — Supports / Unknown / Doesn't. Default **Unknown** when no signal is detected; never default to Supports. |
| R-4 | **Structured extraction** per job: company, title, location(s), role family (eng / data / product / design), seniority (junior / mid / senior / staff+ where detectable), stack tags (best-effort), posted date, raw URL, raw description hash |
| R-5 | **Static jobs page** — sortable table of all jobs (date desc), each row shows: company, title, location, relocation status (badge), tags, link to original posting |
| R-6 | **Deduplication** — same job across daily runs is one row, with `first_seen` and `last_seen` timestamps |
| R-7 | **"How classification works"** page explaining the rules + giving examples per status |
| R-8 | **Daily scrape cron** running unattended; failures surface to the owner |
| R-9 | **Public custom domain** + basic SEO meta tags |

### Nice-to-Have — P1 (post-launch, weeks 3-8)

- Additional scrapers: Booking.com, Spotify, Klarna, Adyen, N26 (in that order — biggest English-friendly relocation employers first)
- Client-side **search + filter UI** (Claude Design / Vercel shadcn-style component library)
- **RSS feed** of new jobs
- **Twitter/X bot** posting newly-detected "Supports" jobs
- Confidence score per classification (rules-based percentage)
- Per-country breakdown view

### Future — P2 (deferred until demand proven)

- Email digest signup with saved-filter alerts
- User accounts + saved searches + application tracking
- Visa / immigration content (country guides, cost estimators)
- API access for third parties
- ML-based classification (the rules will be a great training set by then)
- Self-serve company submissions for smaller employers
- Spanish / Portuguese / Arabic / Hindi UI translations to match home-country audiences

## Classification Rule Engine — v0 sketch

Tri-state with explicit defaults:

| State | Triggered by phrases like | Default? |
|-------|---------------------------|----------|
| **Supports** | "visa sponsorship", "relocation package", "we will relocate you", "international applicants welcome", "we sponsor work permits", "EU Blue Card support", "willing to sponsor" | No |
| **Doesn't** | "must have right to work in [country]", "no visa sponsorship", "local candidates only", "EU/EEA citizens only", "not eligible for sponsorship" | No |
| **Unknown** | No matching phrase found in the description | **Yes (default)** |

Exact phrase lists are codified at build time; refined as v0 ingests real job posts. The classification rules are versioned (`rules.v1.json`) so we can re-classify historical jobs when rules change.

## Success Metrics

### Leading indicators (days–weeks after launch)

- **Coverage** — # jobs scraped per day across both sources. Target: ≥ 20/day combined.
- **Classification rate** — % of jobs classified as Supports or Doesn't (not Unknown). Higher = rules are catching real signal. Target: ≥ 30% non-Unknown in week 1.
- **Time-on-page** — visitors spending > 60s on the jobs table.
- **Unique visitors / week** trend.

### Lagging indicators (weeks–months)

- **Sustained unique visitors / week** — proposed positive threshold: **100+ uniques/week sustained for 4 consecutive weeks**.
- **Return rate** — proposed: **20+ returning users in week 4**.
- **Outbound clicks to "apply"** on Supports-classified jobs — the cleanest proxy for "this is useful".
- **Self-reported "I applied / I got hired" replies** via a simple feedback link.

### Kill threshold (from `/validate-idea`)

- **< 50 unique visitors in first 30 days post-launch**, when shared in three specific seed communities (TBD at distribution time — see Open Questions).

## Distribution — v0 launch plan

- Pick **3 specific communities** to seed the launch in. Candidates: `r/cscareerquestions`, `r/EuropeMigration`, Egyptian engineering Telegram groups Mohamed is already a member of, dev Twitter/X via personal account. **Lock the 3 before launch** — the < 50 uniques / 30 days kill threshold is measured against this seed.
- No paid ads in v0.
- No PR / outreach in v0.

## Open Questions

| # | Question | Needs answer by |
|---|----------|-----------------|
| Q-1 | Which exact 3 seed communities for the < 50 uniques kill threshold? | Before v0 launch |
| Q-2 | Delivery Hero + Glovo `robots.txt` / ToS — do they permit scraping? Fallback if not? | Before R-1 / R-2 implementation |
| Q-3 | Phrase lists for Supports / Doesn't classification — first version | At R-3 implementation |
| Q-4 | Hosting — GitHub Pages? Vercel? Cloudflare Pages? Custom domain registrar? | Before R-5 deploy |
| Q-5 | Job archival — keep delisted jobs visible (marked "removed") or hide them? | Before R-6 implementation |
| Q-6 | Cron host — GitHub Actions? Vercel Cron? Self-hosted? | Before R-8 implementation |
| Q-7 | Stack tag taxonomy — fixed list, free-text, or extracted-on-the-fly? Start fixed and grow? | At R-4 implementation |

## Timeline

No hard deadline ("whatever, I got time" — owner's call). Suggested non-binding milestones:

| Milestone | Target |
|-----------|--------|
| Tech design + scope lock + AgDR for stack choice | Week 1 |
| R-1 + R-2 + R-3 (two scrapers + classifier) | Week 2-3 |
| R-4 + R-5 + R-6 (extraction + static page + dedup) | Week 3-4 |
| R-7 + R-8 + R-9 (explainer + cron + domain) | Week 4-5 |
| **v0 public launch + 3-community drop** | Week 5-6 |
| 30-day kill-threshold checkpoint | Week 9-10 |
| Decide: park (RED), expand scrapers (GREEN), or iterate UX (YELLOW) | Week 10 |

## Risks

| Risk | Mitigation |
|------|------------|
| Companies change their careers-site markup → scrapers break silently | Daily run + alert on zero-job-extraction; per-site unit tests on a snapshotted HTML fixture |
| Phrase-based classification misses unusual phrasings → high Unknown rate, low perceived value | Iterate phrase list weekly from manual review of recent Unknown jobs; surface confidence in UI |
| Delivery Hero / Glovo ToS prohibits scraping | Check robots.txt + ToS *before* implementation (Q-3). Fallback: use their public JSON API if exposed; otherwise drop them and start with Booking + Spotify |
| < 50 uniques in 30 days = idea is parked | Already in plan as the explicit kill condition; not a "risk", just the gate |
| Scraping infra costs scale faster than usage | Stay on free-tier hosting until lagging indicators justify spend; R-2 + R-9 should both be free-tier-able |

## Next steps

1. **Confirm ToS / robots.txt** for Delivery Hero + Glovo (Q-2).
2. Hand off to **Tech Lead** for technical design (Phase 2 in SDLC) — stack choice, scraper architecture, classifier engine module boundaries. Tech Lead will likely produce an AgDR for the stack decision.
3. **Create epic + initial story tickets** via `/tickets-batch`.
4. Lock the **3 seed communities** (Q-1) before the v0 launch drop so the < 50 uniques kill threshold has a measurable baseline.
