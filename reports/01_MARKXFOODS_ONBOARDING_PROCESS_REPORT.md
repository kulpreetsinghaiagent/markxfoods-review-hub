# MarkXFoods — Onboarding Process Report (Shareable Review Pack)

> **Purpose:** Complete end-to-end partner onboarding blueprint for **Google Sites / Mind Map creation** and peer review by **Raj & Harsh** to suggest upgrades or edge-case fixes.  
> **Scope:** Platform-agnostic (Swiggy, Zomato, `Toing` sub-config, and future aggregators).  
> **Privacy Note:** Zero credentials, secrets, PAN numbers, or personal dispute data included.

---

## 1. End-to-End Onboarding Mind Map & Flow

```mermaid
flowchart TD
    A["Lead / New Partner"] --> B["Tier 1: Mandatory First-Go Intake (Zero Friction)"]
    B --> B1["Merchant Legal Details (PAN mandatory, GSTIN optional)"]
    B --> B2["Brand & Outlet Details + Mandatory 2-Shift Working Hours"]
    B --> B3["Stage 1 Trial MoU (Dynamic Clauses + Email OTP e-Sign)"]
    B --> B4["Encrypted Portal Credentials + Circuit Breaker Pref"]
    B4 --> C["First Login & Master Manager Mapping (MFV2-ONB-MAP-001)"]
    C --> C1["Auto-Fetch Swiggy RID (Toing = Same ID) & Zomato RID"]
    C --> C2["Root Assigns Mapped MarkX POC (Merchant-by-Merchant)"]
    C2 --> D["Tier 2: Post-First-Go Mandatory (POC Owned)"]
    D --> D1["All Sibling Outlets Logged with MANAGED: YES / NO"]
    D --> D2["4-Feed Day-0 Audit (3-6 mo Swiggy + Zomato Payouts & Orders)"]
    D --> D3["Legacy Ads / Discounts Audit: Continue or Revoke"]
    D --> D4["Mandatory Organic Matrix Audit (Before Any Ad Spend)"]
    D --> D5["Menu Hygiene + Manual Costing + Team-Only Photos"]
    D --> D6["In-Person Strategy Meeting & POC Mindset Intake"]
    D6 --> E["7-Gate Readiness Check Passed"]
    E --> F["Pre-Month Budget Lock (22nd-25th) + Approval_ID"]
    F --> G["Trial ROI Review (Dynamic Length, e.g. Day 25)"]
    G --> H["Stage 2 Commercial MoU (OTP e-Sign + Auto-Close Waiver)"]
    H --> I["Live Paid Tier + Active 15-Min / 2-Order Shield"]
```

---

## 2. Parallel Dual-ID Entity Hierarchy

MarkXFoods maintains its own **internal sovereign IDs** in parallel with external aggregator IDs so historical analytics, payouts, RBAC, and reporting never break even if an outlet closes, re-onboards with a new RID, or runs single-platform.

| Level | MarkXFoods Internal ID | External Aggregator Mapping | Key Attributes Stored |
| :--- | :--- | :--- | :--- |
| **Level 1** | `MX_MERCHANT_ID` | Primary Anchor RID per aggregator | Legal business name, Owner Name/Phone/Email, PAN (TDS Sec 194-O audit), optional GSTIN, consolidated bank master |
| **Level 2** | `MX_BRAND_ID` | Primary Anchor RID per brand | Concept name, logo, cuisine profile, menu architecture, customer-facing identity |
| **Level 3** | `MX_OUTLET_ID` | `1 RID per (Brand × Physical Outlet × Aggregator)` | Physical kitchen address, **declared 2-shift operating hours & working days**, `MANAGED (YES/NO)` flag, outlet status (`ACTIVE/PAUSED/CLOSED`) |
| **Child Sub-Config** | Attached to `swiggy_res_id` | **`Toing RID === Swiggy RID` (Always)** | `toing_status`, `toing_commission_pct` (never stored as a separate outlet row or separate ID) |

* **Future Aggregators:** `Ownly`, `Magicpin`, `DotPe`, `Flipkart`, `Swiggy Dineout`, etc., plug into the exact same universal adapter mapping without changing core hierarchy.
* **`Hyperpure` Flag (Zomato):** Stored strictly as a platform flag (`HYPERPURE: YES/NO`) inside Zomato payout tracking — never treated as a separate platform.

---

## 3. 3-Tier Onboarding Structure (Zero-Friction Kickoff)

| Tier | Goal | Mandatory Items | Owner |
| :--- | :--- | :--- | :--- |
| **Tier 1: Mandatory First-Go** | Start trial/audit immediately without stalling on paperwork | Business/Owner details, PAN (GSTIN optional), Brand/Outlet address, **Declared Working Hours (supports 2-shift) & Working Days**, Brand POC Name + Phone (*"Same as Owner"* toggle), **Stage 1 Trial MoU OTP e-Sign**, Circuit Breaker preference (`ITEM_LEVEL` vs `OUTLET_LEVEL`), encrypted Swiggy/Zomato logins, auto-fetched RIDs + Master Manager Mapping, and `Root` assigns Mapped MarkX `POC`. | Partner + `Root` (Super Admin) |
| **Tier 2: Overall Mandatory (Post-First-Go)** | Complete full audit & readiness before spending ad money | Log **all** sibling brands/outlets (`MANAGED: YES` vs `MANAGED: NO`), Outlet Manager contact, `Swiggy POC` & `Zomato POC` (`Name/Phone/Email`), POS/Middleware details (skip cleanly if `NIL`), **4-Feed Day-0 Audit**, **Organic Matrix Audit**, Menu Hygiene + Manual Costing, **active Flash Sales check**, In-Person Strategy Meeting, and **7-Gate Readiness Tracker**. | Mapped MarkX `POC` |
| **Tier 3: Optional / Non-Mandatory** | Enrich context over time without blocking go-live | Versioned aggregator MoUs (active + historical archive), Brand POC Email, POS/Middleware POC, public links (Google Maps, etc.), secondary `Page Hygiene` assignee slot. | Partner / `POC` |

