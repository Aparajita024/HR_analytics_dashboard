# HR Analytics & Workforce Insights Dashboard

A three-page interactive Power BI dashboard built using the **IBM HR Employee Attrition dataset**, containing 1,470 employee records. The project analyzes workforce composition, employee attrition, and performance to identify workforce trends and potential retention challenges.

## Dashboard Pages

### 1. Workforce Overview
- Total headcount, active employees, and exited employees.
- Overall attrition rate.
- Average salary and performance.
- Workforce breakdown by gender, age group, department, and job role.

### 2. Attrition Analysis
- Employee exits by department and job role.
- Attrition patterns by gender and age group.
- Comparison of attrition across different employee categories.
- Identification of employee groups with higher attrition rates.

### 3. Performance & Development
- Employee performance ratings.
- Training frequency analysis.
- Work-life balance distribution.
- Workforce development insights.

## Data Model & DAX

Implemented DAX measures and calculated columns for workforce analysis:

- Attrition, retention, and overtime rates using `CALCULATE()` and `DIVIDE()`.
- Age-group categorization using `SWITCH()`.
- A corresponding sort column to maintain the correct age-group order in visualizations.

## Key Findings

The analysis highlights the following attrition patterns:

| Employee Group | Attrition Rate |
|---|---:|
| All Employees | 16.1% |
| Working Overtime | 30.5% |
| Not Working Overtime | 10.4% |
| Sales Representatives | 39.8% |
| Employees Below 25 | 39.2% |
| Sales Department | 20.6% |
| Research & Development | 13.8% |

### Key Insights

- Employees working overtime have a considerably higher attrition rate than those not working overtime.
- Sales Representatives experience particularly high attrition.
- Employees below 25 show higher attrition compared with the overall workforce.
- The Sales department has higher attrition than Research & Development.

These findings highlight employee groups that may benefit from targeted retention strategies and further investigation.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **DAX** – Measures, calculated columns, and KPI calculations.
- **Dataset** – IBM HR Employee Attrition dataset (1,470 records).

## How to Run

1. Download or clone this repository.
2. Locate the `.pbix` dashboard file.
3. Open it using Power BI Desktop.
4. Interact with the dashboard pages and available filters.

## Project Objective

To transform employee data into meaningful workforce insights by analyzing attrition, employee demographics, performance, and development indicators. The dashboard supports data-driven understanding of workforce trends and employee retention challenges.