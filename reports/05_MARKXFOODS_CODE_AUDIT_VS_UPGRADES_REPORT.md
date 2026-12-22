# MarkXFoods — Current Codebase vs. Upgrades & Roadmap Report (Shareable Review Pack)

> **Purpose:** Clear, factual audit of **what is ALREADY built in `markxfoods-core`** versus **what we will upgrade, fix, and build** across our 4-Phase Roadmap — structured for Google Sites / Mind Maps and review by **Raj & Harsh**.  
> **Codebase Governance:** Single unified repository (`markxfoods-core`, `dev` branch) with strict **3-Bucket Separation** (`Bucket 1: Git Code`, `Bucket 2: Local Non-Git Runtime Data`, `Bucket 3: External Security Vault`).

---

## 1. Visual Roadmap: Current Foundation → Upgraded MarkXFoods Platform

```mermaid
flowchart LR
    subgraph NOW["Currently Built in markxfoods-core"]
        C1["Swiggy, Zomato & Petpooja Scrapers"]
        C2["SQLite WAL Lakes (Reports, Payouts, Details)"]
        C3["Payout & Report Normalizers (Toing + Hyperpure + Ad Headers)"]
        C4["Flask Cockpit (11 Templates, 2-Role Auth, RCA & Anomaly Engine)"]
    end

    subgraph UP["Planned 4-Phase Upgrade"]
        P1["Phase 1: Test & Tweak Scrapers + Swiggy Ads + Edge Failover"]
        P2["Phase 2: Column-by-Column DB Schema + Weekly Payout Fix + Consent/Tickets"]
        P3["Phase 3: Validate Metrics 1-by-1 (Ads SPO, DPO, Dual UE, 7 Sentinels)"]
        P4["Phase 4: 3-View Dashboards + 4-Tier RBAC + 7-Section PDF + Live Shield"]
    end

    NOW --> P1 --> P2 --> P3 --> P4
```

---

## 2. Module-by-Module Audit: Already Built vs. Upgrades We Will Build

