# Asana ticket — paste-ready (post to the Change Management Board)

> ⚠️ Per the transformation-buddy convention: create this card only after the details below are
> confirmed (approver, time/ROI numbers). Asana wasn't reachable from this session, so this is
> the paste-ready card. After posting, attach the three artifacts and send Anne a Teams message
> with the board link — `@Anne-decision-needed` starts the 5-business-day clock.

**Task name:** `[P] Digital — Campaign Performance Dashboard`
**Board:** Change Management Board (the renamed proposals-and-updates board — resolve by GID, not name)
**Routing:** `@Anne-decision-needed` (sign-off chain: Anne → IT Mark & Vinny → Privacy). Collaborators: Eknoor Thind, Sarah Magwood, Joe Mason.
**Attachments:** `proposal/campaign-performance-dashboard/exec-summary.html`, `detailed-scoping.html`, `workflow-systems-architecture.html` (print HTML → PDF for leadership copies). Link the source directory item: AI Agents & Workflow Directory → "Marketing KPI Dashboard" (task 1214049182232145).

---

## Description (paste below the title)

**Tier: Paris** (gate: touches customer data — Shopify/Klaviyo, overlap cluster "Customer Data") · Type: Digital tool · Submitter: Joe Mason (build lead) · Metrics owner: Eknoor Thind · Accountable: Sarah Magwood

**@Anne-decision-needed:** approve **~80 hrs of build time (~$3,200, $0 cash — no new licences)** and green-light the IT + Privacy review (customer data → PIPEDA / Law 25) to start Phase 1. Decision needed by **14 Aug 2026** for a 30 Sep go-live.

**The problem**
Campaign data sits in five disconnected tools (Meta, Google/GA4, Klaviyo, Shopify, social stats). Every report and post-mortem is hand-built (~200 hrs/yr ≈ $8,000), post-promo data lags 14 days, and the Jan–Apr audit found reported ROAS overstated ~25% (337× vs ~270× real purchase-only) — while decisions on 47–75× ROAS ad spend ride on those numbers. Recent departures leave the manual process resting on fewer people.

**The proposal**
One live campaign dashboard, refreshed daily by an in-house Claude Code pipeline (the proven friday-reports pattern): social, paid, email and Shopify sales side by side, under a single agreed purchase-only ROAS definition, published as static HTML on the Marketing SharePoint. Monthly reports and promo post-mortems start from pre-filled data; humans keep the commentary. Built entirely on tools Andrews already pays for — no new vendors. (An earlier Feb 2026 wishlist concept using Looker Studio + Supermetrics + Metricool was considered and dropped: its owners have left Andrews and it added ~$3,400/yr licence spend.)

**The numbers (CAD, $40/hr)**
One-time ~$3,200 (~80 hrs, $0 cash) · ongoing ~$960/yr (upkeep only, no licences)
Return ~$8,600/yr: ~140 hrs/yr saved across Marketing/Ecomm/Buying ($5,600) + conservative $3,000 from faster reallocation of budget-capped 47–75× ROAS campaigns.
Payback ~5 months · 3-yr net ~$19,720.

**Guardrail & risk**
C-D2: aggregate metrics only — no customer-level PII ever leaves source systems; all pulls read-only; the pipeline writes only to the dashboard directory; access gated to named Andrews accounts via SharePoint permissions. Biggest risk: a trusted-but-wrong dashboard (all-goals defaults overstate ROAS; API drift can silently break pulls) — mitigated by a signed-off metric dictionary before build, a 4-week parallel run vs manual reports, fail-fast refreshes that halt with a clear error rather than publishing stale numbers, and rollback to the fully intact manual process on >5% unexplained divergence.

**Plan**
P1 Approve & define (→28 Aug): IT + Privacy review, read-only API credentials, signed-off metric dictionary incl. the purchase-only ROAS decision · P2 Build (→18 Sep): Claude routine + dashboard pages to Marketing pilot · P3 Calibrate (→16 Oct): 4/4 matching parallel-run weeks incl. one promo · P4 Roll out (→30 Oct): SharePoint access, SOP, first dashboard-based post-mortem.
**Future extension (not part of this ask):** Phase 2 could extend the same pipeline to editorial content KPIs — blog publishing cadence and collection performance, via Shopify `read_content`/`read_analytics` + a confirmed GA4 link. Would return as its own follow-on ask once this dashboard proves out (see Business Case, Section E).

**Success (+90 days)**
≥12 hrs/mo saved · ≥80% of Marketing weekly active · custom KPI: post-promo reporting lag ≤3 days (from 14), 100% of leadership-reported ROAS on the agreed purchase-only definition.

**Artifacts**
Repo `productionmanager1/production-management`, branch `claude/campaign-performance-dashboard-yq5d8z`, folder `proposal/campaign-performance-dashboard/`: exec-summary.html · detailed-scoping.html · workflow-systems-architecture.html · master-brief.md (source of truth). Build-pattern precedent: friday-reports (`proposal/`) · outlook-mcp project home.
