📊 BK - Data & AI for All | Financial Statement Dashboard
🧾 Project Overview
This project is a Power BI Financial Dashboard built to analyze and monitor a company's financial performance. It transforms raw monthly transaction data into a comprehensive Profit & Loss (P&L) statement, comparing Actual vs Budget across all financial dimensions.

📁 Data Sources
FileDescription1-1-2020.xlsx to 12-1-2020.xlsxMonthly transaction data for year 2020CompanyBudget.xlsxAnnual budget targets by categoryTransactionMapping.xlsxMapping table for account classificationFinal Report v1.pbixPower BI report file

🗂️ Data Model
The data model follows a Star Schema architecture:
TransactionMapping (Dimension)
        │
        ▼
Monthly Files 1→12 (Fact Table) ◄──── CompanyBudget (Budget Table)

Fact Table — Monthly transactions with actual amounts per account
Budget Table — Budget targets per P&L category
Mapping Table — Links transaction accounts to P&L descriptions (Distributor, Export, WholeSale, COGS, OPEX, etc.)


📐 DAX Measures Used
Revenue
daxGross Revenue = CALCULATE(SUM(Transactions[Amount]), Mapping[Category] = "Gross Revenue")

Net Revenue = [Gross Revenue] + [Net Invoice Revenue]

Net Invoice Revenue = CALCULATE(SUM(Transactions[Amount]), Mapping[Category] = "Net Invoice Revenue")
Profitability
daxGross Profit = [Net Revenue] + [COGS]

EBITDA = [Gross Profit] + [Operating Expenses]

EBIT = [EBITDA] + [Depreciation]

EBT = [EBIT] + [Interest]

Net Profit Loss = [EBT] + [Tax]
Budget Variance
daxActual vs Budget = [Actual] - [Budget]

Actual vs Budget % = DIVIDE([Actual vs Budget], ABS([Budget]), 0)
Budget
daxBudget = CALCULATE(SUM(Budget[Amount]), USERELATIONSHIP(...))

📊 Dashboard Features
SectionDescriptionGross RevenueBreakdown by Distributor, Export, WholeSaleNet Invoice RevenueDiscounts, Returns, AdjustmentsNet RevenueRevenue after deductionsCOGSCost of Goods SoldGross ProfitNet Revenue minus COGSOperating ExpensesTravel, Admin, Labour, Marketing, etc.EBITDAEarnings before interest, tax, depreciationEBIT / EBTOperating and pre-tax earningsNet Profit/LossFinal bottom line

🎯 Key Insights from the Dashboard

✅ Gross Revenue exceeded budget by +14.78% ($4.26M)
✅ Net Profit outperformed budget by +28.89% ($4.08M)
✅ EBITDA above budget by +22.07%
⚠️ Tax variance of -6.47% above budget
⚠️ Indirect Labour over budget by -6.73%


🛠️ Tools & Technologies

Power BI Desktop — Dashboard & visualization
DAX — Measures and calculations
Power Query (M) — Data transformation & modeling
Excel (.xlsx) — Source data files


👤 Author
BK - Data & AI for All

Democratizing Business Intelligence for Everyone.
