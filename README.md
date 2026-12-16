# Project Performance & Execution Risk Dashboard (2015-2025)

An Excel dashboard that tracks a decade of project data to find where delays, failures and cost overruns are concentrated, and whether risk and cost performance are linked to profit margins.

> **Note:** The dataset is hypothetical (simulated data for a hi-tech manufacturing and engineering firm). Company names and figures are illustrative and do not describe real organisations.

## Screenshot
![Dashboard](l&t_hitech.png)

## Project Description
The dashboard covers project data from 2015 to 2025 across public and private sector clients, and evaluates project performance, timelines and execution risk.

## Stakeholders
Senior management, department heads and client representatives who want to track execution progress, timeline delays and financial margins across each operational sector and company.

## Problem Statement
Identify which sectors and client companies experience the most project delays and unsuccessful outcomes, and determine whether risk, cost performance and margin performance are associated with project execution.

## KPIs
- **Average Project Delay Rate:** 36.28%
- **Cost Overrun Rate:** 39.14% (share of projects that exceeded budget)
- **Average Profit Margin:** 7.42%
- **Project Failure Rate:** 10.44%

## Business Questions
1. Where are project delays and unsuccessful outcomes concentrated by sector and client company?
2. What does the overall cost overrun rate look like year by year, and is it increasing or decreasing?
3. How successfully are high-risk projects executed compared to low-risk projects?
4. Which sectors and client companies are failing to achieve planned profit margins?
5. How is long-term profit margin performance trending as cost overruns change?

## Methods
**Challenge:** Almost all values in the dataset were text. It contained mostly dimensions (sectors, project outcomes, cost status, schedule status) and very few numeric metrics.

**Approach:**
- Built pivot tables counting project IDs by year, sector and company, and converted them to % of row total to create metrics from the dimensions.
- Created helper columns using IF statements (1 = delayed, 0 = not delayed), so yearly delay rates could be calculated as averages and avoid #DIV/0! errors.
- Created charts manually from cells outside the pivot tables, instead of using auto-generated pivot charts, for more control over the columns selected.
- Built helper tables outside the pivot tables to sort values like failure rate from highest to lowest. Sorting directly inside a pivot table distorted the other columns, because project outcomes (failed, survived, successful), schedule status (delayed, on time) and cost status (overrun, within budget) all sit across the same rows.
- Used column charts for comparisons, line charts for trends over time, and scatter charts to show the relationship between cost overruns and profit margins.

## Key Findings
**Highest cost overrun rates:**
BPCL (63.8%), ONGC (61.48%), NTPC (60.23%), BEML (59.61%), DRDO (59.30%)

**Highest project failure rates:**
IRCON (25.34%), DRDO (24.49%), Reliance Energy (23.12%), L&T Construction (22.59%)

**Risk and outcomes:**
High-risk projects are strongly associated with poor execution. They have a 36% outright failure rate, and another 50% only just survive.

**Cost overrun vs. profit margin:**
The average profit margin is 7.42%. The scatter chart plots cost overrun rate against average profit margin for the companies with the highest overruns:
- Central Water Commission (59.5% overrun, 9% margin) and ABB (64% overrun, 8% margin) absorbed budget leaks.
- A higher-risk cluster of Delhi Metro, BPCL and BEML had overruns between 59% and 62%, with profit margins down at 6%.

## Tools Used
Microsoft Excel: pivot tables, helper columns, IF formulas, column, line and scatter charts

## Files
- `Project_risk_execution_dashboard.xlsx`: the Excel workbook with the dashboard
- `dashboard_screenshot.png`: dashboard preview

## License
© 2026 Swastisha Mukherjee. Shared for portfolio and evaluation purposes. Please do not reuse without permission.
