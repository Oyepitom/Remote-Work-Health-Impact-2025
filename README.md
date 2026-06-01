# Remote Work & Health Impact Analysis 2025

## Overview
This project analyses the health and wellbeing impact of post-pandemic 
remote work arrangements across 3,157 respondents globally. The analysis 
was completed in both Microsoft Excel and Power BI to demonstrate 
end-to-end data analysis skills across two industry-standard tools.

## Problem Statement
The post-pandemic shift to remote, hybrid and onsite work has raised 
significant questions about employee health and wellbeing. This project 
explores where burnout is most severe, which industries overwork their 
employees, how work arrangements affect mental and physical health, and 
whether salary and gender play a role in social isolation and burnout.

## Tools Used
- Microsoft Excel (Pivot Tables, Charts, Slicers, Dashboard)
- Microsoft Power BI Desktop (Power Query, DAX, Interactive Dashboard)
- Power Query (data cleaning and transformation)
- DAX (16 measures across 4 groups)

## Data Source
Post Pandemic Remote Work & Health Impact Survey 2025
3,157 respondents | 13 columns | Collected June 2025

## Dataset Columns
- Age
- Gender
- Region
- Industry
- Job_Role
- Work_Arrangement (Remote / Hybrid / Onsite)
- Hours_Per_Week
- Mental_Health_Status
- Burnout_Level
- Work_Life_Balance_Score
- Physical_Health_Issues
- Social_Isolation_Score
- Salary_Range

## Data Preparation
- Removed Survey_Date column (no analytical value)
- Replaced null Mental_Health_Status values with Not Reported
- Replaced null Physical_Health_Issues values with None Reported
- Added Age_Group column (Under 25, 25-34, 35-44, 45-54, 55+)
- Added Salary_Order column for correct salary range sorting
- Formatted all measures as percentages with 1 decimal place

## Excel Dashboard
One page interactive dashboard with:
- 7 Pivot Tables covering burnout, mental health, salary, gender and industry
- 7 Charts including clustered bar, stacked bar and column charts
- 3 Slicers for Industry, Work Arrangement and Region
- Observations & Suggestions sheet with 7 written findings

## Power BI Dashboard — 4 Pages

### Page 1 — Burnout Analysis
KPI cards, burnout by work arrangement, burnout by salary range,
burnout by gender, burnout by industry

### Page 2 — Health & Wellbeing
Mental health status by work arrangement, work life balance by industry,
social isolation by gender, hours per week by industry,
physical health issues by work arrangement

### Page 3 — Regional & Demographic Insights
Burnout by region, work arrangement by region, work arrangement by
industry, burnout by age group, total respondents by region

### Page 4 — Key Findings
Written analysis of 6 key discoveries with supporting KPI cards

## DAX Measures Built
- Core measures: Total Respondents, Avg Hours Per Week,
  Avg Work Life Balance, Avg Social Isolation (4)
- Burnout measures: High Burnout Count, High Burnout %,
  Low Burnout Count, Low Burnout % (4)
- Remote work measures: Remote Workers, Remote Workers %,
  Onsite Workers, Hybrid Workers (4)
- Health measures: Physical Health Issues Count,
  Physical Health Issues %, Mental Health Issues Count,
  Mental Health Issues % (4)

## Key Findings
- **33.1%** of all respondents report high burnout levels
- **Onsite workers** have the highest burnout rate compared to
  hybrid and remote workers
- **74.7%** of respondents report a mental health condition
- **91.1%** report at least one physical health complaint
- **Education industry** has the highest average hours per week
  at 50.41 and one of the lowest work life balance scores
- **Non-binary workers** report the highest social isolation
  scores at 3.14
- **Low salary earners ($40K-60K)** show the highest burnout
  levels while $120K+ earners show the lowest

## Observations & Suggestions
Detailed observations and actionable recommendations are included
in the Excel file under the Observations & Suggestions sheet.

## Data Limitations
- Survey data from June 2025 only — no longitudinal trends
- Self-reported data subject to resp
