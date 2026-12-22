# MarkXFoods — Swiggy & Zomato Tracking, Metrics & Symmetry Report (Shareable Review Pack)

> **Purpose:** Comprehensive catalog of **every Swiggy & Zomato metric, ad construct, discount lever, and extraction mechanic** we will track inside MarkXFoods — structured for Google Sites / Mind Maps and peer review by **Raj & Harsh**.  
> **Core Law — Bi-Directional Platform Symmetry:** Nothing is hardcoded to only Swiggy or only Zomato. Every metric, ad bucket, discount rule, and leakage check discovered on Swiggy is replicated symmetrically on Zomato, and vice versa.

---

## 1. The Core Inversion: Aggregator Goal vs. MarkXFoods Goal

Aggregators optimize for platform revenue (`Ads RPO` & high restaurant-funded `RDPO`); MarkXFoods inverts the lens to protect **Net Bank Realization & Contribution Margin**.

```mermaid
flowchart TD
    subgraph BASIS["Platform % Calculation Basis"]
        B1["Swiggy % Basis = Food GMV"]
        B2["Zomato % Basis = Customer-Paid Value (GMV - Discount)"]
    end

    subgraph INV["Core Metric Inversion"]
        M1["Ads: Aggregator Maximises RPO --> MarkXFoods Minimises Ads SPO & Maximises Ad ROI"]
        M2["Discounts: Aggregator Maximises RDPO --> MarkXFoods Minimises RDPO & Maximises SDPO / ZDPO"]
        M3["Total Offer: Sustain CDPO / CDGMV% in Target Band to Protect M2O Conversion"]
        M4["Bottom Line: Maximise Net Bank Realization % & True Res UE"]
    end

    BASIS --> INV
```

---

## 2. `Ads SPO` (Spends Per Order) — Complete 6-Bucket Sub-Taxonomy

Unlike Swiggy's internal `Ads RPO` (which tracks only CPC spend ÷ orders), MarkXFoods tracks **Whole-Sole `Ads SPO`** (`Total Ad Spend ÷ Delivered Orders`) decomposed into **6 exact billing sub-buckets** mapped symmetrically across Swiggy & Zomato:

| MarkXFoods Metric | Formula | Swiggy Billing Headers Mapped | Zomato Billing Headers Mapped |
| :--- | :--- | :--- | :--- |
| **`ads_spo`** (Total) | `Total Ad Spend ÷ Delivered Orders` | Sum of all 6 buckets (incl. GST for payout audit; excl. `FOC` credits from paid cap) | Sum of all 6 buckets (incl. GST for payout audit; excl. `FOC` credits from paid cap) |
| 1. **`cpc_ads_spo`** | `CPC Spend ÷ Orders` | `CPC Ads`, `Cost Per Click`, `Cost Per Click - Ads` | `Manual CPC`, `BAU Ads` (Daily CPC) |
| 2. **`cba_ads_spo`** | `CBA Spend ÷ Orders` | `Search Ads (CBA)` | `BOS` (Dish / Category Search Boost) |
| 3. **`unlimited_ads_spo`** | `Unlimited Spend ÷ Orders` | `Unlimited Clicks`, `Automated UL Recovery`, `Ads Offer (Unlimited Clicks)` | `Singular GrowMax (SGM)`, `GM1`, `GM2` (Baseline DRR + Incremental %) |
| 4. **`hyperboost_ads_spo`** | `Hyperboost Spend ÷ Orders` | `Hyperboost`, `Hyperboost Elite` | Zomato Booster / Growth Packs |
| 5. **`top_picks_ads_spo`** | `Top Picks Spend ÷ Orders` | `Top Picks`, `Top Picks - Ads` | `Brand Tile` / Featured / Spotlight |
| 6. **`topical_tryouts_other_spo`** | `Other Ads Spend ÷ Orders` | `Topical`, `Try Outs`, `Brandverse`, `Co-Branded Partnership` | `Extra Inventory Ads`, `Investments in Growth (Misc)` |

