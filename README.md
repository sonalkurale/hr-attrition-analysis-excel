#  HR Attrition Analysis (Excel)

An end-to-end Excel analysis of employee attrition: where people leave, why they leave, who is most at risk, and what it costs. Built with Excel Tables, PivotTables, slicers, a transparent risk score, and a what-if cost model.

> **Headline:** Overtime workers are 28% of staff but 54% of leavers. They leave 2.9x as often as everyone else.

## Dashboard

![Dashboard overview](images/dashboard-1.png)
*Dashboard: KPIs, attrition by job role, tenure, overtime and risk band, with slicers for Department, Job Level and Gender*

![Deep dive](images/dashboard-2.png)
*Deep Dive: heat map by role and tenure, retention curves, and a what-if cost scenario*

---

## Business problem

A company is losing employees. This project answers five questions:

1. Where is attrition concentrated?
2. What drives it?
3. Which employees are at highest risk, and does a simple score work?
4. What does attrition cost, and what would reducing it save?
5. What should HR do?

## Dataset

- **Source:** IBM HR Analytics Employee Attrition & Performance (a fictional dataset created by IBM data scientists, widely available on Kaggle).
- **Size:** 1,470 employees, 35 columns.
- **Target:** `Attrition` (Yes/No), converted to `AttritionFlag` (1/0).
- **Limitation:** There is no cost data and no stated currency, so all cost figures are illustrative.

## Data cleaning

| Check | Result | Action |
|---|---|---|
| Duplicate employee IDs | 0 | None |
| Blank values | 0 | None |
| Constant columns (`EmployeeCount`, `Over18`, `StandardHours`) | One value each | Removed |
| Leaver flag | Created `AttritionFlag` | Added |
| Final size | 1,470 rows | Ready for analysis |

Extra columns were added in `Clean Data`: readable labels (via lookup tables), Age/Tenure/Income/Distance/Promotion-gap bands, the risk score and band, and helper columns for charts and cost.

## Key findings

**Where attrition is concentrated**
- Company attrition is **16.1%** (237 of 1,470 employees).
- Sales Representatives leave at **39.8%**, about 2.5x the company rate.
- Level 1 employees leave at **26.3%** and account for **60%** of all leavers.
- Attrition falls with tenure: **34.9%** in the first year, about **10%** after 5 years.
- Employees under 25 leave at **39.2%**. Those earning under 3K a month leave at **28.6%**.
- The top 4 roles account for **84%** of all leavers.

**What drives it** (gap between worst and best group)
- Overtime: 30.5% vs 10.4%. After 5 years, 76% of overtime workers are still employed vs 92% without overtime.
- Frequent business travel: 24.9% vs 8.0% for non-travellers.
- Single employees: 25.5% vs 10.1% for divorced.
- No stock options: 24.4% vs 7.6% at level 2.
- Poor work-life balance: 31.2%.

**Risk score**
- A points-based score from 8 drivers (maximum 24 points; highest actual score is 21).
- The **High** band (380 employees) has a **39.2%** attrition rate, 2.4x the company average, and holds **63%** of all leavers.
- The **Low** band (630 employees) has **5.2%** attrition.
- Sensitivity: changing the Overtime weight from 4 to 2 changes the High band's share of leavers from 62.9% to 51.5%.
- **Limitation:** This is a rule-based screen, built and tested on the same 1,470 employees. A real model would be tested on new data.

**Cost of attrition** (assumption: replacing a leaver costs 50% of annual salary)
- Estimated annual cost: about **6.8M** (237 leavers, average leaver salary about 57K a year).
- **Scenario A:** cutting attrition by 5 points (about 73 fewer leavers) saves about **2.1M** a year (31% of the cost).
- **Scenario B:** cutting High-risk leavers by 25% (about 37 fewer) saves about **1.1M** a year.
- Sensitivity: a 5-point cut saves between 1.3M (30% replacement cost) and 4.2M (100%).

## Workbook guide

| Sheet | Purpose |
|---|---|
| `README` | Summary of the project and findings |
| `Raw Data` | Original dataset, untouched |
| `Clean Data` | Cleaned Excel Table (`TblHR`) with labels, bands, risk score, cost columns |
| `Lookups` | Code-to-label tables (education, satisfaction, performance, work-life balance) |
| `Analysis` | Data checks and the overtime headline |
| `By Group` | Attrition by department, role, level, age, tenure, income |
| `Drivers` | Attrition by overtime, travel, marital status, stock options, satisfaction, promotion gap, distance, with ranked gaps |
| `Model` | Risk score rules and points, plus band performance and lift |
| `Scenario` | Cost of attrition and what-if scenarios (edit the assumption cells) |
| `Manager View` | Pick a department and see the 10 highest-risk current employees |
| `ChartData` | Helper data for charts |
| `Dashboard` | KPI cards, charts, and slicers (Department, Job Level, Gender) |
| `Deep Dive` | Heat map, retention curves, and an interactive cost scenario |

## How to use

1. Download `HR_Attrition_Analysis.xlsx` from this repository.
2. Open it in **desktop Microsoft Excel 2021 or Microsoft 365**. The workbook uses `XLOOKUP`, structured table references, PivotTables, and slicers.
3. Go to `Dashboard` and use the slicers to filter.
4. Go to `Scenario` and change the assumption cells (replacement cost %, attrition reduction %) to see the savings update.
5. Go to `Manager View` and choose a department to see who is at risk.

If a PivotTable looks stale, use **Data > Refresh All**.

> For full functionality, use desktop Excel. Other apps may not support all features.

## Recommendations

1. **Target the highest-risk groups first:** Sales Representatives, Level 1 staff, employees under 25, and anyone in their first year.
2. **Review overtime and frequent travel.** Both are strongly linked to leaving and can be changed by management.
3. **Strengthen onboarding.** Over a third of first-year employees leave.
4. **Use the risk score as a screening list, not a verdict.** Managers can run stay-conversations with the High band, starting with the 231 current employees in it.
5. **Review pay and stock options for Level 1 roles.** Low income and no stock options both show high attrition.

## Limitations

- Findings show association, not causation. Age, tenure, level, and income overlap.
- Some groups are small (for example Research Director, 80 employees and 2 leavers), so their rates are unstable.
- The risk score is validated on the data it was built from.
- Cost figures rest on one assumption (replacement cost as a share of salary).
- The dataset is fictional and may not reflect any real company.

## Skills demonstrated

Data cleaning, Excel Tables, PivotTables, slicers, `XLOOKUP`, structured references, rule-based scoring, retention (Kaplan-Meier) curves, sensitivity analysis, what-if modelling, dashboard design.

## Author

**Sonal Kurale** · [LinkedIn](https://www.linkedin.com/in/sonal-kurale/) · [GitHub](https://github.com/sonalkurale)