### A. Scrapers & Data Ingestion
| Area | Currently Built in `markxfoods-core` | Upgrades & Fixes We Will Build |
| :--- | :--- | :--- |
| **Swiggy Scrapers** | `swiggy_report_downloader.py`, `swiggy_payout_downloader.py`, `swiggy_past_orders_scraper.py`, `swiggy_menu_scraper.py`, weekly/monthly batch scrapers | • Test & harden existing scrapers (**Phase 1**)<br>• **NEW: Swiggy Ads Campaign Scraper** (daily CPC clicks/impressions for parity with `zomato_ads_scraper.py` & Sentinel #1) |
| **Zomato Scrapers** | `zomato_report_downloader.py`, `zomato_payout_downloader.py`, `zomato_past_orders_scraper.py`, `zomato_ads_scraper.py`, `zomato_full_menu_scraper.py`, monthly repo downloader | • Test & harden existing scrapers (**Phase 1**)<br>• Auto-pull **`Items on Hold` & `Images on Hold`** with rejection reasons |
| **POS Adapters** | `petpooja_adapter.py`, `petpooja_menu_scraper.py`, `petpooja_item_variation_and_area_level_scraper.py`, `pos_factory.py` | • Wire **3-Way Order Matching** (`POS ↔ Live Aggregator ↔ Weekly Payout`) + **2-Way No-POS Fallback**<br>• Pluggable adapters ready for `Rista` & `UrbanPiper` |
| **Scraping Topology** | Local Playwright/CDP stealth runner (`human_stealth.py`, `session_vault.py`) | • **Outlet Edge IP Primary + Home Prod PC Failover** (zero Oracle/datacenter IP scraping) driven by declared 2-shift working hours |

---

### B. Database Schema & Normalization Engines
| Area | Currently Built in `markxfoods-core` | Upgrades & Fixes We Will Build |
| :--- | :--- | :--- |
| **Core Tables (`core/database.py`)** | `daily_business_metrics`, `monthly_business_summary`, `live_orders`, `weekly_summaries`, `monthly_summaries`, `orders_master`, `deductions_master`, `discount_campaigns`, `swiggy_store_catalog_health`, `zomato_ads_campaigns`, `brands`, `outlets`, `outlet_credentials`, `commercial_contracts` | • **Add New Core Tables:** `monthly_approvals` (`Approval_ID` + construct caps), `dispute_tickets` (refund recovery ledger), `poc_assignments`, `holiday_closures`, `dual_ue_metrics`, `organic_hygiene_audits`, `partner_mous`<br>• **Extend `outlets`:** `MANAGED (YES/NO)`, 2-shift working hours, `Toing` child sub-config, `Swiggy/Zomato POC` contacts |
| **Payout Normalizer (`payout_normalizer.py`)** | Already parses granular Swiggy & Zomato ad headers (`CPC`, `CBA`, `Unlimited`, `Top Picks`, `Hyperboost`, `Brandverse`, `Tryouts`, `Extra Inventory Ads`) + `Toing` + `Hyperpure` into `deductions_master` | • **CRITICAL FIX:** Currently persists `deductions_master` & `discount_campaigns` only on **monthly** runs — fix weekly ingestion so weekly ad/discount actuals persist for mid-month pacing!<br>• Map all ad headers cleanly into **6 `Ads SPO` sub-buckets** |
| **Report Normalizer (`report_normalizer.py`)** | Parses daily sales, orders, funnel (`impressions`, `menu_opens`, `cart_builds`, `placed_orders`), ratings, and lumped `ad_spend` | • Split `ad_spend` into **6 `Ads SPO` buckets** + `FOC` credits<br>• Add `SDPO`/`ZDPO`/`CDPO`, `FOR/MFR`, `Item Availability %`, `Non-Refunded Complaints`<br>• Enforce **Weighted-Totals-Only Math** & **Order-Export PII Strip (DPDP)** |

---

### C. Fraud Sentinels, Alerts & RCA
| Area | Currently Built in `markxfoods-core` | Upgrades & Fixes We Will Build |
| :--- | :--- | :--- |
| **Anomaly & RCA (`anomaly_alerting.py`, `rca_engine.py`)** | `evaluate_uptime_anomalies`, `evaluate_cancellation_anomalies`, `evaluate_completeness_anomalies`, `evaluate_operational_slas`, `analyze_sales_drop_discrepancies`, basic `auditCandidates` in JS | • Upgrade into all **7 Tightened Symmetric Fraud Sentinels** (Zero-tolerance Month-End & `Ads SPO`; `5–10%` CPC; `1–2%`/`3%+` `RDPO`; Bank-offer `RDGMV`; `Toing` price-as-discount; Weekend/Post-Revoke)<br>• Add **15-Min / 2-Order Auto-Close Circuit Breaker** (per-outlet × per-platform toggles)<br>• Add **3-Tier Data-Health Queue (`High/Med/Low`)** & **Daily Complaint Alerts** (`WhatsApp Utility` / `Telegram` / `Email`) |

---

### D. Dashboards, RBAC, Menu & Client Reporting
| Area | Currently Built in `markxfoods-core` | Upgrades & Fixes We Will Build |
| :--- | :--- | :--- |
| **Auth & Onboarding (`app.py`, `onboarding_service.py`)** | 2-role auth (`super_admin`, `partner`) + `MerchantOnboardingService` | • Upgrade to **4-Tier Universal RBAC** (`Root`, `Super Admin`, `Admin`, `User` + `Mapped MarkX POC`)<br>• Add **2-Stage Dynamic OTP e-Sign MoU**, **Master Manager Mapping**, & **Founder-Approval Delete Guard** |
| **Web Cockpit (`dashboards/`)** | 11 HTML templates (`index.html`, `executive_dashboard.html`, `payout_optimization.html`, `orders_dashboard.html`, `rca_optimization.html`, `tracking_dashboard.html`, etc.) + Universal Toggles + `merchant_pulse_service.py` | • Consolidate & upgrade into the **3 Clean Views:** **Restaurant View** (5-Anchor DoD + `Swiggy/Zomato/Both` + **`Res UE`**), **POC View** (Live Monitor + Holiday Closures + Inline `RCA`), **Super View** (POC Rankings + **`Our UE`**)<br>• Add **3-Benchmark Rolling Burn Context** (`MTD` / `3 Payouts` / `3 Months`) |
| **Menu & Reports (`parity_matrix.py`)** | Menu parity matching & Excel report builders | • Add **3-Way SKU Matrix** (`Dine-In ↔ Swiggy ↔ Zomato ↔ Toing`), **Manual Dish Costing**, **Smart Combos**, **Team-Only Photo Gate**, & **1-Click 7-Section Monthly Brand PDF Report** |

---

## 3. Possibilities for Future Upgrades (Parked `V2.1+ / V3+`)
* **Competitor Intelligence Module:** Automated local competitor price, menu, and discount benchmarking.
* **Meeting Minutes (`MoM`) & Action Tracker:** Structured recording and follow-up tracking for partner review meetings (linked to Pinned Outlet Notes).
* **Additional Aggregator Adapters:** `Ownly`, `Magicpin`, `DotPe`, `Flipkart`, `Swiggy Dineout` plugged into the same Dual-ID adapter.
* **Partner Self-Serve Circuit Breaker Toggles:** Allowing Restaurant `Admin` to adjust `ITEM_LEVEL` vs `OUTLET_LEVEL` toggles directly after initial rollout.
* **AI Review Theme Summarizer:** Automated `What Customers Are Saying` extraction from written customer reviews.

---

## 4. Locked 4-Phase Build Execution Sequence
1. **Pre-Build Gate:** Finish pending Raj operational sheets + lock Monthly Consent Flow + finalize Architecture & Tech Stack + review Master Terminology Dictionary one-by-one.
2. **Code Phase 1:** Test & tweak existing `markxfoods-core` scrapers (Swiggy, Zomato, Petpooja) + add Swiggy Ads scraper.
3. **Code Phase 2:** Pick payout & report columns **column-by-column** → build DB migrations & fix weekly payout persistence.
4. **Code Phase 3:** Validate metrics & formulas **one-by-one** (`Ads SPO`, `DPO/DGMV`, `Dual UE`, 7 Fraud Sentinels).
5. **Code Phase 4:** Finalize Analytics → 3-View Dashboards → 7-Section PDF Reports → 4-Tier RBAC Login & UI/UX.

---

## 5. Open Review Questions for Raj & Harsh
1. From **Code Phase 1–4**, which single upgrade (e.g., **7 Fraud Sentinels**, **Live Outlets Monitor**, or **7-Section Monthly PDF**) creates the biggest immediate "wow" factor for restaurant owners on Day 1?
2. Among the **Parked `V2.1+` possibilities**, is there anything you believe should be pulled forward into MVP?
