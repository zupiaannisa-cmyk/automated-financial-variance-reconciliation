# Automated Financial Statement & Budget Variance Reconciliation (Python + AI Workflow)

![Department Budget Variance](department_variance_chart.png)

## 📌 Business Problem
Finance and accounting teams frequently lose days during month-end closing manually reconciling General Ledger (GL) expense logs against departmental budgets. Manual spreadsheet processes often miss duplicate vendor invoices and delay visibility into departmental overspending (*budget variance*).

## 🛠️ Tech Stack & Architecture
* **Automated Reconciliation & Audit (Python / Pandas):** Programmatically ingests raw GL transaction logs, flags duplicate vendor invoices before posting, reconciles monthly actuals against department budgets, and categorizes variance severity.
* **Data Visualization (Matplotlib):** Generates executive-ready variance charts highlighting cost savings vs. budget overruns across business units.
* **AI-Augmented Executive Reporting (Claude Desktop + Filesystem MCP):** Integrates local CSV outputs directly into an AI workflow to generate automated monthly CFO variance memos without manual copy-pasting.

---

## 🔍 Key Audit & Financial Findings
1. **Duplicate Invoice Prevention:** The automated audit rule (`Invoice_ID + Vendor + Amount`) successfully isolated **3 duplicate invoice postings** prior to financial close, preventing erroneous cash outflow.
2. **Departmental Variance Drivers:**
   * **Marketing & IT Infrastructure** experienced critical over-budget variances (`>10%`) during Q3/Q4 campaigns and mid-year infrastructure scaling.
   * **Operations, HR, and Finance** maintained disciplined cost control, finishing under annual budget targets.
3. **Actionable Finance Recommendation:** Enforce pre-approval purchase order (PO) gates for Marketing and IT expenditures exceeding 105% of monthly run-rate, and implement automated duplicate-invoice checks prior to Accounts Payable (AP) batch disbursement.

---

## 🤖 AI Workflow Integration (Claude Desktop / MCP Prompt)
To accelerate month-end executive reporting, the reconciled output files (`financial_variance_reconciled.csv` and `audit_duplicate_invoices.csv`) are connected via **Claude Desktop Filesystem MCP** using the following structured prompt:

> **Prompt Template:**
> *"Read `financial_variance_reconciled.csv` and `audit_duplicate_invoices.csv` from the project directory. Act as a Senior FP&A Analyst and draft a concise Monthly CFO Variance Memo. Highlight: (1) total duplicate invoice exposure caught during audit, (2) the top 2 departments driving unfavorable budget variance with exact dollar and percentage figures, and (3) three immediate cost-control actions for next month."*

---

## 📂 Repository Structure
* `financial_variance_reconciliation.ipynb` — End-to-end Python script for GL simulation, duplicate audit, variance calculation, and visualization.
* `financial_variance_reconciled.csv` — Clean monthly reconciled Budget vs. Actual dataset.
* `audit_duplicate_invoices.csv` — Isolated exception report of duplicate vendor invoices.
* `department_variance_chart.png` — Visual breakdown of annual net budget variance by department.
