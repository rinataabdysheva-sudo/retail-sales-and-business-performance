DAX Measures

This file contains examples of DAX calculations used in my Retail Analytics project.

1. Sales

Calculates main sales measures.

SlesQuantity = SUM(Sales[Quantity])

Sales = SUMX(sales,Sales[Price $/each]*Sales[Quantity])

Sales KZT = SUMX(Sales,Sales[Price $/each]*Sales[Quantity]*RELATED('Calendar'[KZT]))

Sales Multicurrency = IF(SELECTEDVALUE(dim_Currency[Symbol])="$",Sales[4. Sales], Sales[41. Sales KZT])

кол-во продаж накопительно = CALCULATE(Sales[2. SlesQuantity],FILTER(ALL('Calendar'),'Calendar'[Date]<=MAX('Calendar'[Date])))

СрЧек = Sales[4. Sales]/DISTINCTCOUNT(Sales[Receipt Number])


2. Cost of Goods Sold (COGS)

Calculates the total cost of sold products.

COGS = sumx(Sales,Sales[Quantity]*Sales[Cost of goods])

3. Gross Profit

Calculates profit before operating expenses.

Margin = [4. Sales]-[5.COGS]

Margin% = VAR SalesTotal = SUMX(Sales,Sales[Price $/each]*Sales[Quantity])
VAR COGS = SUMX(sales, Sales[Cost of goods]*Sales[Quantity])
VAR Margin = SalesTotal-COGS
RETURN Margin/SalesTotal

4. Operating Expenses

Total operating expenses based on actual costs.

TotalActualCost = SUM(Operations[Actual Cost])

PlannedCost = SUM(Operations[Planned Cost])

%PlanExecution = DIVIDE([1. TotalActualCost], [2. PlannedCost],0)

Rent Expenses = CALCULATE(    SUM(Operations[Actual Cost]),    Operations[Spending Category] = "Rent"

Purchases = SUMX(Purchases, Purchases[Cost Price]*Purchases[Quantity])

5. Net Profit

Calculates profit after operating expenses.

Net Profit = [4. Sales]-[5.COGS]-[1. TotalActualCost]

6. Sales Plan

Sales Plan main measures

SalesPlan = SUMX(SalesPlan,SalesPlan[Sales Plan])

% Выполнения плана = DIVIDE( [42. Sales Multicurrency], [6. Sales Plan Multicurrency], 0)

SalesPlan KZT = SUMX(SalesPlan, SalesPlan[Sales Plan]*RELATED('Calendar'[KZT]))

Sales Plan Multicurrency = IF(SELECTEDVALUE(dim_Currency[Symbol])="$",SalesPlan[1. SalesPlan],SalesPlan[5. SalesPlan KZT])


