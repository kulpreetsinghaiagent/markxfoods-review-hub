# MarkXFoods — Alert Systems & Fraud Sentinel Report (Shareable Review Pack)

> **Purpose:** Complete blueprint of MarkXFoods's **Active Defense, Alert Routing, 7 Tightened Fraud Sentinels, Circuit Breaker, Monthly Consent Lock, and Dispute Recovery Ledger** — ready for Google Sites / Mind Maps and review by **Raj & Harsh**.  
> **Symmetry Rule:** Every single alert and fraud sentinel runs symmetrically on **both Swiggy and Zomato**.

---

## 1. End-to-End Defense & Alert Architecture

```mermaid
flowchart TD
    A["Pre-Month Consent Lock (22nd-25th) --> Immutable Approval_ID"] --> B["Truth Feeds: Live Edge + Daily DOD + Weekly Payouts + POS"]
    B --> C{"7 Symmetric Fraud & Leakage Sentinels"}
    B --> D{"Live Intraday & Operational Monitors"}

    C -->|"RED (Critical / Zero-Tolerance)"| E["INSTANT Alert (T=0) + Daily/Weekly/Monthly Reports"]
    C -->|"YELLOW (Watch / Awareness)"| F["No Instant Ping --> Daily, Weekly & Monthly Digest"]

    D -->|"Unconsented Discount / Price Tamper"| G["15-Min OR 2-Order Auto-Kill Circuit Breaker"]
    D -->|"Unexpected Offline > 2h (Excl. Planned Closures)"| E
    D -->|"Daily Customer Complaints"| H["Automated Daily Kitchen/Staff Alert"]

    E --> I["Auto-Spawn Dispute Ticket ID (Over-Deducted --> Disputed --> Credited --> Pending)"]
```

---

## 2. Alert Severity & Delivery Discipline

| Severity | Trigger Behavior | Where It Appears | Goal |
| :--- | :--- | :--- | :--- |
| **🔴 RED (Critical)** | **`INSTANT` Alert (`T=0`)** to Founder / POC / Partner (`Email`, `WhatsApp Utility`, `Telegram Bot`) | Instant push **AND** re-surfaced in **Daily highlights, Weekly report, AND Monthly report** | Stop active money bleeding immediately |
| **🟡 YELLOW (Watch)** | **No instant ping** (prevents alert fatigue) | Logged cleanly in **Daily highlights, Weekly report, AND Monthly report** | Surface creep & trends with full audit trail |

---

## 3. The 7 Tightened Symmetric Fraud & Leakage Sentinels

Designed specifically to defeat both **Stage 1 (Silent Mid-Month CPC Rate Inflation)** and **Stage 2 (Month-End Zero-Delivery Deduction Dumping)** alongside discount & commission traps on **both Swiggy & Zomato**:

| # | Sentinel Name | Detection Mechanic | Locked Threshold & Severity |
| :-: | :--- | :--- | :--- |
| **1** | **Silent CPC Rate Inflation Detector** *(Stage 1 Defense)* | Tracks daily/weekly **Effective CPC (`CPC Spend ÷ Ad Clicks`)** per outlet against rolling baseline | **`+5% to +10%`**: 🟡 Yellow Watch<br>**`> +10%`**: 🔴 **RED Alert** |
| **2** | **Month-End Ad Dumping & Zero-Delivery Detector** *(Stage 2 Defense)* | Cross-checks payout `ads_growth` deductions against actual campaign delivery (`impressions`, `clicks`, `ad_orders`) and monitors Days 28–31 spikes, `2x–3x` fixed-fee jumps (`Top Picks`, `Unlimited`, `Hyperboost`), or round-number dumps | **ZERO TOLERANCE (`0%`)** on zero-delivery or unapproved month-end deductions → Instant 🔴 **RED Alert** |
| **3** | **`Ads SPO` Contract Cap, Unspent Budget Skimming & Multi-Product Stacking** | Reconciles weekly & cross-month payouts (`Month N Delivered` vs `Month N + Month N+1 Wk 1 Deducted`) against locked `Approval_ID` (`Approved Incl. GST`); flags `> 2` ad headers stacked in one weekly cycle | **ZERO TOLERANCE (`0%`)** above approved monthly plan or any `0 rs`-approved construct billed → Instant 🔴 **RED Alert** |
| **4** | **Bundle Over-Billing & Refund Aging** | Compares contracted bundle spend (`Brandverse`, `Unlimited`, `Hyperboost`, Zomato packs) vs actual served delivery (`> ±5%` variance) and tracks unresolved disputes | Variance **`> ±5%`** or Dispute **`> 7 days`** without credit note → 🔴 **RED Alert** |
| **5** | **Bank/Card Offer `RDGMV` Misclassification & `RDPO` Spike** | Scans order coupons for bank/card prefixes (`AMEX*`, `AXIS*`, `HDFC*`, `ICICI*`, `SBI*`, `KOTAK*`); tracks WoW `RDPO` / `RDGMV%` drift vs approved plan | Bank coupon with `RDGMV > 0` & `Platform Disc == 0`: **Zero Tolerance** 🔴 **RED**<br>`RDPO` drift **`±1% to ±2%`**: 🟡 Yellow<br>`RDPO` drift **`≥ +3%`**: 🔴 **RED** |
| **6** | **Sub-Platform Price-as-Discount Trap & Hidden Commission Bundling** *(Toing / Value Channels)* | Compares `Order_Item_Base_Price` vs `Contracted_Channel_Menu_Price` (catches e.g. ₹100 base vs ₹69 channel price booked as ₹31 restaurant discount); compares `Effective Commission %` vs `commercial_contracts.commission_rate_pct` | Price-as-discount defect: **Zero Tolerance** 🔴 **RED**<br>Hidden LD/loyalty bundling **`> +4%`** above contract: 🔴 **RED** |
| **7** | **Auto-Opt-In Weekend Campaigns & Post-Revoke Leakage** | Monitors discount activations **Fri 18:00 – Sun 23:59** without `Approval_ID`; cross-checks orders against logged opt-out/revoke timestamps | Unapproved weekend opt-in or coupon still live **`> 24 hrs`** post-revoke → 🔴 **RED Alert** |

