# Master Brief — Campaign Performance Dashboard

> Single source of truth for this proposal. Claude maintains this file during the conversation
> and regenerates the Business Case, Executive Summary, and Workflow Canvas from it so they never
> drift. Humans don't need to read this — they read the HTML renders. Field IDs (A1…G2)
> match the Business Case and the field catalog.

**Tier (impact):** **Paris** — _gates that tripped:_ (1) new spend beyond approved budget — Supermetrics is a new SaaS licence; (2) touches customer data — Shopify sales/customer summaries + Klaviyo campaign data (the directory item's overlap cluster is literally "Customer Data").
**Artifacts owed:** Full trinity (Business Case + Executive Summary + Workflow Canvas) + sign-off chain (Approver + IT + Privacy).
**Asana card title:** `[P] Digital — Campaign Performance Dashboard`
**Decision routing:** `@Anne-decision-needed`
**Status:** Ready for review (pending Joe's confirmation of estimates + approver walk-through)
**Last updated:** 20 July 2026

Source references: AI Agents & Workflow Directory item "Marketing KPI Dashboard" (Asana task 1214049182232145); Marketing Innovation meeting recap 4 Feb 2026 ("Unified Performance Dashboard — Nadine's Project"); Andrews Social & Paid Media Audit Jan–Apr 2026 (Eknoor Thind); [HO] Post-Mortem — Mother's Day 2026.

---

## A · Identity
- **A1 Title:** Campaign Performance Dashboard — unified marketing KPI reporting
- **A2 Submitter:** Joe Mason, Assoc. Production Manager (delivery lead: Nadine Shebl, Marketing)
- **A3 Team:** Marketing
- **A4 Project type:** Digital tool or application
- **A5 Business area (RACI cluster):** Marketing / Analytics — overlap cluster: Customer Data
- **A6 Target go-live:** 30 September 2026 (decision needed by 14 August 2026)
- **A7 Elevate dimension:** Elevate Business
- **A8 Five Rs driven:** Results

## B · Problem
- **B1 Problem in one sentence:** Campaign data sits in five disconnected tools; every report and post-mortem is hand-built, lags promos by ~2 weeks, and ROAS changes depending on who pulls it and which definition they use.
- **B2 Baseline number (the pain):** Manual reporting assembly across Marketing ≈ **200 hrs/yr (~$8,000 at the $40/hr Andrews standard)**; secondary: post-mortem sales data unavailable until **14 days** after a promo ends (Mother's Day 2026).
- **B3 Cost of doing nothing:** **High** — decisions on paid spend returning 47–75× ROAS ride on numbers that need hand-calibration every time (the Jan–Apr audit found reported Google ROAS of 337× vs ~270× real purchase-only — a ~25% overstatement), and channel drift (posting collapse, dormant LinkedIn/Pinterest) went unnoticed for months until a multi-day audit surfaced it.

## Current state (narrative — feeds the workflow diagram)
Campaign performance data lives in: **Metricool** (social + reported ad metrics), **Meta Ads Manager**, **Google Ads + GA4**, **Klaviyo** (newsletter campaigns), and **Shopify** (sales — the "Andrews KPI Dashboard Shopify" summary tabs). Eknoor compiles channel/paid reporting monthly; every promo gets an Excel post-mortem ([HO] template) filled by hand by Marketing, Ecomm, Buying and Stores — newsletter metrics, paid metrics and IG metrics are copied in cell by cell, and online sales data is not available until 14 days post-promo. Deep questions ("is paid actually working?") require audit-scale efforts (the Jan–Apr Social & Paid Audit). Metricool's all-goals conversion values overstate ROAS vs real purchases, so figures must be recalibrated manually each time, and the team has an explicitly open decision on which ROAS definition to report. Bailey's social media reporting project covers part of this and would be absorbed.

## Stakeholders — mini RACI
| Person / role | R | A | C | I |
|---|---|---|---|---|
| Nadine Shebl (Marketing — delivery lead) | ✓ | | | |
| Eknoor Thind (Social/Paid — metric definitions, calibration) | ✓ | | | |
| Sarah Magwood (Marketing lead) | | ✓ | | |
| Bailey Grant (social reporting project — absorbed) | | | ✓ | |
| Joe Mason (Production/Content — submitter, content data) | | | ✓ | |
| Mark & Vinny (IT — connector/security review) | | | ✓ | |
| Privacy (PIPEDA / Law 25 review — customer data) | | | ✓ | |
| Anne (VP — approver), Darren, Ecomm & Buying leads | | | | ✓ |

## C · Solution (1 option, max 3)
- **C1 End-state:** One live Looker Studio dashboard showing campaign→revenue performance across social, paid, email and Shopify — same numbers for everyone, refreshed daily, under one agreed purchase-only ROAS definition. Monthly reports and promo post-mortems start from filled-in data, not blank templates.
- **C2 What it uses:** Existing software (Looker Studio — free, Metricool, Shopify, GA4) + **new SaaS subscription (Supermetrics connectors)**.
- **C3 Why not do nothing:** Reporting burns ~200 hrs/yr, post-mortem data lags promos by 14 days, and the audit just found a ~25% ROAS overstatement — decisions on 47–75× ROAS ad spend deserve live, agreed numbers.
- **Options considered:**
  - **A (chosen): Looker Studio + Supermetrics + Metricool** — managed connectors, low build effort, refreshes daily, absorbs Bailey's project. Trade-off: annual licence cost.
  - **B: Custom pipeline (Claude/n8n → Sheets → Looker)** — no licence, but fragile against API drift, significant upkeep, and effectively rebuilds what Supermetrics sells.
  - **C: Status quo** — keep Excel post-mortems and periodic audits; cost of doing nothing is High (see B3).

### Digital projects only (conditional)
- **C-D1 Platform / model:** Google Looker Studio + Supermetrics connectors + Metricool API. No generative AI in v1 (optional later: Claude-drafted insight commentary).
- **C-D2 The single safety rule:** **Aggregate metrics only — no customer-level PII (names, emails, addresses) ever leaves the source systems; all connectors read-only; dashboard access gated to named Andrews accounts by role.**
- **C-D3 What it needs to access:** Read-only, campaign/summary level: Meta Ads, Google Ads, GA4, Klaviyo (campaign stats), Shopify (sales summaries), Metricool. No write access anywhere.

## D · Money in, money out (MANDATORY — CAD, $40/hr Andrews standard)
- **D1 One-time cost:** **~$2,400 (~$0 cash)** — _assumption:_ ~60 hrs build: Nadine ~32 (connectors + dashboard pages), Eknoor ~16 (metric dictionary + calibration), Bailey ~8 (migrating social reporting), IT ~4 (review).
- **D2 Ongoing cost / year:** **~$3,900/yr** — _assumption:_ Supermetrics licence ~$3,400/yr CAD (mid-tier; vendor quote to be confirmed — pricing scales with connector count, see E3) + ~12 hrs/yr upkeep ($480). Looker Studio is free; Metricool already licensed.
- **D3 Expected annual return:** **~$8,600/yr** — _assumptions:_
  - Time saved: **~140 hrs/yr × $40 = $5,600** — assembly automated across everyone in the process (Eknoor's monthly reporting ~72 hrs/yr, post-mortem data-filling across Marketing/Ecomm/Buying ~64 hrs/yr, ad-hoc leadership pulls ~24 hrs/yr, audit-scale deep-dives ~40 hrs/yr ≈ 200 hrs today → ~60 hrs of human commentary/insight retained).
  - Revenue upside (counted conservatively): **$3,000/yr** — live ROAS visibility lets Marketing redeploy ~$250/mo of the ~$4K/mo paid budget from under- to over-performing campaigns weeks sooner; at even a small fraction of the observed 47–75× ROAS spread this exceeds $3,000. Uncounted upside: ending definition disputes, catching channel drift early.
- **Payback:** D1 ÷ (D3 − D2) × 12 = 2,400 ÷ 4,700 × 12 ≈ **6 months**
- **3-yr net benefit:** (8,600 − 3,900) × 3 − 2,400 = **~$11,700**

## E · How we'll do it
| Phase | Target end | Key deliverable that proves it's done |
|---|---|---|
| 1 · Approve & define | 28 Aug 2026 | Supermetrics quote confirmed; IT + Privacy review passed; **signed-off metric dictionary incl. the purchase-only ROAS definition** (the open team decision from the audit) |
| 2 · Build | 18 Sep 2026 | Connectors wired (Meta, Google Ads, GA4, Klaviyo, Shopify, Metricool); dashboard pages live to Marketing pilot group (overview, per-channel, per-campaign, promo view) |
| 3 · Calibrate & parallel-run | 16 Oct 2026 | 4/4 weeks of dashboard numbers matching manual reports incl. one promo; Bailey's social reporting migrated |
| 4 · Roll out | 30 Oct 2026 | Role-based access for Ecomm/Buying/leadership; SOP published; first post-mortem produced from the dashboard |
- **E2 People & hours/week:** Nadine ~8 hrs/wk (build weeks); Eknoor ~4; Bailey ~2; Joe ~1; IT ~4 hrs total.
- **E3 Pre-requisites:** Supermetrics quote (licence tier by connector count); Privacy review (customer data → PIPEDA / Law 25); admin access to ad accounts, Klaviyo, GA4; the ROAS-definition decision on the Phase-1 agenda.

## F · Risk & the ask
- **F1 Biggest risk:** The dashboard confidently shows wrong numbers — connector defaults (all-goals conversion values) overstate ROAS ~25% vs real purchases, and a trusted-but-wrong dashboard is worse than manual reports.
- **F2 Mitigation / rollback trigger:** Metric dictionary agreed *before* build; 4-week parallel run vs manual reports; every tile footnoted with source + definition; rollback = revert to manual reporting (fully intact). Trigger: any parallel-run week diverging >5% unexplained.
- **F3 Approver (a named human):** **Anne (VP)** — sign-off chain: Anne → IT (Mark & Vinny) → Privacy.
- **F3 Decision requested:** Approve **~$2,400 one-time build (~$0 cash) + ~$3,400/yr Supermetrics licence**, and green-light the IT + Privacy review to start Phase 1.

## G · How we'll know it worked
- **G1 Ship gate (+30 days):** Live and refreshing daily; Nadine trained owner; SOP published & linked; Marketing/Ecomm/Buying/leadership have role-based access; manual fallback tested.
- **G2 Value gate (+90 days):** Time saved ≥ 12 hrs/mo (measured); adoption ≥ 80% of Marketing using it weekly; monthly report + ≥1 post-mortem produced from the dashboard; **custom KPI (required): post-promo reporting lag ≤ 3 days (from 14), with 100% of leadership-reported ROAS figures on the agreed purchase-only definition.**

## Links & evidence (for the Asana ticket)
- Repo: `productionmanager1/production-management`, branch `claude/campaign-performance-dashboard-yq5d8z`, folder `proposal/campaign-performance-dashboard/`
- Artifacts: `detailed-scoping.html` · `exec-summary.html` · `workflow-systems-architecture.html` · `asana-ticket.md`
- Evidence: Andrews Social & Paid Media Audit Jan–Apr 2026 (Eknoor) · [HO] Post-Mortem Mother's Day 2026 · Marketing Innovation recap 4 Feb 2026
- Directory item: AI Agents & Workflow Directory → "Marketing KPI Dashboard" (a.k.a. Unified Performance Dashboard)
