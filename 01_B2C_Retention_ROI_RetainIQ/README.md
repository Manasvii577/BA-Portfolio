# RetainIQ — Customer Churn & Retention ROI Strategy (BA Case Study)

**Role:** Business Analyst | **Domain:** B2C Telecom Subscription | **Tools:** Power BI, SQL/Python (Scoring Engine), draw.io, Three.js (3D Interactive UI)

---

## 1. Executive Summary & Business Context
A subscription-based telecom business faces a **~26.5% monthly churn rate** across **7,043 customer accounts**, putting recurring subscription revenue at risk and forcing high replacement spend.

Currently, retention operations work **reactively**—waiting until a subscriber calls to cancel and applying a **flat ~20% discount** broadly. This creates two avoidable leaks:
* **Margin Erosion:** Discounting low-margin or low-tenure accounts reduces net contribution without protecting long-term profit.
* **Root-Cause Mismatch:** Customers churning due to contract structure or support gaps are not fixed by generic price cuts alone.

**BA Objective:** Define a structured, margin-safe retention operating model that ranks high-risk accounts by expected net ROI, pairs churn drivers with targeted offers, and enforces clear business rules before campaign execution.

---

## 2. Stakeholder Alignment

| Stakeholder | Primary Pain Point | BA Deliverable / Value |
| :--- | :--- | :--- |
| **Retention Leadership** | High churn with rising discount cost | Prioritized high-risk queue ranked by net retention value |
| **Finance & Pricing** | Uncontrolled discounting hurting margins | Margin guardrails + interactive What-If ROI simulator |
| **Retention Agents** | ~15-minute manual call diagnosis | Pre-populated top churn driver + approved offer playbook |

---

## 3. Process Transformation (*As-Is* vs. *To-Be*)

![As-Is vs To-Be Workflow](./docs/As_Is_vs_To_Be_Flow.png)

* ***As-Is* (Reactive & Unsegmented):** Cancellation is addressed late; agents manually check history; blanket discounts are applied without checking account profitability.
* ***To-Be* (Proactive & Rule-Governed):** Batch risk scoring (0.8445 ROC-AUC) + SHAP driver tags feed a What-If ROI model; margin rules filter out unprofitable offers; agents receive tailored options in CRM.

---

## 4. Analytical Approach, Guardrails & Edge Cases
* **Leakage-Free Scoring:** Post-churn and post-outcome signals are excluded so risk scores reflect pre-cancellation behavior.
* **Explainable Drivers (SHAP):** Surfaces top churn drivers per segment so business teams audit *why* risk is high.
* **Edge-Case Resolution Rules:**
  * *High Risk + Low 6-Month Margin:* Exclude from cash/bill discounts; route only to low-cost self-serve or standard support check-in.
  * *High Risk + High CLV + Service Friction:* Prioritize service/contract remediation before offering monetary discounts.
  * *Repeat Discount Guardrail:* Cap monetary retention offers to **once every 12 months** per account to avoid conditioning customers to threaten churn for discounts.

![SHAP Churn Drivers](./visuals/shap_churn_drivers.png)

---

## 5. Key Insights, Baseline vs. Modeled Assumptions

![Power BI Decision Dashboard](./visuals/powerbi_dashboard.png)

### Verified Dataset & Model Baselines
* **Cohort Scale:** 7,043 telecom accounts with a **~26.5% baseline churn rate**.
* **Model Discrimination:** Leakage-free RandomForest pipeline achieves **0.8445 ROC-AUC**.
* **Structural Drivers:** Month-to-month contracts and lack of support/security add-ons consistently align with higher churn risk.

### Modeled ROI Simulation Assumptions (Adjustable in Interactive Dashboard)
* **Offer Acceptance & Save Rates:** Simulated net ROI depends on assumed customer acceptance rates and discount caps (5%–25% range)—treated as **hypotheses to validate in pilot**, not guaranteed actuals.
* **Spend Efficiency:** Excluding low-margin accounts and capping discounts reduces wasted retention budget in simulation models (~18% illustrative reduction under tested parameters).

![ROI Offer Breakdown](./visuals/roi_offer_breakdown.png)

---

## 6. Acceptance Criteria (Sample BA Checks)
* **Given** a daily scored customer file, **When** a customer has high churn risk but 6-month projected margin below offer cost, **Then** the account is flagged as No Cash Discount in the outbound list.
* **Given** a retention manager adjusts the discount cap slider in the What-If simulator, **When** parameters update, **Then** projected offer cost, saved revenue, and net ROI recalculate dynamically without broken visuals.
* **Given** an account received a monetary retention discount within the last 12 months, **When** re-evaluated, **Then** a second cash discount is blocked by business rule.

---

## 7. Actionable Recommendations & Pilot Rollout Plan
1. **Replace Flat Discounts with Driver-Mapped Playbooks:** Pair service/support friction with support add-ons and reserve structured contract incentives for high-value segments.
2. **Run a 2-Week Controlled Pilot (80/20 Split):** Test on **80% targeted treatment** vs. **20% holdout control** before full rollout; measure actual save rate, net margin impact, and call handle time.
3. **Weekly Finance & Ops Governance:** Review pilot lift vs. assumed acceptance rate after Week 2 and Week 4 before scaling budget.

---

## 8. Limitations & Risks
* **Assumed Conversion Rates:** Real-world save rates may differ from simulated assumptions; pilot A/B testing is mandatory.
* **Missing External Signals:** Competitor promotions, local network outages, and live call sentiment are outside the current dataset.
* **Operational Adoption Risk:** If CRM agents bypass playbook rules and still give ad-hoc discounts, margin leakage will persist.

---

## 9. Artifacts & Live Links
* 🎮 **[Interactive 3D Dashboard](./dashboard_3d.html)** — 3D Revenue-at-Risk matrix + live What-If ROI & Margin Guardrail simulator.
* 📄 **[Business Requirement Document (BRD)](./docs/BRD_RetainIQ.pdf)**
* 📊 **[Workflow Diagram](./docs/As_Is_vs_To_Be_Flow.png)** | **[Dashboard Visual](./visuals/powerbi_dashboard.png)** | **[SHAP Visual](./visuals/shap_churn_drivers.png)** | **[ROI Visual](./visuals/roi_offer_breakdown.png)**
* 🔗 **[Master Portfolio Hub](https://github.com/Manasvii577/BA-Portfolio)**
