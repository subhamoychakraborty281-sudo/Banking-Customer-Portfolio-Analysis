# Banking Customer Portfolio Analysis

## 1. Project Overview

The Banking Customer Portfolio Analysis project focuses on analyzing customer portfolios, deposits, Fixed Deposits (FD), and loan performance using data analytics tools.

The project uses a synthetic banking dataset containing 2,500 customer records across multiple branches and customer segments. It aims to understand customer distribution, deposit patterns, loan exposure, outstanding balances, and credit risk indicators.

The analysis also explores potential cross-selling opportunities and preliminary loan prospect screening among existing customers.

## 2. Project Objectives

- Analyze customer distribution across branches, age groups, and customer segments.
- Evaluate account balances and Fixed Deposit (FD) holdings.
- Analyze loan portfolios across different loan types and branches.
- Identify overdue and Non-Performing Asset (NPA) patterns.
- Examine customer deposit contribution and portfolio concentration.
- Identify potential cross-selling opportunities among customers without existing loans.
- Perform preliminary loan prospect screening using clearly labelled simulated credit scores.
- Develop actionable business insights and recommendations to support banking portfolio management.

## 3. Dataset Overview

- **Dataset Type:** Synthetic Banking Customer Data
- **Total Records:** 2,500 Customers
- **Total Columns:** 15
- **Coverage:** Multiple branches and customer segments

**Note:** The dataset is synthetic and does not represent actual customer records or any specific bank.

## 4. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Initial data inspection and cleaning |
| MySQL | Data storage, querying, and analysis |
| Python | Data analysis and exploratory data analysis (EDA) |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations and simulated credit score generation |
| Power BI | Interactive dashboard development |

## 5. Project Workflow

1. **Data Collection:** Loaded the synthetic banking customer dataset.
2. **Data Cleaning:** Checked duplicate records, missing values, and data consistency using Excel.
3. **Database Management:** Created a MySQL database and imported the cleaned dataset.
4. **SQL Analysis:** Performed customer portfolio, deposit, FD, loan, branch, and NPA analysis.
5. **Python Analysis:** Conducted exploratory data analysis and preliminary loan prospect screening.
6. **Data Visualization:** Developed interactive Power BI dashboards to present key business metrics and findings.
7. **Business Insights:** Derived actionable insights and recommendations based on the analytical results.

## 6. Key Analytical Findings

### 6.1 Customer Portfolio Analysis

- Total Customers: 2,500
- Mass Segment: 1,298 (51.92%)
- Mid Value Segment: 830 (33.20%)
- High Value Segment: 372 (14.88%)
- Savings accounts represent 67.64% of the customer portfolio.

### 6.2 Deposit and Fixed Deposit Analysis

- Total Account Balance: ₹147.21 Crore
- Total Fixed Deposit (FD): ₹56.69 Crore
- High Value customers contribute approximately 57.1% of the total account balance.
- High Value customers hold approximately ₹32.11 Crore in Fixed Deposits.

### 6.3 Loan Portfolio Analysis

- Total Loan Customers: 1,061
- Total Loan Amount: ₹79.20 Crore
- Total Outstanding Loan: ₹45.21 Crore
- Home Loans represent the largest loan category by customer count, with 375 customers.

### 6.4 Credit Risk and NPA Analysis

- NPA Customers: 17
- Overdue Customers: 78
- Total NPA Outstanding: ₹69.07 Lakh
- Business Loans have the highest NPA rate at 3.16%.
- Salt Lake branch has the highest branch-wise NPA rate at 2.60%.

### 6.5 Loan Prospect Screening

- No Loan Customers: 1,439
- Initial Screening Pool: 730 customers
- All 730 customers have a simulated credit score of 700 or above.
- 427 customers in this screening pool hold Fixed Deposits.

**Important:** The credit scores are simulated for analytical demonstration and do not represent actual CIBIL scores or confirmed loan eligibility.

## 7. Power BI Dashboard Overview

Three interactive Power BI dashboards were developed to provide a comprehensive view of the banking customer portfolio.

