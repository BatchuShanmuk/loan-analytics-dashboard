# Loan Approval Analytics Dashboard

An interactive Power BI dashboard analyzing loan application outcomes across applicant demographics and property segments to uncover key approval patterns and support lending decisions.

## Dashboard Preview
![Loan Approval Analytics Dashboard](Loan_Analytics_Dashboard_Batchu_Shanmuk.png)

## Key Metrics (Overall)
- **Total Loans:** 614
- **Approval Rate:** 68.73%
- **Approved Loans:** 422 (68.73%)
- **Rejected Loans:** 192 (31.27%)

## Dashboard Features
- **KPI Summary Cards:** High-level snapshot of total applications, approval rate, approved loans, and rejected loans.
- **Loan Status Distribution (Pie Chart):** Quick comparison of approved (`Y`) vs. rejected (`N`) loans.
- **Category Breakdowns (Clustered Column Charts):**
  - Loan Approval by **Education** (Graduate vs. Not Graduate)
  - Loan Approval by **Gender** (Male vs. Female, plus blank/unspecified entries)
  - Loan Approval by **Property Area** (Semiurban, Urban, and Rural)
- **Interactive Filters:** Slicers on the right panel for **Gender**, **Education**, and **Property Area** to dynamically cross-filter all visuals.

## Key Insights
- **Education:** Graduates represent the largest share of applications and show a substantially higher volume of approved loans compared to non-graduates.
- **Property Area:** **Semiurban** properties record the highest number of approved loans, followed by **Urban** and **Rural** areas.
- **Gender:** Male applicants make up the majority of loan applications in the dataset, with a small number of blank/missing gender records visible—highlighting a data-cleaning opportunity for future iterations.
