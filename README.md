# Bank Specialization and Profitability: An Analysis of FDIC Data

## Project Overview
This project examines the relationship between bank specialization and profitability using bank-level financial data from the Federal Deposit Insurance Corporation (FDIC).

Using Python, I analyzed whether agricultural-specialized banks differ in profitability from commercial-lending-specialized banks, controlling for bank size and asset quality.

## Data
- **Source:** Federal Deposit Insurance Corporation (FDIC)
- **Reporting date:** March 31, 2026
- **Observations:** 3,100 banks in the primary comparison sample
- **Outcome variable:** Return on Assets (ROA)

## Methodology
- Data cleaning and preparation using pandas and NumPy
- Exploratory data analysis and descriptive statistics
- OLS regression with heteroskedasticity-robust (HC3) standard errors
- Controls for bank size (log assets) and asset quality (nonperforming assets)
- Robustness checks using alternative sample restrictions and original versus winsorized ROA

## Key Finding
Agricultural specialization is associated with approximately **0.22 percentage points higher ROA** than commercial lending specialization in the primary regression.

The estimated coefficient is 0.222, with a 95% confidence interval of [0.157, 0.288]. The association is statistically significant at the 1% level and remains positive across alternative model specifications.

## Tools
Python · pandas · NumPy · Matplotlib · Seaborn · statsmodels · Jupyter Notebook

## Limitations
The analysis uses a single-quarter cross-sectional dataset. Results indicate statistical associations and should not be interpreted as causal effects.

## Data Source
Data obtained from the [FDIC BankFind Suite – Bulk Data Download](https://banks.data.fdic.gov/bankfind-suite/bulkData/bulkDataDownload).
