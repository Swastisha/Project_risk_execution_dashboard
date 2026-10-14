 # 🛑 Copyright & Usage Notice
> **© 2026 Swastisha. All rights reserved.**.
> This repository, including the `Project_risk_execution_dashboard` design, data models, documentation, and associated files, is the exclusive intellectual property of the author.
> * **Hiring Teams & Reviewers:** Permission is granted strictly for the evaluation of my job application. You are welcome to review the repository layout, files, and markdown structure for grading purposes.
> * **Other Candidates:** No part of this repository may be copied, cloned, forked, redistributed, or reproduced for any personal, professional, or career advancement purposes. Plagiarism will be reported immediately to the hiring platform and relevant HR departments.
---
Project Title - Project Performance & Execution Risk Dashboard (2015 - 2025)

Project Description - This is a hypothetical dataset of a hi-tech manufacturing and engineering firm.
 The aim of this dataset is to build a dashboard that will track a decade of project data (2015-2025) to evaluate project performance, timelines and execution risk across its public and private sector clients.

Stakeholders - 
The primary stakeholders are company senior management, department heads, and client representatives who want to track project execution progress, timeline delays, and financial margins across each operational sector and individual company.

Problem Statement - 
Identify which sectors and client companies experience maximum project delays, unsuccessful outcomes and determine whether risk, cost performance and margin performance are associated with project execution.

KPI - 
Project Delay rate
Project Failure Rate YoY
YoY Cost Overrun Rate
YoY Average Profit Margin Rate
Business Questions - 
1) Where are project delays and unsuccessful project outcomes concentrated by sector and client company?
2) What does the overall cost overrun rate look like year-by-year, and is it increasing or decreasing?
3) How successfully are high-risk projects being executed compared to low-risk projects?
4) Which specific sectors and client companies are failing to achieve our planned profit margins?
5) How is long-term profit margin performance trending over the years as cost overruns change?

Methods - 
1) Main Challenge: I studied the data structure. I realized almost all the values in the columns were text. The generated dataset had more dimensions and less of metrics or numbers. Dimensions were sectors, project outcomes, cost status, project schedule. I had to extract metrics from the dimensions by summarizing the data in pivot tables by counting the year wise number of project ids across sectors and companies and changing them to % of row total. I had built helper columns to find the number of project delays using an if statement where the value if the condition was true would be 1 and if false would be 0. It helped me later to find an average delay project rate year wise instead of getting a division (#DIV/0) error by using summarize values by and selecting average.
2) I clicked outside pivot table cells to create charts manually instead of letting Excel autogenerate the charts. This gave me an upper hand in selecting pivot table columns. I also had to sort numbers from the highest to the lowest while visualizing comparisons of companies with maximum cost overruns, maximum failure rates, and maximum delay rates since the objective was to identify the operational bottlenecks. Sometimes, I had to create helper tables outside the pivot table for sorting values of a single column, like project failure rates. If I had sorted the project failure rate or project delay rate directly inside the pivot table, it would not give me an accurate sorting. This is because the columns comprised multiple layout values across the rows—like project outcomes having three values (failed, survived, and successful), schedule status having two values (delayed and on time), and cost status having two values (overrun and budget). Since these are all dimensions, sorting just one type of value inside the pivot table would affect and distort the other columns. So, I chose helper tables to keep the sorting accurate.
3) I created column charts, line charts and scatter charts for showing comparison, tracking cost and project performance over time and finding correlation between cost overruns and profit margins.

Findings/ Insights - 
The macro story derived from the Key Performance Indicators at the top pf the dashboard is - Average Project Delay rate - 36.28%
YoY Cost Overrun Rate - 39.14%
YoY Average Profit Margin% - 7.42%
YoY Project Failure Rate - 10.44%

Companies experiencing the maximum Cost Overrun rates are - BPCL (63.8%), ONGC (61.48%), NTPC (60.23%), BEML (59.61%), DRDO (59.30%).
Companies with maximum project failure rates - IRCON (25.34%), DRDO (24.39%), Reliance Energy (23.12%), L& T Construction (22.59%).
High Risk projects are associated with poor project execution. High-Risk projects suffer a massive 36% outright failure rate.
Risk Profile Insight (Cost Overrun vs. Profit Margin):  Profit margin average sits at 7.42%. The Scatter Chart analyzes the correlation between cost overrun rate with the average profit margin. 
The chart analyzes the performance of companies with highest cost overrun rate.
While Central Water Commission (59.5% overrun / 9% margin) and ABB (64% overrun / 8% margin) absorbed budget leaks, a major risk cluster including Delhi Metro, BPCL, and BEML suffered extensive overruns between 59% and 62% while their individual profit margins were trapped low at 6%.
