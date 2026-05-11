# AgDR-0001 — Scraper target ToS / robots.txt review (Delivery Hero + Glovo)

> In the context of EURelocRadar v0 implementation, facing the legal/operational risk of scraping company careers pages without authorization, I decided **proceed with the original PRD plan to scrape Delivery Hero and Glovo careers pages, on the strength of written authorization the project owner has obtained from both companies**, to achieve a v0 launch that fulfils the PRD's source-company intent, accepting that the authorization artifacts must be archived for future reference and that the scrapers must respect both companies' `robots.txt` rules at the URL level.

**Date**: 2026-05-11
**Driver**: [mrshousha/EURelocRadar#2](https://github.com/mrshousha/EURelocRadar/issues/2)
**Status**: ACCEPTED

---

## Context

PRD v0 (R-1, R-2) names Delivery Hero (`careers.deliveryhero.com`) and Glovo (`careers.glovoapp.com`, formerly `jobs.glovoapp.com`) as the first two scraper sources. Ticket #2 mandates a `robots.txt` + Terms of Service review for each *before* any scraper implementation begins, to avoid legal and operational risk.

The product is a public-facing, free-to-access jobs aggregator. Even though access is free, "free" does not, in general, exempt republication of third-party content from ToS or sui-generis database-rights protection (EU Database Directive 96/9/EC). Authorization from the source companies is therefore necessary, not optional, regardless of monetisation model.

## Findings

### Delivery Hero — `careers.deliveryhero.com`

**Recruiting platform**: Attrax (Azure-CDN-hosted, DH-branded subdomain).

**robots.txt** (`https://careers.deliveryhero.com/robots.txt`):

```
User-agent: *
Allow: /
Disallow: /jobs?*
Disallow: /admin*
Disallow: /workflow*
Disallow: /snippettest*
Disallow: /register*
Disallow: /recruitersearch*
Disallow: /newprofile*
Disallow: /login*
Disallow: /editprofile*
Disallow: /candidateupdatecredentials*
Disallow: /candidateresetpassword*
Disallow: /candidatehome*
```

Reading: `Allow: /` is broad; `Disallow: /jobs?*` blocks URLs with query strings under `/jobs`. The scraper must therefore:

- Crawl the unfiltered `/jobs` index and individual job pages (e.g. `/jobs/<slug>`) — these are permitted.
- **Not** fetch filtered listings of the shape `/jobs?category=engineering&location=berlin` — these are disallowed.
- Use pagination (if any) via methods not based on query parameters under `/jobs`, OR fetch the unfiltered list and filter client-side after ingestion.

Crawl-delay: none specified. Sitemap: not declared. Identify the scraper via a clear `User-Agent` string referencing EURelocRadar.

**Terms** (`https://www.deliveryhero.com/terms/`): a hub linking to "Purchase of Goods" and "Purchase of Services" T&Cs — both about commercial transactions with DH, not website use. The Imprint page (`/imprint/`) contains no scraping clause. No discoverable explicit website-use T&Cs.

### Glovo — `careers.glovoapp.com` (redirected from `jobs.glovoapp.com`)

**Recruiting platform**: WordPress-based (evidence: `/wp-admin/` in robots.txt).

**robots.txt** (`https://careers.glovoapp.com/robots.txt`):

```
User-agent: *
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://careers.glovoapp.com/sitemap_index.xml
```

Reading: very permissive — only the WordPress admin backend is disallowed. Public careers content is crawlable from a `robots.txt` standpoint. The declared sitemap (`/sitemap_index.xml`) is the recommended entry point.

**Terms** (`https://glovoapp.com/docs/en/legal/terms/`):

> Section 13 (Intellectual Property): *"modifying, copying, reusing, exploiting, reproducing, publicising, making second or subsequent publications of, uploading files, sending by post, transmitting, using, processing or distributing in any way all or some of the contents included in the Glovo APP for public or commercial purposes are also prohibited, save with Glovo's express written authorisation"*

Section 13 contains an explicit carve-out for content reuse with Glovo's express written authorization. The project owner has obtained that authorization (see § "Authorization" below).

## Authorization

The project owner (Mohamed Shousha) has asserted that **written authorization to scrape and republish careers-page content has been obtained from both Delivery Hero and Glovo** (asserted 2026-05-11 during this ToS review). This satisfies:

- Glovo ToS § 13's "save with Glovo's express written authorisation" carve-out.
- Any analogous Delivery Hero requirement (no explicit clause was found that requires authorization, but the operational risk of scraping without it is also nullified).

**Open follow-up**: archive the authorization artifacts (emails, Slack threads, signed documents — whichever form they took) under a path like `docs/approvals/dh-authorization.<ext>` and `docs/approvals/glovo-authorization.<ext>` in this repo, so a future "do we still have permission?" question has an authoritative answer. Marked as a follow-up below; the scraper work is not blocked on archiving.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| **A. Push through with DH + Glovo without authorization** | No PRD revision | Glovo ToS §13 violation; EU Database Directive infringement risk; takedown / IP-block operational risk; professional risk on the Glovo side (project owner is a Glovo employee). **Rejected.** |
| **B. Request written authorization from DH + Glovo** (**CHOSEN**) | Cleanest legal posture; preserves PRD scope; unblocks v0 as-specified. | One-time outreach cost. Already paid by the project owner — authorization is in hand at AgDR time. |
| **C. Drop DH + Glovo; pivot to ATS-public-API (Greenhouse / Lever)** | Legally bulletproof, structured JSON data, multi-company per adapter | PRD scope change; DH + Glovo (the PRD's chosen examples) drop off v0. **Rejected** in favour of B given authorization is already secured. |
| **D. Drop DH + Glovo; pivot to a different pair of HTML-scrape targets** | Stays HTML-scraping | Most HTML careers sites have similar restrictive ToS. Whack-a-mole. **Rejected.** |

## Decision

Chosen: **Option B — proceed with DH + Glovo scrapers per PRD, on the strength of the project owner's written authorization from both companies**.

Why:
1. **Authorization is in hand**, eliminating the legal risk that drove Option C in the draft of this AgDR.
2. **PRD scope is preserved**, so R-1 / R-2 / #3 / #4 ticket bodies need no revision.
3. **DH + Glovo are the right v0 targets** for the audience — both are EU-HQ tech employers with active relocation programs, well-known to the target user cohort (engineers in Egypt, India, Brazil, etc.).
4. **The Greenhouse / Lever pivot remains a strong future extension** — once R-1 / R-2 prove the classification engine works on real listings, adding Greenhouse-based companies (Booking, Klarna, Adyen, N26, Wise) is a P1 path with much lower per-company integration cost.

## Operational constraints (from findings)

The scrapers (R-1 #3, R-2 #4) MUST:

1. **Respect `robots.txt` URL rules** even with authorization — robots.txt is a technical signal, not a legal one, and ignoring it is operationally fragile. Specifically:
   - DH: do not fetch `/jobs?*` URLs (filtered listings with query params). Fetch unfiltered `/jobs` index + individual job pages.
   - Glovo: use the declared sitemap `/sitemap_index.xml` as the canonical job-URL discovery mechanism.
2. **Identify the scraper via a clear `User-Agent`** referencing EURelocRadar + a contact URL. Anonymous user agents invite blocks.
3. **Implement a polite request cadence** — single-threaded fetches, 1-2s delay between requests, exponential backoff on 429/5xx.
4. **Cache responses** — re-fetching unchanged content is wasteful and abusive at scale. Use ETag / Last-Modified where available.
5. **Honor takedown requests promptly** — if either company asks us to stop scraping at any future point (regardless of prior authorization), comply within 24 hours and document the request in this AgDR's revision history.

## Consequences

1. **R-1 / R-2 / #3 / #4 unblocked** — implementation can proceed as PRD-specified.
2. **Authorization artifacts must be archived** in this repo (follow-up below) before v0 public launch.
3. **The Greenhouse-adapter path stays alive as P1** — natural next step after v0 lands with DH + Glovo.
4. **#2 (this ticket) can close** with the AgDR linked.
5. **Future scraper additions follow a lighter gate**: per the project owner's standing policy (stated 2026-05-11), when the CEO asks to add a new source company, **authorization is presumed in hand** — no separate written-approval check is needed before implementation. The technical robots.txt review is still useful per new source (it shapes URL discovery + scraper politeness rules) and remains part of the per-source onboarding. Authorization artifacts (when in document form) should still be archived under `docs/approvals/<company>.<ext>` as a paper trail, but archival is not a precondition for starting the scraper work.

## Artifacts

- Findings issue: [mrshousha/EURelocRadar#2](https://github.com/mrshousha/EURelocRadar/issues/2)
- Greenhouse Job Board API reference (for future P1 work): <https://developers.greenhouse.io/job-board.html>
- Lever Postings API reference (for future P1 work): <https://help.lever.co/hc/en-us/articles/360000043523-Posting-jobs-to-your-website>

## Open follow-ups

- [ ] Archive Delivery Hero authorization artifact in `docs/approvals/dh-authorization.<md|pdf|eml>`.
- [ ] Archive Glovo authorization artifact in `docs/approvals/glovo-authorization.<md|pdf|eml>`.
- [ ] R-1 (#3) implementation respects DH `/jobs?*` disallow rule.
- [ ] R-2 (#4) implementation uses Glovo's declared sitemap (`/sitemap_index.xml`) as the URL-discovery entry point.
- [ ] Both scrapers identify via a clear `User-Agent` string and implement polite request cadence (1-2s delay, exponential backoff).
