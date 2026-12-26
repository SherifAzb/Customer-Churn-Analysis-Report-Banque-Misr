# Customer Churn Analysis, Banque Misr Retail Banking

A churn analysis of 10,000 retail banking customers: how many leave, which groups leave most, and what the bank can do about it. Delivered as a five page written report and a four page Power BI dashboard.

## Files

| File | What it is |
| --- | --- |
| `Bank_Misr/Customer Churn Analysis Report Banque Misr.pdf` | The report, five pages (April 2026) |
| `Bank_Misr/Customer Churn Analysis Report Banque Misr.docx` | The same report as an editable Word file |
| `Bank_Misr/bank_misr.pbix` | Power BI dashboard, four pages: Home, Executive Overview, Customer Demographics, Risk & Satisfaction Analysis |
| `Bank_Misr/Customer-Churn-Records.csv` | The customer table, 10,000 rows |
| `Bank_Misr/images/` | Bank logo, card and payment icons, and images used in the report |
| `Bank_Misr/desktop.ini` | Windows folder metadata, not part of the analysis |

## The data

One row per customer with these columns: RowNumber, CustomerId, Surname, CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary, Exited, Complain, Satisfaction Score, Card Type, Point Earned. `Geography` takes France, Germany and Spain. `Exited` is the churn flag.

## What the report finds

A churn rate of 20.4%, with total balances above 764 million. The strongest signal is complaints: 99% of customers who left had filed one. Customers aged 45 to 60 churn most. Germany has the highest churn rate of the three countries. Women churn at about 25% against about 16% for men. Customers holding a single product leave more than customers with several. Average satisfaction is about 3 out of 5, and the report flags Diamond and Platinum cardholders as churning in a pattern that needs review.

## What the report recommends

Priority response for anyone filing a complaint, retention offers aimed at the 45 to 60 group and at German customers, cross selling to single product customers, and a review of Diamond card benefits.

## How to open it

Power BI Desktop for the `.pbix`, any PDF reader for the report, and Excel or pandas for the CSV.
