<p align="left">
  <img src="assets/logo.png" alt="TechNova Solutions logo (fictional brand)" width="180" />
</p>

# TechNova Solutions HR Attrition & Workforce Analytics

## Business Problem

Growing headcount hides retention trouble when hiring waves outpace exits. TechNova Solutions recorded steady hiring from 2016 through 2025, scaling up to 1,500 employee records across 8 departments (Customer Support, Sales, Operations, Marketing, Finance, HR, IT, and Engineering) with USD monthly payroll.

Between 2023 and 2025, resignations accelerated sharply. HR leadership needed clear answers on four practical questions before allocating retention budgets:

* Is turnover spread evenly across the company, or concentrated in specific frontline departments and job roles?
* How heavily does frequent overtime contribute to employee exits compared to base salary?
* When do employees leave most often: during their first year of onboarding or after hitting a mid-tenure plateau?
* Does a long daily commute push turnover higher even inside similar pay brackets?

I built a 3-page Power BI Desktop model (`employees`, `dim_department`, and a `dim_date` calendar covering 2016–2025) to isolate the exact drivers separating stable engineering teams from high-churn support and sales desks.

---

## Key Analytical Findings

### 1. Rising exit wave against rapid recent hiring
Out of 1,500 employee records, 1,248 remain active (83.2%) and 252 left during 2023–2025, putting overall company attrition at 16.8% and average monthly pay at $1,995. Tracking hiring against exits across a shared calendar reveals why leadership felt sudden pressure: annual hires climbed steadily from 36 in 2016 to 244 in 2023, 277 in 2024, and 310 in 2025, while exits spiked from 21 in 2023 to 54 in 2024 and 177 in 2025.

### 2. Frontline departments lose staff three times faster than Engineering and IT
Department attrition varies dramatically across the 8 business units:
* Customer Support: 28.2% attrition (50 leavers of 177, $1,365 avg salary)
* Sales: 25.3% attrition (73 leavers of 288, $1,636 avg salary)
* Operations: 21.2% attrition (50 leavers of 236, $1,627 avg salary)
* Marketing: 14.0% attrition (17 leavers of 121, $2,076 avg salary)
* Finance: 14.0% attrition (15 leavers of 107, $2,427 avg salary)
* HR: 10.4% attrition (10 leavers of 96, $1,921 avg salary)
* IT: 8.9% attrition (9 leavers of 101, $2,547 avg salary)
* Engineering: 7.5% attrition (28 leavers of 374, $2,522 avg salary)

Customer Support, Sales, and Operations together generate 173 of the company's 252 exits (68.7% of all turnover).

### 3. Overtime more than doubles exit risk
Employees working overtime leave at a 25.9% rate compared to 12.2% for non-overtime staff. Combined with lower base pay, overtime creates a compounding retention gap inside junior support and operations roles.

### 4. First-year tenure and low salary bands carry the steepest drop-off
Average company tenure sits at 3.3 years, yet attrition risk plunges once employees clear their first 24 months:
* Under 1 year: 35.8% attrition
* 1–2 years: 17.0% attrition
* 2–4 years: 11.2% attrition
* 4–6 years: 7.1% attrition
* 6+ years: 6.9% attrition

Compensation shows an equally steep gradient. Staff earning under $1,200/month leave at 29.5%, falling to 17.0% in $1,200–$1,800, 9.4% in $1,800–$2,500, 5.4% in $2,500–$3,500, and 3.7% above $3,500/month.

### 5. Commute distance, age, and specific role hotspots
Longer commutes wear down retention steadily: attrition climbs from 15.2% under 10 km to 17.2% (10–20 km), 19.0% (20–30 km), and 21.6% at 30+ km. Younger staff under age 25 leave at 35.3% vs 8.0% for employees aged 40+, and single staff leave at 21.1% vs 8.3% for divorced staff.

At the job-role level (32 total roles), *Senior Support Specialist* (37.5%, 15 leavers of 40), *Operations Associate* (36.0%, 31 of 86), *Sales Representative* (35.3%, 42 of 119), and *Support Agent* (31.2%, 29 of 93) lead turnover. Four leadership positions (*Engineering Manager*, *Head of Finance*, *Head of IT*, *HR Manager*) recorded zero leavers.

