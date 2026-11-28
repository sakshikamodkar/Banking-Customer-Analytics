# Banking Customer Analytics & Financial Insights

## Project Overview

This project focuses on analyzing banking customer data to identify meaningful business insights related to customer demographics, financial activities, loyalty classifications, income distribution, and risk profiles.

The project combines **Python, SQL, Power BI, and DAX** to perform exploratory data analysis, financial analysis, customer segmentation, and business intelligence reporting.

The objective is to transform raw banking data into actionable insights that can support data-driven business decisions.

## Objectives

- Analyze customer demographics and banking relationships.
- Understand customer income and financial behavior.
- Examine loan and deposit distributions.
- Segment customers based on income levels.
- Analyze customer loyalty classifications.
- Identify customers belonging to higher risk categories.
- Explore relationships between financial variables.
- Develop business intelligence measures using DAX.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and visualization |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| MySQL | Database management and data retrieval |
| SQL | Data querying and analysis |
| Power BI | Interactive business intelligence reporting |
| DAX | Measures and calculated columns |

## Dataset Description

The dataset contains 3,000 customer records and 25 columns.

Major data categories include:

**Customer Information**
- Client ID
- Age
- Nationality
- Occupation
- Gender ID

**Banking Information**
- Joined Bank
- Banking Contact
- Fee Structure
- Loyalty Classification

**Financial Information**
- Estimated Income
- Superannuation Savings
- Credit Card Balance
- Bank Loans
- Bank Deposits
- Checking Accounts
- Saving Accounts
- Foreign Currency Account
- Business Lending

**Risk Information**
- Risk Weighting
- Properties Owned
- Amount of Credit Cards

## Project Workflow

### 1. Data Extraction and Database Management
- Connected Python to MySQL.
- Retrieved banking customer records.
- Loaded the dataset using Pandas.

### 2. Exploratory Data Analysis (EDA)
- Examined dataset structure and statistical summaries.
- Analyzed categorical and numerical variables.
- Examined customer income distribution.
- Identified outliers using boxplots.
- Analyzed correlations between numerical variables.

### 3. Customer Segmentation
- Categorized customers into Low, Mid, and High income bands.
- Analyzed customer loyalty classifications.
- Examined customer occupation distributions.
- Compared customer characteristics across categories.

### 4. Financial Analysis
- Analyzed income versus bank deposits.
- Examined loan and deposit-related variables.
- Investigated relationships between income and risk weighting.

### 5. Power BI and DAX
Developed DAX calculations for financial and customer analysis.

**Total Loan**
```dax
Total Loan =
SUM('banking_case customer'[Bank Loans])
+ SUM('banking_case customer'[Business Lending])
+ SUM('banking_case customer'[Credit Card Balance])
```

**Total Deposit**
```dax
Total Deposit =
SUM('banking_case customer'[Bank Deposits])
+ SUM('banking_case customer'[Saving Accounts])
+ SUM('banking_case customer'[Checking Accounts])
+ SUM('banking_case customer'[Foreign Currency Account])
```

**High Risk Clients**
```dax
High Risk Clients =
CALCULATE(
    COUNTROWS('Banking'),
    'Banking'[Risk Weighting] >= 4
)
```

**Year of Joining**
```dax
Year of Joining =
YEAR('banking_case customer'[Joined Bank])
```

## Key Findings

- The dataset contains 3,000 customer records.
- Jade is the largest customer loyalty segment.
- Risk weighting levels 1 and 2 account for the majority of customer records.
- The average estimated customer income is approximately 171,305.
- Combined deposits across bank deposits, savings accounts, checking accounts, and foreign currency accounts total approximately 3.77 billion in dataset monetary units.

## Repository Structure

```text
Banking-Customer-Analytics/
│
├── Dataset/
├── Python/
├── SQL/
├── PowerBI/
├── DAX/
└── README.md
```

## How to Run the Project

1. Clone this repository.

```bash
git clone https://github.com/YOUR_USERNAME/Banking-Customer-Analytics.git
```

2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python jupyter
```

3. Set up the MySQL database using the SQL script.

4. Configure your database connection using environment variables.

5. Open the Jupyter Notebook.

```bash
jupyter notebook
```

6. Execute the notebook cells to perform the analysis.

7. Open the `.pbix` file using Microsoft Power BI Desktop to explore the report.

## Future Improvements

- Develop advanced SQL queries for business analysis.
- Improve data cleaning and preprocessing.
- Add customer segmentation using RFM analysis.
- Perform deeper customer risk analysis.
- Develop additional DAX measures and KPIs.
- Enhance Power BI dashboards with interactive filters.
- Introduce customer retention and churn analysis.

## Author

**Sakshi Kamodkar**

Computer Engineering | Data Analytics | Business Intelligence

**Skills:** Python | SQL | Power BI | Excel | Data Visualization | DAX
