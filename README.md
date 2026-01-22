# LOAN-Analysis

## Table of Contents
- [Project Overview](#project-overview)
- [Analysis Tools Used](#analysis-tools-used)
- [Data Analysis](#data-analysis)
- [Recommendations](#recommendations)

## Project Overview

This Data Analsis This project seeks to gain an understanding and insights regarding the risk exposure of a company offering micro-credit services to its customers.
By analyzing various aspect of the Loan data, i seek to identify:

1. Perform descriptive analysis to summarize and explore the dataset.

2. Conduct a Portfolio at Risk (PAR) analysis illustrating trends and evolution, using PAR7, PAR15, PAR30, and PAR60, and provide actionable recommendations.

3. Using data from 15/03/2021 to 26/04/2021, forecast Gross Loan Portfolio (GLP) and PAR for 03/05/2021, then compare the forecasts with actual observed values and discuss the results.

4. Simulate a scenario in which 50% of the Gross Loan Portfolio (GLP) from the SHORT product is reallocated to the LONG product during the previous week.

<img width="1300" height="731" alt="Screenshot 2026-01-22 013609" src="https://github.com/user-attachments/assets/c53bd951-760f-49d8-8ce0-cbc9f94c2445" />

## Analysis Tools Used
- Microsoft Excel
- Power Query
- Power Pivot
- Power BI
<img width="1168" height="627" alt="Screenshot 2026-01-22 010231" src="https://github.com/user-attachments/assets/a517f736-0282-440a-a323-7db171a19509" />

## Data Analysis
Power Pivot was used for creating some measures using DAX Funcions. Some of the measures used for these analysis include:
``` Sql
GLP Long = CALCULATE([Total GLP],data_case_study[product_type]="LONG")
```
``` Sql
Total Principal = SUM(data_case_study[principal ])
```
``` Sql
Total GLP = CALCULATE([Total Principal],data_case_study[loan_status]="Late")
```
``` Sql
Total Loan = DISTINCTCOUNT(data_case_study[loan_id])
```
<img width="1176" height="770" alt="Screenshot 2026-01-22 004432" src="https://github.com/user-attachments/assets/69457786-29a9-4c54-8f8e-47080babce6d" />

## Recommendations
Based on the analysis conducted, i recommend the following:
- The existing loans within Short category should be restructured to enable customers to pay easily. Alternatively, the payment timeline may also be increased and/or place a cap on disbursement in this category.
- Monitoring repayments trends during peak disbursement months can help optimize risk management.
- The business should consider offering more loans in the Long categories.
- Leveraging on automation could prove effective for loan repayment and this can be improved by partnering with other banks.
- Introducing financial literacy programs and flexible repayment schedules in rural areas may reduce default rates.