* **Key Pacing Rules:**
  - **`FOC` (Free-of-Cost) Credits:** Tracked separately on BOTH platforms so free credits never trigger false overspend alerts.
  - **Mid-Month Split Pacing:** Supports split daily budgets (`1st–9th` vs `10th–30th`) and `GM2` (`X%` on baseline DRR + `Y%` on incremental sales above baseline).
  - **Non-Operating Exclusions:** `Hyperpure` (Zomato) and `Packaging Material` (Swiggy) are strictly excluded from Ads & Burn %.

---

## 3. Discount Optimization Logic (`DPO` & `DGMV` — `S → Z` Mirroring)

| Metric (Swiggy) | Mirror (Zomato) | Formula | MarkXFoods Direction | Why |
| :--- | :--- | :--- | :--- | :--- |
| **`RDPO`** / **`RDGMV`** | **`RDPO`** / **`RDGMV`** | `Restaurant Discount ÷ Orders` | **MINIMISE** | Direct restaurant margin burn |
| **`SDPO`** / **`SDGMV`** | **`ZDPO`** / **`ZDGMV`** | `Platform Discount ÷ Orders` | **MAXIMISE** | Free platform-funded order lift |
| **`CDPO`** / **`CDGMV%`** | **`CDPO`** / **`CDGMV%`** | `(RDGMV + EO Burn + SDGMV/ZDGMV) ÷ Orders` (or `÷ Basis`) | **SUSTAIN IN TARGET BAND** | Keeps customer offer competitive without over-burning |
| **`SDPO / CDPO %`** | **`ZDPO / CDPO %`** | `Platform Discount ÷ Total Customer Discount` | **MAXIMISE** | Measures how well we shift discount cost onto the aggregator |

* **Smart Codes & Segment Tracking (Both Platforms):** Track `All Users`, `New`, `Repeat`, `Lapsed/Mid-Market`, co-funding sharing splits (`60-40`, `70-30`, `80-20`), and MOV-tiered coupon ladders symmetrically on both Swiggy and Zomato.

---

## 4. Bi-Directional Swiggy ↔ Zomato Parity Matrix

| Discovered on Swiggy (Raj) → **Replicated on Zomato** | Discovered on Zomato (Harsh) → **Replicated on Swiggy** |
| :--- | :--- |
| 1. **2-Stage Ad Extraction Defense:** Silent CPC rate inflation + Month-end zero-delivery deduction dumping across all ad headers. | 1. **`FOC` Credits & Mid-Month Split Pacing:** Exclude free ad credits from paid caps and track split daily budgets (`1st–9th` vs `10th–30th`). |
| 2. **Unspent Budget Skimming & Multi-Product Stacking:** Cross-month `Month N Delivered vs Month N+1 Wk 1 Deducted` check + `>2` stacked ad headers. | 2. **Smart Codes & Customer Segment Splits:** Track user segments (`New/Repeat/Lapsed`) + co-funding splits + MOV ladders. |
| 3. **6-Bucket `Ads SPO` Taxonomy:** Granular per-order ad tracking across all product types. | 3. **`Items on Hold` & `Images on Hold` Queue:** Auto-pull rejected/pending dishes & photos into the POC Menu Hygiene queue. |
| 4. **Bank/Card Coupon `RDGMV` Leakage Audit:** Scan order coupons (`AMEX*`, `AXIS*`, `HDFC*`, `ICICI*`, `SBI*`, `KOTAK*`) for `RDGMV > 0` & `Platform Discount == 0`. | 4. **`FOR / MFR` Accuracy, Non-Refunded Complaints & Star vs Written Reviews (`What Customers Are Saying`)** tracked identically. |
| 5. **Sub-Platform Price-as-Discount Trap & Hidden Commission Bundling (`Toing`):** Mirror onto Zomato value/sub-channels (`Everyday`, `Gold`, etc.) vs `commercial_contracts`. | 5. **3-Benchmark Rolling Burn (`MTD` / `Last 3 Payouts` / `Last 3 Months`) & Non-Operating Deduction Exclusion** (`Hyperpure` & `Packaging Material`). |
| 6. **Weekend Auto-Opt-In & Post-Revoke Leakage (`>24h`)** + **79-Metric Operational Parity** (`Menu/Photo/Addon/Combo Scores`, `AOV Buckets`, `Item Availability %`). | 6. **Strict Order-Export PII Strip (DPDP)** & **Weighted-Totals-Only Math Rule** (never average daily percentages). |

