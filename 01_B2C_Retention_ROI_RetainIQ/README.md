# RetainIQ — Customer Churn & Retention ROI Strategy (BA Case Study)

**Role:** Business Analyst | **Domain:** B2C Telecom Subscription | **Tools:** Power BI, SQL/Python (Scoring Engine), draw.io

---

## 1. Executive Summary & Business Context
A subscription-based telecom provider is experiencing an unsustainable **26.5% monthly customer churn rate**, resulting in recurring revenue erosion and high customer acquisition replacement costs. 

Currently, the retention operations team operates **reactively**—waiting until a customer initiates a cancellation call and offering a **flat 20% discount** across the board. This approach creates two major financial leaks:
1. **Margin Erosion:** Offering discounts to low-CLV (Customer Lifetime Value) users who yield negative net margin.
2. **Unresolved Root Causes:** High-value subscribers leaving due to service/support friction churn anyway because price cuts do not fix their core issue.

**Objective:** Design a proactive, ROI-driven retention framework that identifies high-risk subscribers early, diagnoses their specific churn drivers, and maps cost-controlled retention offers to maximize net revenue saved.

---

## 2. Stakeholder Analysis

| Stakeholder | Core Concern | What RetainIQ Delivers |
| :--- | :--- | :--- |
| **VP / Head of Retention** | Reducing monthly churn without inflating campaign budgets | Prioritized high-risk customer list ranked by Net ROI |
| **Finance & Pricing Team** | Protecting gross margins from blanket discounting | Margin guardrails excluding unprofitable accounts + What-If ROI simulator |
| **Retention Call Agents** | Spending ~15 mins per call diagnosing customer complaints | Pre-populated top churn reason (SHAP driver) & pre-approved offer per customer |

---

## 3. Process Re-engineering (*As-Is* vs. *To-Be*)

![As-Is vs To-Be Workflow](./docs/As_Is_vs_To_Be_Flow.png)

### *As-Is* Process Bottlenecks (Current State)
* **Zero Early Warning:** Customer risk is only discovered when they call to disconnect.
* **High Handle Time:** Agents manually review billing and ticket history on live calls (~15 mins average triage).
* **One-Size-Fits-All Offers:** Flat ~20% discounts erode margins regardless of customer profitability or churn reason.

### *To-Be* Process Transformation (Proposed State)
* **Proactive Daily Scoring:** Active customers are scored (0.8445 ROC-AUC) and segmented into *High (>0.70)*, *Medium (0.40–0.70)*, and *Low (<0.40)* risk tiers.
* **Driver-to-Offer Mapping:** Instead of generic cash discounts, interventions match the root cause (e.g., *No Tech Support* $\rightarrow$ Free 3-month support add-on; *Month-to-Month Contract* $\rightarrow$ 1-year contract upgrade incentive).
* **Pre-Campaign ROI Simulation:** Managers test discount caps and budget limits in Power BI before releasing daily lists to CRM.

---

## 4. Analytical Approach & Business Guardrails
1. **Leakage-Free Risk Scoring:** Excluded post-churn and billing-end artifacts during validation so the model reflects real-world pre-cancellation signals.
2. **Explainable Root-Cause Attribution (SHAP):** Extracted individual-level churn drivers so business teams can audit *why* a segment is flagged rather than trusting a black-box score.
3. **Margin Protection Rule:** Customers whose 6-month projected gross margin is lower than the retention offer cost are automatically filtered out from monetary discounts.

![SHAP Churn Drivers](./visuals/shap_churn_drivers.png)

---

## 5. Key Findings & Financial Impact

![Power BI Decision Dashboard](./visuals/powerbi_dashboard.png)

* **Contract Type is the #1 Structural Driver:** Month-to-month subscribers account for **>75% of total churn**. Migrating even 20% of high-risk fiber users to annual contracts stabilizes long-term recurring revenue.
* **Service Add-Ons Reduce Churn Friction:** Customers without *Online Security* or *Tech Support* churn at nearly double the rate of bundled users—making non-cash service add-ons a high-margin retention lever.
* **Targeted vs. Blanket ROI:** Filtering out low-margin accounts and capping discounts via the Power BI simulator reduces wasted retention spend by **~18%** while maintaining a **>2.5x net ROI** (saved revenue vs. offer cost).

![ROI Offer Breakdown](./visuals/roi_offer_breakdown.png)

---

## 6. Actionable Business Recommendations
1. **Replace Flat 20% Discounts with Tiered Offer Playbooks:** Deploy non-monetary add-ons (free tech support/security trial) for service-driven churners and reserve 10–15% bill credits strictly for high-CLV contract renewals.
2. **Launch a "First-90-Day" Onboarding Check-In:** Since churn spikes heavily in the first 6 months of tenure, trigger automated proactive check-ins at Day 30 and Day 60.
3. **Adopt Weekly What-If Budget Governance:** Require retention leads to simulate campaign ROI in Power BI before approving monthly discount budgets.

---

## 7. Limitations, Assumptions & Risks
* **Assumed Offer Acceptance Rates:** ROI projections rely on historical/estimated conversion benchmarks (e.g., 30–40% save rate upon contact); actual field acceptance must be validated via a **4-week A/B holdout test** (80% targeted vs. 20% control group).
* **Missing External Competitor Data:** The dataset captures internal billing and usage behavior but lacks competitor pricing/promotional triggers in local circles, which may cause sudden unexplained churn spikes.
* **No Real-Time Call Sentiment:** Unstructured call-center transcripts and recent network outage logs are not yet integrated into the daily batch score.
* **Discount Conditioning Risk:** Repeatedly targeting price-sensitive users with bill credits may train customers to threaten cancellation for discounts—mitigated by capping monetary offers to once per 12 months.

---

## 8. Supporting Artifacts
* 📄 **[Business Requirement Document (BRD)](./docs/BRD_RetainIQ.pdf)** — Formal KPIs, functional requirements (FR-01 to FR-04), scope, and business rules.
* 🔗 **[Technical ML & SHAP Codebase](https://github.com/Manasvii577)** — Separate Data Analytics repository containing Python modeling, SHAP explainability, and .pbix source files.