### Dashboard 1: Customer Portfolio Overview

**Objective:** To analyze the overall customer base and understand customer distribution across different dimensions.

**Key Metrics and Visualizations:**
- Total Customer Count
- Total Account Balance
- Total FD Amount
- Total Loan Amount
- Total Outstanding Loan
- Customer Segment Distribution
- Branch-wise Customer Distribution
- Account Type Distribution
- Loan Status Distribution
- Gender and Age Group Analysis
- Customer Segment-wise Account Balance

**Interactive Filters:**
- Branch Name
- Customer Segment

### Dashboard 2: Deposit & FD Analysis

**Objective:** To evaluate customer deposit behaviour and Fixed Deposit contribution across different customer segments.

**Key Areas of Analysis:**
- Customer Segment-wise Account Balance and FD
- Account Type-wise Deposit Analysis
- Age Group-wise Deposit Analysis
- FD Holding Patterns
- Branch-wise Deposit Performance
- Customer Deposit Contribution

### Dashboard 3: Loan Portfolio Analysis

**Objective:** To analyze loan distribution, outstanding exposure, and credit risk indicators across branches and loan categories.

**Key Metrics and Visualizations:**
- Total Loan Customers
- Total Loan Amount
- Total Outstanding Loan
- NPA Customer Count
- Overdue Customer Count
- Loan Status Distribution
- Loan Type Distribution
- Branch-wise Loan Outstanding
- Customer Segment-wise Loan Outstanding
- Loan Amount vs Outstanding Loan
- Branch-wise NPA Outstanding

**Interactive Filters:**
- Branch Name
- Loan Type
- Customer Segment

### Dashboard Design

The dashboards use coordinated colour themes to maintain visual consistency and improve readability:

- Customer Portfolio Overview: Navy Blue and White
- Deposit & FD Analysis: Teal and White
- Loan Portfolio Analysis: Navy Blue and Orange

## 8. Business Insights & Recommendations

### 8.1 High Value Customer Contribution

**Insight:**

High Value customers represent only 14.88% of the total customer base but contribute approximately 57.1% of the total account balance.

**Business Recommendation:**

Focus on acquiring and retaining High Value customers through personalized banking services, relationship management, and customer retention strategies. Identify quality customer prospects with strong financial profiles and long-term growth potential.

### 8.2 Loan Type-wise NPA Risk Analysis

**Insight:**

Business Loans have the highest NPA rate at 3.16%, followed by Home Loans at 1.60%, Personal Loans at 1.52%, and Auto Loans at 0.51%.

**Business Recommendation:**

Strengthen credit monitoring and repayment follow-ups for Business Loan customers. Review risk assessment practices and identify early warning indicators to reduce potential defaults.

### 8.3 Branch-wise NPA Analysis

**Insight:**

Salt Lake branch has the highest NPA rate at 2.60%, followed by Howrah at 2.46%.

**Business Recommendation:**

Prioritize loan portfolio monitoring and early collection follow-ups in branches with higher NPA rates. Implement branch-level performance tracking to identify potential repayment risks at an early stage.

### 8.4 Branch-wise Loan Cross-Selling Opportunities

**Insight:**

Out of 2,500 customers, 1,439 (57.56%) have no existing loans. Barasat has the highest proportion of customers without loans at 61.73%.

**Business Recommendation:**

Explore cross-selling opportunities among existing customers without loans. Conduct customer needs assessments and evaluate actual creditworthiness before recommending suitable loan products.

### 8.5 Loan Type-wise Outstanding Analysis

**Insight:**

Personal Loans have the highest outstanding-to-loan amount ratio at 59.97%, followed by Business Loans at 57.68%.

**Business Recommendation:**

Monitor outstanding loan trends across different loan categories, with particular attention to Personal Loans. Strengthen repayment tracking and analyze repayment performance to support effective portfolio management.

### 8.6 Customer Segment-wise Deposit and FD Analysis

**Insight:**

High Value customers contribute approximately 57.1% of total account balance and hold approximately ₹32.11 Crore in Fixed Deposits.