---

## 4. Live Intraday Monitors & 15-Min / 2-Order Auto-Close Circuit Breaker

* **15-Minute / 2-Order Auto-Kill Circuit Breaker:**
  - Triggered on live unconsented discount, price tampering, or severe ad bleed (armed strictly after **Stage 2 Commercial MoU** is signed).
  - Fires **`T=0` alert** to Admin + Owner + POC; if unresolved, automatically pauses at **15 minutes OR 2nd affected order** (whichever happens first).
  - **Independent Granular Toggles:** Configurable per **Outlet × Platform** (`ITEM_LEVEL` vs `OUTLET_LEVEL` — e.g., Swiggy `ITEM_LEVEL` while Zomato `OUTLET_LEVEL`).
* **Continuous Live Outlets Monitor + Holiday / Time-Slot Manager:**
  - Monitors every `MANAGED = YES` outlet during declared 2-shift working hours.
  - Flags **`OFFLINE > 2 hours`** (configurable) or sudden discount panic-drop to **`0%`** vs 7-day baseline.
  - **Holiday & Operational Closure Manager:** `Root`, Partner `Admin`, or Mapped `POC` can log **Full-Day** or **Time-Slot** `PLANNED_CLOSURE` to suppress false outage alerts.
* **Daily Automated Complaint Alerts:** Captures and dispatches daily item/customer complaints via pluggable channel (`WhatsApp Utility` / `Telegram` / `Email`) so kitchen staff fix issues before ratings drop.
* **3-Tier Automated Data-Health Queue (`High / Medium / Low`):**
  - `High`: conflicting duplicate day values, missing full month, corrupted fractional counts, missing data marked complete.
  - `Medium`: missing specific dates, blanks, unmapped sibling outlets (`MANAGED = NO`).
  - `Low`: missing RID mappings.

---

## 5. Proposed Monthly Consent & `Approval_ID` Flow (With 4 Sanity Checks — *Pending Final Lock*)

1. **Draft (`22nd`):** Mapped POC drafts next month's `Outlet × Platform × Construct × Budget (+18% GST)` + `FOC` credits + mid-month splits.
2. **4 Automated Sanity Checks (System Gate Before Sending):**
   - *Contract & Mindset Guard:* Checks `Ads % + RDPO % + Commission %` against partner goal (`PAYOUT_CENTRIC` 50–55% vs `GROWTH_CENTRIC`).
   - *Organic Hygiene Gate:* Warns if Online %, Menu/Photo hygiene, or Packaging are broken before spending ad money.
   - *Historical Drift Check:* Compares proposed `Ads SPO` & `RDPO` against Last 3 Months Avg Burn & Last Month ROI.
   - *Default-Zero Construct Lock:* Every unlisted construct auto-locks to **`0 rs (0+0)`** so any surprise billing fires an instant 🔴 Red Alert.
3. **Partner Consent & Immutable `Approval_ID` (`23rd–25th`):** Partner `Admin` approves via OTP / portal click → locks `APR-YYYYMM-OUTLET-PLAT`.
4. **Mid-Month Revisions (`APR-...-REV1`):** Any budget hike or festive top-up requires fresh partner consent.
5. **Weekly & Month-End Audit → Auto-Dispute Ledger:** Any breach auto-spawns a **Ticket ID** tracking **`Over-Deducted ₹ → Disputed ₹ → Credited ₹ → Pending Recovery ₹`**.

---

## 6. Open Review Questions for Raj & Harsh
1. On **Sentinel #1 (CPC Inflation `5–10%` 🟡 / `>10%` 🔴)**, should festive weekends (Diwali / New Year) have a temporary approved band override or stay strict?
2. On **Sentinel #5 (`RDPO` `1–2%` 🟡 / `3%+` 🔴)**, any edge cases where co-funded platform promos temporarily skew daily `RDPO` before weekly settlement?
3. Are the **4 Pre-Approval Sanity Checks** sufficient, or should we add a 5th check (e.g., **New Outlet < 15–20 ratings** warning before high ad spend)?
