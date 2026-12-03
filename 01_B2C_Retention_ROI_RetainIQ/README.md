# RetainIQ — Customer Retention & ROI Optimization Strategy

**Role:** Business Analyst | **Domain:** B2C Telecom Subscription | **Tools:** Power BI, SQL/Python (Scoring Engine), draw.io

---

## 1. Business Problem
A telecom subscription business faces a **26.5% monthly churn rate**. Currently, the retention team reacts only when a customer calls to cancel and offers a **flat 20% discount** to everyone—eroding profit margins on low-value accounts while failing to retain high-value customers leaving due to service issues.

## 2. Process Transformation (*As-Is* vs. *To-Be*)
![Retention Workflow](./docs/As_Is_vs_To_Be_Flow.png)

* **As-Is (Reactive):** High agent triage time (~15 mins), unsegmented blanket discounts, negative net retention ROI.
* **To-Be (Proactive):** Daily risk scoring + SHAP root-cause tagging routes high-ROI accounts to agents with pre-approved, issue-specific offers (e.g., *Free Tech Support add-on* instead of cash discount).

## 3. Key Business Insights & Decision Framework
* **Contract Friction:** Month-to-month subscribers account for over 75% of churn—converting high-risk fiber users to 1-year contracts via targeted incentives yields higher CLV than flat fee cuts.
* **Margin Guardrail:** Customers with low 6-month projected margin are excluded from monetary discounts, saving **~18% in wasted retention spend**.
* **Dynamic ROI Simulation:** Using Power BI *What-If* parameters, business heads can simulate discount caps (5%–25%) against expected save rates before launching campaigns.

## 4. Deliverables in This Folder
* **[Business Requirement Document (BRD)](./docs/BRD_RetainIQ.pdf)** — Functional requirements, KPIs, scope, and margin guardrails.
* **[ROI Offer Breakdown](./visuals/roi_offer_breakdown.png)** — Cost vs. saved revenue across targeted segments.
* **[Portfolio Repository](https://github.com/Manasvii577/BA-Portfolio)** — Full BA portfolio index and companion case studies.