**Business Recommendation:**

Focus on acquiring and retaining quality High Value customers with strong financial relationships and long-term growth potential. Strengthen existing customer relationships through personalized FD offerings while exploring deposit growth opportunities among Mass and Mid Value customers.

### 8.7 Low Balance Customers with Loan Exposure

**Insight:**

A total of 159 customers with account balances below ₹50,000 have outstanding loans. Their combined outstanding loan exposure is approximately ₹1.78 Crore.

**Business Recommendation:**

Avoid evaluating customer potential or credit risk solely based on account balance. Conduct direct customer interactions to understand their existing loan obligations with other financial institutions, repayment commitments, and financial needs. Assess repayment capacity before recommending additional credit products.

### 8.8 Potential Loan Prospect Screening

**Insight:**

Out of 1,439 customers without existing loans, 730 customers have a simulated credit score of 700 or above and form an initial screening pool.

**Business Recommendation:**

Develop a structured loan prospect screening process through customer engagement and comprehensive financial assessment. Evaluate actual credit bureau scores, income stability, existing liabilities, repayment capacity, and genuine loan requirements before recommending suitable loan products.

## 9. Project Limitations

The project is based on synthetic banking customer data. The following limitations should be considered:

- The dataset does not contain actual customer income or employment information.
- Actual credit bureau scores are unavailable.
- Monthly expenses and existing EMI obligations are not included.
- Customer-specific loan requirements are unavailable.
- Simulated credit scores are used only for preliminary analytical screening.
- The identified prospect pool does not represent confirmed loan eligibility.

## 10. Future Scope

The project can be further enhanced by:

- Integrating actual credit bureau data where legally authorized.
- Incorporating customer income, employment, and repayment capacity indicators.
- Developing advanced customer segmentation models.
- Building predictive models for loan default risk assessment.
- Improving loan prospect identification using customer needs and financial profiles.
- Automating dashboard refresh and portfolio monitoring.
- Developing branch-level performance monitoring and early warning indicators.

## 11. Conclusion

The Banking Customer Portfolio Analysis project demonstrates an end-to-end data analytics approach to understanding customer portfolios, deposit behaviour, loan performance, and credit risk indicators.

By using Microsoft Excel, MySQL, Python, and Power BI, the project transforms synthetic banking data into meaningful analytical findings and interactive dashboards.

The analysis highlights customer segment contributions, deposit and FD patterns, loan outstanding exposure, branch-level NPA trends, and preliminary loan prospect screening opportunities.

The project also demonstrates the importance of combining data-driven insights with banking business understanding to support customer relationship management, portfolio monitoring, collection strategies, and informed business decisions.

Overall, this project strengthened practical skills in data cleaning, SQL querying, exploratory data analysis, data visualization, and business insight generation.

## 12. Repository Structure

```text
Banking-Customer-Portfolio-Analysis/
│
├── Dataset/
│   ├── Banking_Customer_Portfolio.csv
│   └── Banking_Customer_Portfolio_clean.csv
│
├── SQL/
│   └── Banking_Portfolio_Analysis.sql
│
├── Python/
│   └── Banking_Customer_Portfolio_Analysis.ipynb
│
├── PowerBI/
│   └── Banking_Customer_Portfolio_Analysis.pbix
│
├── README.md
│
└── .gitignore

### Repository Structure

- **Dataset/**
  - `Banking_Customer_Portfolio_clean.csv` – Cleaned synthetic banking customer dataset.
- **SQL/**
  - `Banking_project_queries.sql` – SQL queries used for database analysis.
- **Python/**
  - `Python Notebook.ipynb` – Exploratory data analysis and preliminary prospect screening.
- **PowerBI/**
  - `Power BI Dashboard.pbix` – Three interactive banking portfolio dashboards.
- **README.md** – Project overview, methodology, findings, and recommendations.
- **.gitignore** – Specifies files that should not be tracked by Git.

---

*This project is developed for learning, analytical demonstration, and portfolio purposes using synthetic data. It does not represent the operations or customer information of any actual bank.*


