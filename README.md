<p align="left">
  <img src="assets/logo.png" alt="TechNova Solutions logo (fictional brand)" width="180" />
</p>

# TechNova Solutions HR Attrition & Workforce Analytics: Case Study (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. TechNova Solutions is a fictional technology company created for portfolio demonstration. Employee records, salaries, and exit dates are synthetic sample data. No real employee or company data is used.

## 1. Business Problem

Rapid hiring without understanding why employees leave creates a costly revolving door. HR and leadership at a mid-sized tech firm need to separate normal headcount growth from preventable turnover:
* Which departments and job roles lose staff fastest?
* How strongly do overtime, low pay bands, early tenure, and commute distance correlate with exits?
* Are attrition patterns concentrated in specific age groups, education levels, or tenure stages?

This 3-page Power BI case study evaluates 1,500 employee records across 8 departments from 2016 to 2025 (USD monthly salaries, with leaver exits tracked from 2023 to 2025).

## 2. Dataset & Schema Architecture

| Table | Role | Rows | Key Columns |
|---|---|---|---|
| `employees` | Employee fact table | 1,500 | `employee_id`, `department_id`, `job_role` (32 roles), `hire_date`, `leaving_date`, `monthly_salary`, `age`, `gender`, `education_level`, `performance_rating`, `overtime`, `distance_from_home_km`, `marital_status` |
| `dim_department` | Department lookup | 8 | `department_id`, `department_name` (Sales, Engineering, Operations, Customer Support, Marketing, Finance, HR, IT) |
| `dim_date` | DAX calendar | 3,653 | Covers 2016–2025 hire and exit timelines |

## 3. Modeling, DAX & Analytical Banding

* **Active vs Leaver Logic:** Employees with a blank `leaving_date` are classified as Active (`1,248` staff, `83.2%`); records with a populated `leaving_date` are classified as Leavers (`252` staff, `16.8%` overall attrition).
* **Calculated Bands for Driver Analysis:** Segmented continuous fields into clean business bands in DAX/calculated columns:
  * **Tenure Bands:** `< 1 yr`, `1-2 yrs`, `2-4 yrs`, `4-6 yrs`, `6+ yrs`
  * **Salary Bands:** `< $1,200`, `$1,200-$1,800`, `$1,800-$2,500`, `$2,500-$3,500`, `$3,500+`
  * **Commute Bands:** `< 10 km`, `10-20 km`, `20-30 km`, `30+ km`
  * **Age Groups:** `< 25`, `25-29`, `30-34`, `35-39`, `40+`
* **Custom Brand Theme:** Applied `assets/technova-solutions-powerbi-theme.json` (navy `#0F2A44`, cyan `#00A9CE`, teal `#00BFA6`, slate `#52677D`, light tint `#EEF4F8`).

## 4. Key Analytical Findings

1. **Attrition Is Concentrated in Frontline Teams:** Overall attrition is **16.8%** (252 of 1,500), but **Customer Support (28.2%)**, **Sales (25.3%)**, and **Operations (21.2%)** lose staff at more than three times the rate of **Engineering (7.5%)** and **IT (8.9%)**.
2. **Overtime Doubles Turnover:** Employees working overtime show a **25.9%** attrition rate compared to **12.2%** among non-overtime staff.
3. **First-Year Churn Is Severe:** Attrition peaks at **35.8%** in the `< 1 yr` tenure band, drops to **17.0%** at `1-2 yrs`, and stabilizes around **6.9%–7.1%** after 4 years (overall average tenure is **3.3 years**).
4. **Compensation & Commute Effects:** Lower-paid tiers experience the highest exits (**29.5%** under `$1,200/mo` vs **3.7%** at `$3,500+/mo`). Average monthly salary is **$1,995**, led by IT ($2,547) and Engineering ($2,522) vs Customer Support ($1,365). Employees commuting `30+ km` leave at **21.6%** vs **15.2%** for `< 10 km`.
5. **Role-Level Hotspots:** Among all 32 job roles, *Senior Support Specialist* (37.5%), *Operations Associate* (36.0%), and *Sales Representative* (35.3%) carry the highest turnover, while senior management roles (*Engineering Manager*, *Head of Finance*, *Head of IT*, *HR Manager*) recorded zero leavers.

## 5. Business Recommendations

* **Rebalance Overtime in Support & Operations:** Cap recurring overtime in Customer Support and Sales and review shift coverage before peak volume periods.
* **Strengthen 90-Day & First-Year Onboarding:** Because 35.8% attrition hits staff under 1 year of tenure, structured onboarding check-ins and early-career progression paths in junior support/sales roles can cut replacement costs.
* **Offer Flexible or Hybrid Commute Options:** Staff commuting 30+ km turn over at 21.6%; hybrid schedules for eligible roles can reduce commute-driven exits.

## 6. Report Pages & Power BI Desktop Captures

### Page 1: Headcount Overview
Total employees, active headcount, leavers, attrition %, average monthly salary, annual hiring waves vs attrition exits (2016–2025), active vs leavers by department, and average salary by department.

![Headcount Overview](screenshots/01-headcount-overview.png)

### Page 2: Attrition Drivers
Attrition rate % sliced by department, tenure band, overtime status, salary band, and commute distance, paired with a full department attrition summary table.

![Attrition Drivers](screenshots/02-attrition-drivers.png)

### Page 3: Demographics and Roles
Attrition rate % by age group, education level, marital status, gender split (57.4% Male, 42.6% Female), and a complete 32-role breakdown table.

![Demographics and Roles](screenshots/03-demographics-and-roles.png)

## 7. How to Open & Explore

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
