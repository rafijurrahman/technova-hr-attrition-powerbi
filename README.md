# TechNova Solutions HR Attrition Dashboard (Sample Data Project)

**Note:** This is a **Sample Data Project**. TechNova Solutions is a fictional tech company created for portfolio demonstration. No real employee or company data is used.

## Overview

This Power BI report tracks headcount growth and employee attrition across 1,500 employees and 8 departments from 2016 to 2025 (USD salaries). It helps HR teams identify which departments, tenure bands, salary tiers, and work conditions carry the highest turnover risk.

## Key Metrics (From Sample Dataset)

* **Total Workforce:** 1,500 employees (1,248 active, 252 leavers)
* **Overall Attrition Rate:** 16.8%
* **Overtime Impact:** 25.9% attrition among overtime staff vs 12.2% for non-overtime staff
* **Average Monthly Salary:** $1,995 | **Average Tenure:** 3.3 years
* **Highest-Attrition Departments:** Customer Support (28.2%), Sales (25.3%), Operations (21.2%)

## What Was Built

* **Data Model:** Connected `employees` and `dim_department` to a `dim_date` table covering hire and exit years.
* **Banding & Segmentation:** Grouped tenure, salary, age, and commute distance into clean analytical bands to show where attrition drops or spikes (for example, 35.8% attrition in the `< 1 yr` tenure band and 29.5% in the `< $1,200` salary band).
* **3-Page Report:**
  1. `Headcount Overview`: Workforce split, annual hiring waves vs attrition exits (2016-2025), active headcount vs leavers by department, and average monthly salary by department.
  2. `Attrition Drivers`: Attrition rates across department, tenure band, overtime status, salary band, and commute distance, plus a full department summary table.
  3. `Demographics and Roles`: Attrition by age group, education level, marital status, gender split, and a 32-role breakdown table.

## Dashboard Screenshots

### 1. Headcount Overview
![Headcount Overview](screenshots/01-headcount-overview.png)

### 2. Attrition Drivers
![Attrition Drivers](screenshots/02-attrition-drivers.png)

### 3. Demographics and Roles
![Demographics and Roles](screenshots/03-demographics-and-roles.png)

## Repository Contents

* `pbix/TechNovaHR.pbix`: Full Power BI Desktop file
* `pdf/TechNovaHR.pdf`: Exported 3-page PDF report
* `screenshots/`: Power BI Desktop window captures for all 3 pages
* `dataset/`: Source CSV tables (`employees.csv`, `dim_department.csv`)
