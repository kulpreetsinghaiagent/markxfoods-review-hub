# MarkXFoods — Dashboards & Key Features per Plan Report (Shareable Review Pack)

> **Purpose:** Complete blueprint of **MarkXFoods's 3-View Dashboard Architecture**, **4-Tier Universal RBAC**, **7-Section Monthly Brand Report**, and **Modular Plan/Tier Feature Matrix** — structured for Google Sites / Mind Maps and review by **Raj & Harsh**.  
> **Commercial Note:** Final INR pricing, payment schedules, and commission splits are intentionally **deferred until the product reaches market-ready state** (all prices will display as `<Total> rs (<Base>+<Tax>)`).

---

## 1. Universal 4-Tier RBAC ↔ 3-View Mapping

```mermaid
flowchart LR
    subgraph RBAC["Universal 4-Tier RBAC"]
        R1["Root (Level 4 - Founder Only)"]
        R2["Super Admin (Level 3 - Core Team)"]
        R3["Mapped MarkX POC (Account Manager)"]
        R4["Admin (Level 2 - Partner Owner)"]
        R5["User (Level 1 - Outlet Manager)"]
    end

    subgraph VIEWS["3 Purpose-Built MarkXFoods Views"]
        V1["Super View (Whole-Sole Command Center)"]
        V2["POC View (Portfolio + Live Monitor)"]
        V3["Restaurant View (Brand / Outlet Cockpit)"]
    end

    R1 --> V1
    R2 --> V1
    R3 --> V2
    R4 --> V3
    R5 --> V3
```

---

## 2. Detailed Breakdown of the 3 Dashboard Views

### A. Restaurant View (`Admin` / `User` — Brand & Outlet Owners)
* **Universal Toggle Binding Law:** Every single card, chart, table, and modal updates instantly when switching:
  1. **Platform:** `Swiggy` | `Zomato` | **`Both in One Go`** (plus side-by-side platform split reports)
  2. **Entity:** `All Brands` → `Brand` → `Single Outlet` (zero sibling leakage)
  3. **Time Window:** **5-Anchor Daily Comparisons** (`Day - 1`, `Day - 2`, `SDLW` Same Day Last Week, `SDLLW` Same Day Last-to-Last Week, `Same Day Last Month`) + `WoW` + `MoM` + Custom Ranges
  4. **Financial Lens:** `Food GMV` vs `Customer Paid` vs `Net Bank Settlement`
  5. **Operational Toggles:** `Hyperpure` (Zomato) & `Packaging Material` (Swiggy) excluded from Burn % by default (viewable separately)
* **Core Panels:**
  - Executive KPI strip (GMV, OPD, AOV, Realization %, Net Bank Payout)
  - **`Ads SPO`** panel (`Total` + 6 sub-buckets: CPC, CBA, Unlimited, Hyperboost, Top Picks, Topical/Other)
  - **`DPO / DGMV`** panel (Target-band `CDPO`, `SDPO`/`ZDPO`, `RDPO`, Platform-Funded Share %)
  - Funnel (`I2M`, `M2C`, `C2O`/`M2O`), Availability, KPT, `FOR/MFR`, Star Ratings vs Written Reviews
  - **Restaurant Side UE (`Res UE`):** True per-order P&L (Food GMV − `RDPO` − Commission/PG/GST − `Ads SPO` − Packaging − Food Cost/COGS − Penalties → **Net Contribution per Order**)
  - **3-Benchmark Rolling Burn Context:** `Current MTD` vs `Avg (Last 3 Payouts)` vs `Avg (Last 3 Months)`

### B. POC View (`Mapped MarkX POC` — Account Managers)
* **Scoped Filter Bar:** `Merchant → Brand → Outlet → Platform` (strictly restricted to assigned merchants).
* **Everything in Restaurant View, PLUS:**
  - **Live Outlets Monitoring System:** Intraday online/offline status, item availability %, live order pulse, and instant bleed/downtime alerts (suppressing planned closures automatically).
  - **Holiday & Time-Slot Closure Manager:** Mark `PLANNED_CLOSURE` at Full-Day or specific Time-Slot level.
  - **Inline `RCA & Actioning` Column:** 1-line root-cause & action log right next to daily Sales/Impressions drops.
  - **3-Tier Data-Health Queue (`High / Medium / Low`):** Automated sync/integrity triage replacing manual checklists.
  - **Menu Hygiene Queue:** Auto-tracks `Items on Hold`, `Images on Hold`, missing photos/descriptions, and team-only photo upload workflow.
  - **Dispute Ticket Recovery Ledger:** `Over-Deducted ₹ → Disputed ₹ → Credited ₹ → Pending Recovery ₹`.

### C. Super View (`Root` / `Super Admin` — Executive Command Center)
* **Whole-Sole Portfolio View:** Aggregated across **all Merchants, Brands, Outlets, Platforms, and POCs**.
* **Exclusive Executive Panels:**
  - **POC Performance Rankings:** Portfolio GMV, OPD, `Ads SPO` control, `RDPO` vs `SDPO`/`ZDPO`, Realization %, Ticket Recovery Speed, and **`Highest / Weakest Parameter`** per POC.
  - **MarkXFoods Side UE (`Our UE`):** Revenue per outlet/merchant vs POC bandwidth cost, infra/WhatsApp messaging cost → Net Margin per POC & per Client (`<Total> rs (<Base>+<Tax>)`).
  - **Global Live Fleet Health:** Real-time overview of online/offline outlets, active Red Alerts, scraper edge heartbeats vs Home Prod PC failover status.
  - **Governance Controls:** Add AMs, assign/unmap POCs, approve delete requests (`Founder-Approval Delete Guard`).

