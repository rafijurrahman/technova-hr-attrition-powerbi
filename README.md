<p align="left">
  <img src="assets/logo.png" alt="TechNova Solutions logo (fictional brand)" width="180" />
</p>

# TechNova Solutions HR Attrition & Workforce Analytics (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. TechNova Solutions is a fictional tech company created for portfolio demonstration. No real employee, salary, or HR data is used.

## Business Context

High employee turnover quietly drains hiring budgets and team continuity, especially in customer-facing and operations roles. HR leaders need to separate normal growth from preventable attrition by looking at overtime load, early-tenure exits, pay bands, commute distance, and role-level turnover.

This 3-page Power BI report analyzes 1,500 employee records across 8 departments from 2016 to 2025 (USD monthly salaries).

## Headline Numbers (2016–2025)

| Metric | Value | Notes |
|---|---|---|
| Total Employees | 1,500 | 1,248 active (83.2%), 252 leavers (16.8%) |
| Overtime vs Non-Overtime Attrition | 25.9% vs 12.2% | Overtime staff leave at more than double the rate |
| Average Monthly Salary | $1,995 | Highest in IT ($2,547) and Engineering ($2,522); lowest in Customer Support ($1,365) |
| Average Tenure | 3.3 years | Highest exit risk in `< 1 yr` band (35.8%) |
| Highest-Risk Departments | Customer Support (28.2%), Sales (25.3%), Operations (21.2%) | Lowest in Engineering (7.5%) and IT (8.9%) |

## Data Model & Power BI Engineering

* **Star Schema:** Joined `employees` (1,500 rows) to `dim_department` (8 departments) and a `dim_date` calendar table covering hire and exit dates.
* **Analytical Banding:** Created clean grouping bands for Tenure (`< 1 yr`, `1-2 yrs`, `2-4 yrs`, `4-6 yrs`, `6+ yrs`), Salary (`< $1,200` up to `$3,500+`), Age Group (`< 25` up to `40+`), and Commute Distance (`< 10 km` up to `30+ km`).
* **Custom Brand Theme:** Applied `assets/technova-solutions-powerbi-theme.json` (navy `#0F2A44`, cyan `#00A9CE`, teal `#00BFA6`, slate `#52677D`).

## Key Findings

1. **Overtime and Early Tenure Compound Risk:** Attrition is 25.9% among employees working overtime compared to 12.2% without overtime, and 35.8% of exits occur within the first year.
2. **Pay Band Gradient:** Attrition drops steadily as pay rises, from 29.5% in the `< $1,200` band down to 3.7% in the `$3,500+` band.
3. **Commute Distance Matters:** Employees commuting `30+ km` show a 21.6% attrition rate vs 15.2% for those living within `10 km`.
4. **Role-Level Hotspots:** Senior Support Specialist (37.5%), Operations Associate (36.0%), and Sales Representative (35.3%) have the highest turnover among all 32 job roles.

## Report Pages

### 1. Headcount Overview
Shows total headcount, active vs left split, annual hiring waves vs attrition exits (2016–2025), active headcount vs leavers by department, and average monthly salary by department.

![Headcount Overview](screenshots/01-headcount-overview.png)

### 2. Attrition Drivers
Compares attrition rates by department, tenure band, overtime status, salary band, and commute distance alongside a full department attrition summary table.

![Attrition Drivers](screenshots/02-attrition-drivers.png)

### 3. Demographics and Roles
Covers attrition by age group, education level, marital status, gender split (57.4% Male, 42.6% Female), and a complete 32-role breakdown table.

![Demographics and Roles](screenshots/03-demographics-and-roles.png)

## How to Open & Explore

1. Download `pbix/TechNovaHR.pbix` and open it in **Power BI Desktop**.
2. Source CSV tables (`employees.csv`, `dim_department.csv`) are inside `dataset/`.
3. Open `pdf/TechNovaHR.pdf` for a static 3-page export.

## Repository Structure

```text
technova-hr-attrition-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # employees.csv, dim_department.csv
├── pbix/            # TechNovaHR.pbix
├── pdf/             # TechNovaHR.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```
