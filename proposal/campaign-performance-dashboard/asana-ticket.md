# Asana ticket — paste-ready (post to the Change Management Board)

> ⚠️ Per the transformation-buddy convention: create this card only after the details below are
> confirmed (approver, licence estimate, time/ROI numbers). Asana wasn't reachable from this
> session, so this is the paste-ready card. After posting, attach the three artifacts and send
> Anne a Teams message with the board link — `@Anne-decision-needed` starts the 5-business-day clock.

**Task name:** `[P] Digital — Campaign Performance Dashboard`
**Board:** Change Management Board (the renamed proposals-and-updates board — resolve by GID, not name)
**Routing:** `@Anne-decision-needed` (sign-off chain: Anne → IT Mark & Vinny → Privacy). Collaborators: Nadine Shebl, Eknoor Thind, Sarah Magwood, Bailey Grant, Joe Mason.
**Attachments:** `proposal/campaign-performance-dashboard/exec-summary.html`, `detailed-scoping.html`, `workflow-systems-architecture.html` (print HTML → PDF for leadership copies). Link the source directory item: AI Agents & Workflow Directory → "Marketing KPI Dashboard" (task 1214049182232145).

---

## Description (paste below the title)

**Tier: Paris** (gates: new SaaS spend — Supermetrics; touches customer data — Shopify/Klaviyo, overlap cluster "Customer Data") · Type: Digital tool · Submitter: Joe Mason · Delivery lead: Nadine Shebl · Accountable: Sarah Magwood

**@Anne-decision-needed:** approve **~$2,400 one-time build (~$0 cash) + ~$3,400/yr Supermetrics licence**, and green-light the IT + Privacy review (customer data → PIPEDA / Law 25) to start Phase 1. Decision needed by **14 Aug 2026** for a 30 Sep go-live.

**The problem**
Campaign data sits in five disconnected tools (Metricool, Meta, Google/GA4, Klaviyo, Shopify). Every report and post-mortem is hand-built (~200 hrs/yr ≈ $8,000), post-promo data lags 14 days, and the Jan–Apr audit found reported ROAS overstated ~25% (337× vs ~270× real purchase-only) — while decisions on 47–75× ROAS ad spend ride on those numbers.

**The proposal**
One live Looker Studio dashboard fed by Supermetrics + Metricool connectors: social, paid, email and Shopify sales side by side, refreshed daily, under a single agreed purchase-only ROAS definition. Monthly reports and promo post-mortems start from pre-filled data; humans keep the commentary. Absorbs Bailey's social media reporting project (from the Feb 2026 Marketing Innovation wishlist — "Unified Performance Dashboard, Nadine's Project").

**The numbers (CAD, $40/hr)**
One-time ~$2,400 (~60 hrs, ~$0 cash) · ongoing ~$3,900/yr (licence + upkeep)
Return ~$8,600/yr: ~140 hrs/yr saved across Marketing/Ecomm/Buying ($5,600) + conservative $3,000 from faster reallocation of budget-capped 47–75× ROAS campaigns.
Payback ~6 months · 3-yr net ~$11,700.

**Guardrail & risk**
C-D2: aggregate metrics only — no customer-level PII ever leaves source systems; all connectors read-only; viewers role-gated to named Andrews accounts. Biggest risk: a trusted-but-wrong dashboard (connector all-goals defaults overstate ROAS) — mitigated by a signed-off metric dictionary before build, a 4-week parallel run vs manual reports, and rollback to the fully intact manual process on >5% unexplained divergence.

**Plan**
P1 Approve & define (→28 Aug): licence quote, IT + Privacy review, signed-off metric dictionary incl. the purchase-only ROAS decision · P2 Build (→18 Sep): connectors + dashboard pages to Marketing pilot · P3 Calibrate (→16 Oct): 4/4 matching parallel-run weeks incl. one promo · P4 Roll out (→30 Oct): role-based access, SOP, first dashboard-based post-mortem.

**Success (+90 days)**
≥12 hrs/mo saved · ≥80% of Marketing weekly active · custom KPI: post-promo reporting lag ≤3 days (from 14), 100% of leadership-reported ROAS on the agreed purchase-only definition.

**Artifacts**
Repo `productionmanager1/production-management`, branch `claude/campaign-performance-dashboard-yq5d8z`, folder `proposal/campaign-performance-dashboard/`: exec-summary.html · detailed-scoping.html · workflow-systems-architecture.html · master-brief.md (source of truth).
