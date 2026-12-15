# Amazon Sales Dashboard — Power BI

An interactive Power BI dashboard built on the Amazon Sale Report dataset (Amazon.in orders, Apr–Jun 2022, 128,976 rows × 21 columns).

## Data cleaning (Power Query)
- Removed 2 fully empty columns (New, PendingS) and the index column
- Fixed mixed date formats with a custom column (MM-dd-yy and MM-dd-yyyy)
- Removed 168 duplicate rows
- Filled missing fulfilment values with "Amazon"
- Trimmed and capitalised 69 variants of state names
- Removed 35 rows missing city / state / postal code
- Kept blank Amount values as blank (7,800 rows) instead of turning them into zero

<img width="905" height="501" alt="Dashboard amazon sales india" src="https://github.com/user-attachments/assets/5c6d9074-26e1-4dd4-b154-c810a9e35d31" />


## Measures (DAX)
- Total Sales
- Total Orders
- Total Quantity
- Avg Order Value
- % Delivered

## Visuals
- 5 KPI cards: Total Sales, Total Orders, Total Quantity, Avg Order Value, Delivered %
- Sales by Category (horizontal bar)
- Sales by State — Top 10 (column)
- Sales by Status (donut)
- Sales Trend, Mar–Jun 2022 (line)

## Tools
Power BI Desktop · Power Query · DAX

## Data source
Kaggle — Amazon Sale Report

وده الوصف (Description) — انسخه في خانة About:

Interactive Power BI dashboard on Amazon.in orders (Apr–Jun 2022): cleaned 128,976 rows in Power Query, built 5 DAX measures and 4 visuals with a custom dark theme.
