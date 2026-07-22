# Master Brief — Campaign Performance Dashboard

> Single source of truth for this proposal. Claude maintains this file during the conversation
> and regenerates the Business Case, Executive Summary, and Workflow Canvas from it so they never
> drift. Humans don't need to read this — they read the HTML renders. Field IDs (A1…G2)
> match the Business Case and the field catalog.

**Tier (impact):** **Paris** — _gate that tripped:_ touches customer data — Shopify sales/customer summaries + Klaviyo campaign data (the directory item's overlap cluster is literally "Customer Data"). Note: v1 of this brief also tripped the new-spend gate via a Supermetrics licence; the reconfigured solution has no new licences, but the customer-data gate keeps this Paris.
**Artifacts owed:** Full trinity (Business Case + Executive Summary + Workflow Canvas) + sign-off chain (Approver + IT + Privacy).
**Asana card title:** `[P] Digital — Campaign Performance Dashboard`
**Decision routing:** `@Anne-decision-needed`
**Status:** Ready for review (pending Joe's confirmation of estimates + approver walk-through)
**Last updated:** 22 July 2026 (v3 — added Phase 2 future extension: editorial/collection content KPIs, not funded in this ask)

Source references: AI Agents & Workflow Directory item "Marketing KPI Dashboard" (Asana task 1214049182232145); Andrews Social & Paid Media Audit Jan–Apr 2026 (Eknoor Thind); [HO] Post-Mortem — Mother's Day 2026; gold-standard build pattern: friday-reports / outlook-mcp.

---

## A · Identity
- **A1 Title:** Campaign Performance Dashboard — unified marketing KPI reporting
- **A2 Submitter:** Joe Mason, Assoc. Production Manager (build lead; metrics owner: Eknoor Thind)
- **A3 Team:** Marketing
- **A4 Project type:** Digital tool or application
- **A5 Business area (RACI cluster):** Marketing / Analytics — overlap cluster: Customer Data
- **A6 Target go-live:** 30 September 2026 (decision needed by 14 August 2026)
- **A7 Elevate dimension:** Elevate Business
- **A8 Five Rs driven:** Results

## B · Problem
- **B1 Problem in one sentence:** Campaign data sits in five disconnected tools; every report and post-mortem is hand-built, lags promos by ~2 weeks, and ROAS changes depending on who pulls it and which definition they use.
- **B2 Baseline number (the pain):** Manual reporting assembly across Marketing ≈ **200 hrs/yr (~$8,000 at the $40/hr Andrews standard)**; secondary: post-mortem sales data unavailable until **14 days** after a promo ends (Mother's Day 2026).
- **B3 Cost of doing nothing:** **High** — decisions on paid spend returning 47–75× ROAS ride on numbers that need hand-calibration every time (the Jan–Apr audit found reported Google ROAS of 337× vs ~270× real purchase-only — a ~25% overstatement), and channel drift (posting collapse, dormant LinkedIn/Pinterest) went unnoticed for months until a multi-day audit surfaced it. Recent departures make the manual process even more fragile — the knowledge now sits with fewer people.

## Current state (narrative — feeds the workflow diagram)
Campaign performance data lives in: **Meta Ads Manager**, **Google Ads + GA4**, **Klaviyo** (newsletter campaigns), and **Shopify** (sales — the "Andrews KPI Dashboard Shopify" summary tabs), plus organic social stats. Eknoor compiles channel/paid reporting monthly; every promo gets an Excel post-mortem ([HO] template) filled by hand by Marketing, Ecomm, Buying and Stores — newsletter metrics, paid metrics and IG metrics are copied in cell by cell, and online sales data is not available until 14 days post-promo. Deep questions ("is paid actually working?") require audit-scale efforts (the Jan–Apr Social & Paid Audit). Ad-platform all-goals conversion values overstate ROAS vs real purchases, so figures must be recalibrated manually each time, and the team has an explicitly open decision on which ROAS definition to report. An earlier concept from the Feb 2026 marketing wishlist (Looker Studio + Supermetrics + Metricool) was never built and its owners have since left Andrews.

## Stakeholders — mini RACI
| Person / role | R | A | C | I |
|---|---|---|---|---|
| Joe Mason (Production/Content — build lead, Claude Code) | ✓ | | | |
| Eknoor Thind (Social/Paid — metric definitions, calibration) | ✓ | | | |
| Sarah Magwood (Marketing lead) | | ✓ | | |
| Mark & Vinny (IT — API access/security review) | | | ✓ | |
| Privacy (PIPEDA / Law 25 review — customer data) | | | ✓ | |
| Ecomm & Buying leads (post-mortem users) | | | ✓ | |
| Anne (VP — approver), Darren | | | | ✓ |

## C · Solution (1 option, max 3)
- **C1 End-state:** One live campaign dashboard — social, paid, email and Shopify sales side by side, refreshed daily by an in-house Claude pipeline, under one agreed purchase-only ROAS definition. Monthly reports and promo post-mortems start from filled-in data, not blank templates.
- **C2 What it uses:** Existing software + team time only — Claude Code (scheduled routine, this repo), the existing andrews-tools MCP server, platform APIs already licensed (Meta, Google/GA4, Klaviyo, Shopify). **No new licences, no new vendors.**
- **C3 Why not do nothing:** Reporting burns ~200 hrs/yr, post-mortem data lags promos by 14 days, and the audit just found a ~25% ROAS overstatement — decisions on 47–75× ROAS ad spend deserve live, agreed numbers.
- **Options considered:**
  - **A (chosen): In-house Claude Code pipeline → static HTML dashboard** — extends the proven friday-reports pattern; read-only API pulls, daily refresh, $0 cash, all knowledge stays in-house in this repo. Trade-off: ~24 hrs/yr upkeep against API/schema drift (mitigated fail-fast, see F2).
  - **B: Looker Studio + Supermetrics + Metricool connectors** — the Feb 2026 wishlist concept. Dropped: its delivery owners have left Andrews, it adds ~$3,400/yr licence spend, and it creates connector lock-in for data we can already reach.
  - **C: Status quo** — keep Excel post-mortems and periodic audits; cost of doing nothing is High (see B3), and departures have made the manual process more fragile, not less.

### Digital projects only (conditional)
- **C-D1 Platform / model:** Claude Code scheduled routine (repo `production-management`) + andrews-tools MCP; output is a static HTML dashboard published to the Marketing SharePoint. No third-party BI platform.
- **C-D2 The single safety rule:** **Aggregate metrics only — no customer-level PII (names, emails, addresses) ever leaves the source systems; all pulls read-only; the pipeline writes only to the dashboard directory; access gated to named Andrews accounts via SharePoint permissions.**
- **C-D3 What it needs to access:** Read-only, campaign/summary level: Meta Ads, Google Ads, GA4, Klaviyo (campaign stats), Shopify sales summaries and social/newsletter engagement via the existing andrews-tools server. No write access to any source system.

## D · Money in, money out (MANDATORY — CAD, $40/hr Andrews standard)
- **D1 One-time cost:** **~$3,200 (~$0 cash)** — _assumption:_ ~80 hrs build — Joe ~48 (data pulls, dashboard pages, scheduling), Eknoor ~20 (metric dictionary + calibration/validation), IT ~4 (API access + review), ~8 contingency.
- **D2 Ongoing cost / year:** **~$960/yr** — _assumption:_ ~24 hrs/yr upkeep (API/schema drift fixes, template tweaks). No licence costs — all platforms already paid for.
- **D3 Expected annual return:** **~$8,600/yr** — _assumptions:_
  - Time saved: **~140 hrs/yr × $40 = $5,600** — assembly automated across everyone in the process (Eknoor's monthly reporting ~72 hrs/yr, post-mortem data-filling across Marketing/Ecomm/Buying ~64 hrs/yr, ad-hoc leadership pulls ~24 hrs/yr, audit-scale deep-dives ~40 hrs/yr ≈ 200 hrs today → ~60 hrs of human commentary/insight retained).
  - Revenue upside (counted conservatively): **$3,000/yr** — live ROAS visibility lets Marketing redeploy ~$250/mo of the ~$4K/mo paid budget from under- to over-performing campaigns weeks sooner; at even a small fraction of the observed 47–75× ROAS spread this exceeds $3,000. Uncounted upside: ending definition disputes, catching channel drift early, and reusable data-pull primitives for other reports (as with friday-reports).
- **Payback:** D1 ÷ (D3 − D2) × 12 = 3,200 ÷ 7,640 × 12 ≈ **5 months**
- **3-yr net benefit:** (8,600 − 960) × 3 − 3,200 = **~$19,720**

## E · How we'll do it
| Phase | Target end | Key deliverable that proves it's done |
|---|---|---|
| 1 · Approve & define | 28 Aug 2026 | IT + Privacy review passed; read-only API access confirmed (Meta, Google/GA4, Klaviyo); **signed-off metric dictionary incl. the purchase-only ROAS definition** (the open team decision from the audit) |
| 2 · Build | 18 Sep 2026 | Read-only pulls wired via the Claude routine + andrews-tools; dashboard live to Marketing pilot group (overview, per-channel, per-campaign, promo view) |
| 3 · Calibrate & parallel-run | 16 Oct 2026 | 4/4 weeks of dashboard numbers matching manual reports incl. one promo; fail-fast alerting tested |
| 4 · Roll out | 30 Oct 2026 | SharePoint access for Ecomm/Buying/leadership; SOP published; first post-mortem produced from the dashboard |
- **E2 People & hours/week:** Joe ~6 hrs/wk (build weeks); Eknoor ~3; IT ~4 hrs total.
- **E3 Pre-requisites:** Privacy review (customer data → PIPEDA / Law 25); read-only API credentials for Meta, Google Ads/GA4, Klaviyo; the ROAS-definition decision on the Phase-1 agenda; campaign/UTM naming convention agreed so joins are reliable.

### Phase 2 — future extension (not part of this ask)
Once the campaign dashboard (Phases 1–4) is live, the same pipeline could extend to **editorial content KPIs** — blog publishing cadence and collection performance — reusing the same read-only, aggregate-only pattern. Flagged here so Anne has visibility, but **not costed or requested in this proposal**; would come back as its own follow-on ask once Phase 1–4 is proven.
- **What it would track:** blog publishing cadence / time-to-publish (Shopify article metadata: `published_at`, `created_at`, `author`, `tags`), content completeness at publish, collection composition and staleness, and — if GA4 is linked to the storefront — blog pageviews, time on page, and revenue attributed back to a blog post or collection via UTM.
- **Tech-support ask (when this phase is greenlit):** confirm GA4 is linked to the Shopify storefront and blog CTAs are UTM-tagged; grant read-only `read_content` + `read_products` + `read_analytics` API scopes.
- **Why it's separate:** keeps the current ask honest — the numbers in Section D fund the campaign dashboard only, not this extension. Revisit as a Day Trip or Grocery Run addendum once G2 (value gate) is met.

## F · Risk & the ask
- **F1 Biggest risk:** The dashboard confidently shows wrong numbers — ad-platform defaults (all-goals conversion values) overstate ROAS ~25% vs real purchases, and silent API/schema drift could break a pull without anyone noticing.
- **F2 Mitigation / rollback trigger:** Metric dictionary agreed *before* build; 4-week parallel run vs manual reports; every tile footnoted with source + definition; fail-fast — a broken pull halts the refresh with a clear error rather than publishing stale or wrong numbers. Rollback trigger: any week diverging >5% unexplained → revert to manual reporting (fully intact).
- **F3 Approver (a named human):** **Anne (VP)** — sign-off chain: Anne → IT (Mark & Vinny) → Privacy.
- **F3 Decision requested:** Approve **~80 hrs of build time (~$3,200, $0 cash — no new licences)** and green-light the IT + Privacy review to start Phase 1.

## G · How we'll know it worked
- **G1 Ship gate (+30 days):** Live and refreshing daily; Joe trained owner with Eknoor as metrics owner; SOP published & linked; Marketing/Ecomm/Buying/leadership have access; manual fallback tested.
- **G2 Value gate (+90 days):** Time saved ≥ 12 hrs/mo (measured); adoption ≥ 80% of Marketing using it weekly; monthly report + ≥1 post-mortem produced from the dashboard; **custom KPI (required): post-promo reporting lag ≤ 3 days (from 14), with 100% of leadership-reported ROAS figures on the agreed purchase-only definition.**

## Links & evidence (for the Asana ticket)
- Repo: `productionmanager1/production-management`, branch `claude/campaign-performance-dashboard-yq5d8z`, folder `proposal/campaign-performance-dashboard/`
- Artifacts: `detailed-scoping.html` · `exec-summary.html` · `workflow-systems-architecture.html` · `asana-ticket.md`
- Evidence: Andrews Social & Paid Media Audit Jan–Apr 2026 (Eknoor) · [HO] Post-Mortem Mother's Day 2026
- Directory item: AI Agents & Workflow Directory → "Marketing KPI Dashboard"
- Build-pattern precedent: friday-reports proposal (this repo, `proposal/`) · outlook-mcp project home (Asana)