---

## 3. Standardized 7-Section Automated Monthly Brand Report

One-click PDF export delivered via **Email Pack (`0 rs (0+0)`)**, **1-to-1 WhatsApp Utility Pack** (Meta Cloud API, `< 5 MB` PDF), or **Telegram Group Bot (`0 rs (0+0)`)** — zero unofficial WhatsApp Group bots.

| Section | Contents | Design Rule |
| :--- | :--- | :--- |
| **Cover Page** | Combined GMV, Total Orders, Blended AOV, Outlet IDs (`Z / S`), Table of Contents | **Keep `Burn %` OFF Cover & Page 1** (show growth & cash first) |
| **1. Brand Overview** | NSPD, Orders, Blended AOV, Zomato vs Swiggy Split Bar, OPD/AOV/Disc Burn trend, Ratings | Weighted-totals-only math (no averaged daily %s) |
| **2. Platform Comparison & MoM** | Store-level Zomato vs Swiggy share, GMV/Net Pay/Ads/Discounts, separate MoM Growth % | Symmetric side-by-side layout |
| **3. Quality, Availability, Cancellations & Reviews** | KPT, Online %, `FOR/MFR`, Non-Refunded Complaints, Outlet-Driven Cancellations (`₹` + reasons), **Star Ratings (`≤3★` vs `4–5★`) vs Written Reviews**, **`What Customers Are Saying`** | Replicated identically on both Swiggy & Zomato |
| **4. Top Categories & Add-Ons** | Category Sales %, Add-Ons Qty & `₹` Revenue (future: Sell-Through & Attachment %) | Highlights AOV levers |
| **5. Zomato & Swiggy P&L** | Monthly payout waterfall per platform | **`Hyperpure` & `Packaging Material` explicitly OUT of Burn %** |
| **6. Key Insights & Flags** | Auto-generated plain-English highlight cards (Growth, Top Review Issue, Cancel Reason, Burn Watch, Rating Watch) | Executive-ready, zero jargon |
| **7. Glossary & Data Notes** | Formula definitions & data-reconciliation footnotes | Full transparency for owners |

---

## 4. Proposed Modular Feature Matrix by Plan (For Review — Pricing Deferred)

> *Note:* Final tier packaging and INR pricing will be locked once the core product is market-ready.

| Feature Module | `Base` (Monitoring & Truth) | `Pro` (Active Shield & Audit) | `Ultimate` (Full Growth & Agency) |
| :--- | :---: | :---: | :---: |
| 3-Tier Dual-ID Onboarding + Vaulted Logins | ✅ | ✅ | ✅ |
| Restaurant View (`DoD / WoW / MoM / SDLW / SDLLW`) | ✅ | ✅ | ✅ |
| `Swiggy` / `Zomato` / `Both-in-One-Go` Universal Toggles | ✅ | ✅ | ✅ |
| Weighted-Totals Payout Waterfall (`Toing` & `Hyperpure` split) | ✅ | ✅ | ✅ |
| 7-Section Monthly Brand Report (Email + Dashboard Archive) | ✅ | ✅ | ✅ |
| Yellow Digest Alerts (Daily / Weekly / Monthly) | ✅ | ✅ | ✅ |
| **7 Symmetric Fraud & Leakage Sentinels (Red Instant Alerts)** | — | ✅ | ✅ |
| **Monthly Consent & `Approval_ID` Budget Lock** | — | ✅ | ✅ |
| **Dispute Ticket & Refund Recovery Ledger** | — | ✅ | ✅ |
| **15-Min / 2-Order Auto-Close Circuit Breaker** | — | ✅ | ✅ |
| **Live Outlets Monitor + Holiday/Time-Slot Closures** | — | ✅ | ✅ |
| **Daily Automated Complaint Alerts** | — | ✅ | ✅ |
| **WhatsApp Utility PDF Delivery / Telegram Group Bot** | Add-On | ✅ | ✅ |
| **3-Way POS Order Matching (`Petpooja` / `Rista` / `UrbanPiper`)** | — | Optional | ✅ |
| **Restaurant Side UE (`Res UE` + Manual Dish Costing)** | — | ✅ | ✅ |
| **POC View + Super View (`Our UE` + Multi-Brand Agency RBAC)** | — | — | ✅ |
| **Inline `RCA & Actioning` + 3-Tier Data-Health Queue** | — | — | ✅ |

### One-Time Optional Add-Ons
1. **Menu Engineering & 3-Way SKU Matrix Top-Up:** `Dine-In ↔ Swiggy ↔ Zomato ↔ Toing` SKU parity, Item-Level Realization Waterfall, Smart Combos, Recommended Pricing & Max Safe Discount Ceiling.
2. **Competitor Menu Audit Add-On:** Local competitor comparison for missing images, descriptions, structure, new items, and dead-item pruning.
3. **Fresh Aggregator Onboarding (Stream B):** For outlets not yet live on Swiggy/Zomato.

---

## 5. Open Review Questions for Raj & Harsh
1. Which **single feature** should move up or down between `Base`, `Pro`, and `Ultimate` to maximize partner conversion?
2. On **POC View**, what top 5 ranking metrics matter most for evaluating Account Managers fairly?
3. Are there any missing metrics in the **7-Section Monthly Report** that restaurant owners always ask for during review calls?
