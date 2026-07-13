# Asana ticket — paste-ready

**Task name:** `Project home — friday-reports`
**Project:** AI Agents and Workflow Directory (same board as the outlook-mcp gold standard)
**Suggested tags:** `Grocery Run` · `Production/Content` · `Decision requested` — tag/assign the leadership stakeholder who approves time asks, and add Marketing/Ecomm leads as collaborators (they receive the report).
**Attachments:** `proposal/business-case.html`, `proposal/exec-summary.html`, `proposal/workflow-systems-architecture.html` (from repo `productionmanager1/production-management`).

---

Project home — friday-reports. **#Decision requested:** approve ~2.5 days build time. Central home for the project; updates logged here.

Tier: Grocery Run · Type: Workflow automation (Digital) · Owner: Joe M (Production / Content) · Repo: productionmanager1/production-management

**What it is**
An automated Friday-report pipeline that compiles the weekly SKU sell-through + content engagement report for Marketing/Ecomm. A scheduled Claude routine pulls sell-through from Shopify and engagement from the existing andrews-tools server (read-only), assembles a fixed template — week-over-week sell-through, top/bottom movers, engagement highlights, cross-flags (e.g. high-engagement SKUs with low stock) — and saves a draft for human review. Human touch drops from 1–2 hrs to ~15 min per week.

**Latest update — proposal (Jul 2026)**
Business case complete (A–G), exec summary and workflow canvas in repo under `proposal/`. Awaiting approval of the time ask; build plan is Day 1 data pulls, Day 2 template + assembly, Day 2–3 scheduling + start of 4-week parallel-run validation.

**ROI (CAD, $40/hr) — whole project**
One-time ~$800 (~2.5 days, ~$0 cash) · ongoing ~$40/yr
Return ~$2,500/yr: ~62 hrs/yr of compilation time saved (~1.5 hrs/wk → ~15 min review). Consistency gains and reusable data-pull primitives for other reports are uncounted upside.
Payback ~4 months · 3-yr net ~$6,580

**Guardrail & risk**
Draft-only: never sends or distributes — a human always reviews first; read-only API scopes; writes only inside the report directory; every figure traceable to its source query. Risk: source schema/API drift breaking a pull — mitigated by fail-fast with clear error + manual process retained as fallback; silent inaccuracy — mitigated by a 4-week parallel run (go live only after 4/4 matching weeks).

**Artifacts & links**
In repo productionmanager1/production-management, `proposal/`: business-case.html (full A–G) · exec-summary.html (one-pager) · workflow-systems-architecture.html (canvas) · asana-ticket.md (this text). Related: AI Agents and Workflow Directory — Production AI Directory task; gold-standard reference: Project home — outlook-mcp.
