# Bank Loan Analysis Dashboard

A comprehensive end-to-end data analytics project analyzing 39,000+ bank loan applications to monitor portfolio health, identify risk patterns, and support data-driven lending decisions.

## Project Overview

This project analyzes a bank's loan portfolio to distinguish between good and bad loans, track key performance indicators, and provide actionable recommendations for risk management. The analysis covers loan applications, funded amounts, repayment behavior, borrower demographics, and loan purpose — presented through a 3-page interactive Power BI dashboard.

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| SQL | Data extraction, cleaning, and KPI calculation |
| Python | Exploratory data analysis and trend analysis |
| Excel | Data validation and preprocessing |
| Power BI | Interactive dashboard (Summary, Overview, Details) |

## Dashboard Pages

### 1. Summary
High-level KPIs and good vs. bad loan breakdown.

### 2. Overview
Trend analysis across month, state, employment length, loan purpose, term, and home ownership.

### 3. Details
Granular loan-level data with grade, subgrade, interest rate, installment, and amount received.

## Key Metrics

| Metric | Value |
|--------|-------|
| Total Loan Applications | 39,000+ |
| Total Funded Amount | $436M |
| Total Amount Received | $473M |
| Average Interest Rate | 12% |
| Average DTI | 13.3% |
| Good Loan Percentage | 86.18% |
| Bad Loan Percentage | 13.82% |

## Key Findings

- **86.18% of loans** were classified as Good Loans (Fully Paid or Current), recovering $435.79M
- **13.82% of loans** were charged off — $65.53M funded but only $37.28M recovered (~$28M unrecovered)
- Loan applications grew consistently from 2.3K in January to 4.3K in December (MoM growth: 6.9%)
- **California** led all states with 6.9K applications, followed by New York (3.7K), Florida (2.8K), and Texas (2.7K)
- **Debt consolidation** was the most common loan purpose with 8.5K applications
- **74.78%** of borrowers opted for 36-month terms over 60-month terms
- Borrowers with **10+ years of employment** had the highest application volume (3.9K) and lowest default risk
- Grade F and G borrowers carried interest rates of 20–22%+ and showed higher charge-off rates

## Loan Status Breakdown

| Loan Status | Applications | Funded Amount | Amount Received | Avg Interest Rate | Avg DTI |
|-------------|-------------|---------------|-----------------|-------------------|---------|
| Fully Paid | 32,145 | $351.36M | $411.59M | 11.64% | 13.17% |
| Charged Off | 5,333 | $65.53M | $37.28M | 13.88% | 14.00% |
| Current | 1,098 | $18.87M | $24.20M | 15.10% | 14.72% |
| **Total** | **38,576** | **$435.76M** | **$473.07M** | **12.05%** | **13.33%** |

## Recommendations

1. **Tighten credit criteria for Grade F & G borrowers** — high interest rates (20–22%+) combined with elevated DTI ratios signal increased default risk
2. **Implement an early warning system** using DTI thresholds (>14%) and loan grade classification to flag high-risk applications before approval
3. **Monitor debt consolidation loans closely** — as the highest-volume category, they represent the greatest portfolio exposure
4. **Prioritize the 10+ year employment segment** — most creditworthy borrower group; focus retention and upsell strategies here
5. **Analyze 60-month term loans further** — they carry higher interest rates and longer exposure; investigate correlation with default rates
6. **Expand targeted loan products in CA, NY, and FL** — these states account for the largest share of applications and revenue

## Project Structure

bank-loan-analysis/
│
├── data/
│   └── bank_loan_data.csv          # Raw dataset
│
├── sql/
│   └── loan_analysis_queries.sql   # All SQL queries used for KPI extraction
│
├── python/
│   └── eda_loan_analysis.ipynb     # Exploratory data analysis notebook
│
├── excel/
│   └── loan_data_validation.xlsx   # Data validation and preprocessing
│
├── powerbi/
│   └── Bank_Loan_Report.pbix       # Power BI dashboard file
│
├── screenshots/
│   ├── summary_dashboard.png
│   ├── overview_dashboard.png
│   └── details_dashboard.png
│
└── README.md

## How to Run

### SQL
1. Import `bank_loan_data.csv` into your SQL database (MySQL / PostgreSQL / MS SQL Server)
2. Run queries from `sql/loan_analysis_queries.sql`

### Python
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
2. Open and run `python/eda_loan_analysis.ipynb` in Jupyter Notebook

### Power BI
1. Open `powerbi/Bank_Loan_Report.pbix` in Power BI Desktop
2. Update the data source path to point to your local `bank_loan_data.csv`
3. Refresh the data

## Skills Demonstrated

- Data cleaning and transformation using SQL
- Exploratory data analysis using Python (Pandas, Matplotlib, Seaborn)
- KPI tracking and DAX measures in Power BI
- Financial risk analysis and portfolio monitoring
- Data storytelling and business insight generation