---

## 5. Operational, Funnel, Menu & Dual Unit Economics (`UE`)

### A. Funnel, Operations & Menu Hygiene (Tracked on Both Platforms)
* **Top-Line & Pace:** `Food GMV`, `Packaging Charges` (strictly separated), `Customer Paid`, `Orders` (Delivered + Settled Non-Delivered), `OPD`, `AOV` vs `Suggested MOV`.
* **Conversion Funnel:** `Impressions → Menu Opens (I2M) → Cart Builds (M2C) → Placed Orders (C2O / M2O)`.
* **Availability & Ops:** `Rest Availability % (Online %)`, `Item Availability %`, `Daily Ops Hours` (vs declared 2-shift schedule), `KPT`, `FOR/MFR Accuracy`, `Outlet-Driven Cancellations (₹ + reason)`.
* **Menu Hygiene & CX:** `No. of Items`, `Image Coverage %`, `Description Coverage %`, `Menu / Category / Addon / Combo Scores`, `Items/Images on Hold`, `Avg Rating`, `Star Split (≤3★ vs 4–5★)`, `% Orders Rated`, `Non-Refunded Complaints`.

### B. MarkXFoods Own Dual Unit Economics (`UE`) Engine
1. **Restaurant Side UE (`Res UE`):** Per-order & per-outlet true profitability:
   `Food GMV − RDPO − (Commission + PG + GST) − Ads SPO − Packaging − Food Cost (COGS) − Penalties = Net Contribution & True Bank Margin per Order`
2. **MarkXFoods Side UE (`Our UE`):** Internal SaaS/agency unit economics:
   `Client Revenue (Base + GST) − POC Bandwidth Cost − Infra / WhatsApp Utility Cost = Net Margin per POC & per Client`

---

## 6. Draft Master Terminology Dictionary (For One-by-One Finalization Before Build)
*(Every name below will be reviewed and locked one-by-one with the Founder before schema creation.)*
* **Ads:** `Ads SPO`, `CPC Ads SPO`, `CBA Ads SPO`, `Unlimited Ads SPO`, `Hyperboost Ads SPO`, `Top Picks Ads SPO`, `Other Ads SPO`, `Effective CPC`, `Ad ROI / ROAS`, `FOC Credits`
* **Discounts:** `RDPO / RDGMV`, `SDPO / SDGMV` (Swiggy), `ZDPO / ZDGMV` (Zomato), `CDPO / CDGMV%`, `Platform-Funded Share %`
* **Funnel & Ops:** `OPD`, `AOV`, `NSPD`, `I2M`, `M2C`, `C2O`, `M2O`, `Online %`, `Item Availability %`, `KPT`, `FOR / MFR`
* **Payouts & UE:** `Food GMV`, `Customer Paid`, `Realization %`, `Burn %`, `Res UE`, `Our UE`, `Toing Flag`, `Hyperpure Flag`

---

## 7. Open Review Questions for Raj & Harsh
1. Are there any **new Zomato or Swiggy ad billing headers** (2026) missing from the 6 `Ads SPO` buckets?
2. On **Zomato**, what exact value/sub-programs besides `Everyday` / `Gold` can cause `Toing`-style base-price vs channel-price distortion?
3. Any additional operational metrics from Raj's pending sheets (`Ads tracker`, `Availability`, `Code Dump`) we should reserve slots for now?
