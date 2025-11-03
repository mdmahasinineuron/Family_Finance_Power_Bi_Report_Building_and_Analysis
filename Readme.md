Personal Family Finance Dashboard (Power BI)
A comprehensive, interactive dashboard built in Power BI to track and analyze personal finances for a family. This project turns raw transaction data into a high-level command center, enabling users to monitor income, expenses, savings, and individual spending habits.

📊 Dashboard Preview
This project consists of two main pages:

Family Overview: A one-page summary of the family's complete financial health.

KPIs: Total Income, Total Expense, Net Balance, Saving Rate (%).

Trend Analysis: Income vs. Expense over time.

Dynamic Bar Chart: A stacked bar chart that can be toggled to show either Expense Categories or Income Sources, stacked by family member.

Personal Drill-Down: A detailed page that users can drill-through to, showing a financial summary for a single family member.

Personal KPIs: Total Income, Expense, and Balance.

Performance Gauges: Current Saving Rate vs. Last Year's Saving Rate.

Growth Metrics: Year-on-Year Saving Rate Growth %.

Personal Trends: Monthly Net Balance and Saving Rate charts.

🚀 Key Features
Dynamic Toggling: A custom slicer allows the main bar chart to switch between showing Income sources and Expense categories.

Cross-Filtering: All visuals are interactive. Clicking on "Jake" in the slicer filters the entire page to show only his financial data.

Stacked Breakdown: The bar chart clearly visualizes each person's contribution to a specific category.

Time Intelligence: DAX measures are used to calculate complex metrics like Average Monthly Income, Year-on-Year growth, and Saving Rates.

Clean Data Model: Uses a simple star schema (FactTable linked to dimensions Calender, img (Person), and CategoryType) for optimal performance.

🛠️ Technical Implementation
Data Model
The model is a simple star schema:

FactTable: Contains all transaction records (Amount, Date, Type, Category, Person ID).

Calender: Standard date dimension.

img: Person dimension (Person ID, Name, Image URL).

CategoryType: Type dimension (Type).

DaxTable: A disconnected table to hold all DAX measures.

Key DAX Measures
Code snippet

-- Main KPIs
Total Income = CALCULATE(SUM(FactTable[Amount]), FactTable[Type] = "Income")
Total Expense = CALCULATE(SUM(FactTable[Amount]), FactTable[Type] = "Expense")
Net Balance = [Total Income] - [Total Expense]
Saving Rate(%) = DIVIDE([Net Balance], [Total Income])

-- Measure for the dynamic Income/Expense chart
DynamicBreakupValue = 
VAR _SelectedType = SELECTEDVALUE(CategoryType[Type], "Expense")
RETURN
IF(_SelectedType = "Income", [Total Income], [Total Expense])

-- Time Intelligence
LastYearYTDComparingRate = 
CALCULATE(
    [Saving Rate(%)],
    SAMEPERIODLASTYEAR('Calender'[Date])
)
📖 How to Use
View High-Level KPIs: The cards at the top show your most important numbers.

Filter Data: Use the slicers on the right to filter by Person or Year.

Toggle Chart: Use the "Select To Show CategoryWise Breakups" slicer to switch the main bar chart between "Income" and "Expense."

See Personal Details: Right-click on a person's name in a chart or slicer and select "Drill through" > "Personal Drill-Down" to navigate to their personal summary page.