---

## 4. 2-Stage Dynamic MoU & OTP e-Sign Gate

No live credentials, monitoring, or auto-close actions activate until the corresponding MoU stage is signed. All commercial terms (trial length, lock-in period, fees) are **100% dynamic per partner** — never hardcoded.

| Stage | When Signed | Clauses Included | Auto-Close Status |
| :--- | :--- | :--- | :--- |
| **Stage 1: Trial MoU** | *Before* free trial & credential access | Read-only Swiggy/Zomato/POS authorization, dynamic trial window, confidentiality & DPDP Act 2023 compliance, data isolation | **Dry-Run Only** (no live auto-kill) |
| **Stage 2: Commercial / Paid MoU** | *Before* paid tier upgrade | Selected tier (`Base` / `Pro` / `Ultimate`), fees in `<Total> rs (<Base>+<Tax>)` with 18% GST, dynamic lock-in & payment terms, **express 15-min / 2-order Auto-Close & Pause Authorization + Liability Waiver** | **Armed & Live** (per outlet × per platform toggle) |

* **Dynamic Clause Assembly:** Automatically builds clauses based on partner profile (`POS-integrated` vs `No-POS`, `Single Outlet` vs `Multi-Outlet` vs `Agency`).
* **Pluggable OTP e-Sign Adapter:** MVP uses **Email OTP** sent from a `no-reply` address; designed behind a modular adapter so **Phone OTP** and **WhatsApp OTP** plug in later without rework.
* **Signed Archive & Delete Guard:** Scanned/e-signed PDFs archived outside the codebase; neither Partner nor POC can delete records/files independently — every delete requires **Founder (`Root`) approval**.

---

## 5. Security, Access & Dual-Credential Workflow

1. **3-Way Vaulted Credential Access:** Restaurant saves portal/POS logins **once** → encrypted at rest inside the external Security Vault → accessible on demand strictly by:
   - `Root` (Founder)
   - `Admin` (Restaurant Owner — own account only)
   - `Mapped MarkX POC` (assigned merchants only — auto-revoked on unmap)
2. **Master Manager Account Mapping (`MFV2-ONB-MAP-001`):** On first login, MarkXFoods maps its own role-scoped Master Manager Account onto every Swiggy & Zomato RID (resilient to owner password resets and avoids repeated OTP bottlenecks).
3. **Two-Way Profile Updates (With Team-Only Photo Lock):** Both Partner `Admin` and Mapped `POC` can update operational/contact details, **except live menu photo uploads**, which stay strictly **MarkX-team-only** to protect visual quality and prevent unformatted/stock-photo rejections.

---

## 6. Post-Onboarding Audit, Organic Gate & 7-Gate Readiness

### A. 4-Feed Day-0 Historical Forensic Audit (3–6 Month Dynamic Window)
1. **Swiggy Payouts** (actual settlement truth — auto-flags `TOING: LIVE / PAUSED / NO`)
2. **Zomato Payouts** (actual settlement truth — auto-flags `HYPERPURE: YES / NO`)
3. **Swiggy Orders** (continuous order-level discount & coupon audit)
4. **Zomato Orders** (continuous order-level discount & coupon audit)
* **Output:** Every active legacy ad campaign, discount, and contract is explicitly marked **`Continue`** or **`Discontinue / Revoke`** before optimization begins.

### B. Mandatory Organic Matrix Audit (Before Any Ad Spend)
POC verifies both aggregators on: **Cuisines**, **Cost for Two**, **Packaging Charges**, **Menu / Photo / Description Scores**, **Original Photoshoot status** (`ORIGINAL_PROVIDED` vs `AGENCY_PENDING` — blocks stock photos), **New-Outlet First 15–20 Ratings milestone**, and **`Items on Hold` / `Images on Hold`**.

### C. Mandatory In-Person Strategy Meeting & POC Profiling
* **Primary Mindset:** `PAYOUT_CENTRIC` (protecting target net bank payout, e.g. 50–55%) vs `GROWTH_CENTRIC` (maximizing GMV/sales).
* **Roadmap Captured:** 3-Month Action Plan, 6-Month Roadmap, expansion plans, seasonal focus.

### D. 7-Gate Readiness Tracker
`1. Docs & MoU` → `2. Listing & RIDs` → `3. Zomato/Swiggy Organic Hygiene` → `4. Menu & Costing` → `5. Reviews & Complaints Setup` → `6. Ads & Discounts Audit` → `7. Active Flash Sales Check` + POC Remarks.

---

## 7. Open Review Questions for Raj & Harsh
1. Are there any mandatory **Swiggy** or **Zomato** portal fields we should fetch automatically during First Login?
2. Should the **7-Gate Readiness Tracker** include any hard blocker before a POC can propose Month-1 ad spend?
3. Any edge cases for **multi-brand cloud kitchens** sharing one physical address and one POS terminal?
4. Feedback on **Stage 1 Email-OTP e-Sign** vs Aadhaar eSign for the Stage 2 Auto-Close Liability Waiver?