---

## Business Recommendations

1. Cap recurring overtime in Customer Support, Sales, and Operations. Overtime staff leave at 25.9% vs 12.2% without overtime. Hiring additional part-time shift coverage in peak support windows costs less than continuously replacing Senior Support Specialists (37.5% attrition) and Operations Associates (36.0%).
2. Rebuild 90-day and first-year onboarding for junior hires. Over a third of employees under 1 year of tenure exit before stabilizing (35.8%). Structured manager check-ins at days 30, 90, and 180, paired with transparent step-up pay reviews at the 12-month mark, directly attack early churn.
3. Re-benchmark base pay for bands under $1,200/month. Support Agents ($743 avg) and Operations Associates ($793 avg) sit squarely in the `< $1,200` salary tier where attrition reaches 29.5%. Raising base floors or adding clear performance bonuses reduces turnover without bloating top-band payroll.
4. Offer hybrid or transport support for staff living 20+ km away. Attrition jumps from 15.2% (`< 10 km`) to 21.6% (`30+ km`). Remote days or shuttle stipends for long-commute support and sales staff remove a daily friction point.

---

## Data Model & DAX Implementation

Employee tables carry two timeline dates per row (`hire_date` and optional `leaving_date`). Linking `dim_date` solely to `hire_date` prevents plotting exits by actual exit year on the same combo chart. Computing `tenure_years` dynamically via `TODAY()` also shifts historical attrition snapshots every calendar day.

I anchored active-employee tenure cleanly to the dataset cutoff (`2025-12-31`), added sort-ordered calculated bands for tenure, salary, age, commute distance, and education, and wired an inactive relationship on `leaving_date` activated via DAX:

```dax
Active Headcount =
CALCULATE ( COUNTROWS ( employees ), ISBLANK ( employees[leaving_date] ) )

Total Leavers =
CALCULATE ( COUNTROWS ( employees ), NOT ISBLANK ( employees[leaving_date] ) )

Leavers (by Exit Year) =
CALCULATE (
    [Total Leavers],
    USERELATIONSHIP ( employees[leaving_date], dim_date[Date] )
)
```

Calculated column for reproducible tenure:

```dax
tenure_years =
DATEDIFF (
    employees[hire_date],
    IF ( ISBLANK ( employees[leaving_date] ), DATE ( 2025, 12, 31 ), employees[leaving_date] ),
    DAY
) / 365.25
```

Custom brand colors follow `assets/technova-solutions-powerbi-theme.json` (navy `#0F2A44`, cyan `#00A9CE`, teal `#00BFA6`, slate `#52677D`, light tint `#EEF4F8`).

---

## Report Pages & Power BI Desktop Captures

### 1. Headcount Overview
Total workforce metrics (1,500 staff, 1,248 active, 252 leavers, 16.8% attrition, $1,995 avg pay), annual hiring waves vs attrition exits (2016–2025), active vs leavers by department, and department salary averages.

![Headcount Overview](screenshots/01-headcount-overview.png)

### 2. Attrition Drivers
Compares attrition rate % across department, tenure band, overtime status (25.9% vs 12.2%), salary band, and commute distance, paired with a full 8-department summary table.

![Attrition Drivers](screenshots/02-attrition-drivers.png)

### 3. Demographics and Roles
Attrition by age group, education level (`Diploma` 22.0% down to `PhD` 10.3%), marital status, gender split (861 Male / 639 Female), and all 32 job roles ranked by attrition %.

![Demographics and Roles](screenshots/03-demographics-and-roles.png)

---

## How to Open & Files Included

1. Download `pbix/TechNovaHR.pbix` and open it in Power BI Desktop.
2. Inspect the source CSVs inside `dataset/` or open `pdf/TechNovaHR.pdf` for a static 3-page export.

```text
technova-hr-attrition-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # employees.csv, dim_department.csv
├── pbix/            # TechNovaHR.pbix
├── pdf/             # TechNovaHR.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```

---

> **Sample Data Notice:** This is a Sample Data Project. TechNova Solutions is a fictional technology company created for portfolio demonstration. Employee records, salaries, and exit timelines are synthetic sample data. No real employee or company data is used.
