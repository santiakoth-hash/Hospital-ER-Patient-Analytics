# Hospital ER Patient Analytics Dashboard

An end-to-end Power BI project analyzing 9,216 emergency room visit records to surface operational, satisfaction, and demographic trends for hospital leadership  built to demonstrate data cleaning, data modeling, DAX, and dashboard storytelling.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0E7C7B?style=flat)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

## Overview

Emergency rooms generate rich operational data, but raw records rarely arrive analysis-ready. This project takes a raw hospital ER dataset and turns it into a decision-ready dashboard — while being transparent about data quality issues rather than hiding them behind averages.

Business questions answered:
- What's the admission rate, and how does patient volume trend over time?
- How long do patients wait, and does it vary by department, demographic, or day/hour?
- How satisfied are patients, and how much of that signal can we actually trust?
- Are there meaningful demographic disparities in wait time or outcomes?

## Key Insights

- Admission rate is 50% — exactly half of ER visits result in inpatient admission.
- Average wait time is ~35 minutes**, with 29.8% of patients waiting over 45 minutes** — a meaningful chunk of visits breaching a typical ER service-level target.
- Wait time is consistent across department, race, and age band (all group averages fall within a ~2-minute band of the overall mean) — no single demographic or referral group is being systematically underserved on wait time in this dataset.
- Patient volume is stable across weekdays and hours, with no sharp peak period — useful for staffing models that assume even demand rather than rush-hour spikes.
- Only 27.3% of patients completed a satisfaction survey, with an average score of 4.99/10 among respondents. This large non-response rate is flagged throughout the dashboard rather than treated as a representative sample — satisfaction visuals are always paired with a response-rate indicator.

## Data Cleaning & Preparation

Performed in Power Query / pandas before modeling:
- Fixed a byte-order-mark encoding artifact on the source header row
- Parsed the admission timestamp into separate Date, Hour, Weekday, and Month fields for time-based analysis
- Filled 5,400 blank `Department Referral` values (59% of rows) with an explicit `Not Referred` category instead of dropping them
- Left `Patient Satisfaction Score` blank where unsurveyed (73% of rows) rather than imputing a misleading average, and added a `Survey Completed` flag
- Bucketed `Patient Age` into Pediatric / Young Adult / Adult / Senior bands and wait time into 15-minute bands for cleaner visuals
- Converted the case manager flag from 0/1 to readable Yes/No

##  Data Model

- Star schema: one fact table (`HospitalER`) + one standalone `DateTable` dimension marked for time intelligence
- Relationship: `DateTable[Date]` → `HospitalER[Admission Date]` (one-to-many, single direction)
- All DAX measures centralized in a dedicated `_Measures` table for a clean model

##  DAX Measures

Grouped into five families — see [`DAX_Measures.txt`](./DAX_Measures.txt) for full formulas:
- Volume & admission — Total Patients, Admission Rate
- Wait time — Avg/Median Wait, % Long Waits (>45 min)
- Satisfaction — Avg Score, Survey Response Rate (always shown alongside satisfaction to avoid misleading readers)
- Case management — CM Assignment Rate
- Time intelligence — Month-over-month patient volume and wait time change

##  Report Pages

| Page | Focus |
|---|---|
| Executive Overview | KPI cards, monthly volume trend, admission split |
| Operational Deep-Dive | Wait time by department, referral volume, hour × weekday heatmap |
| Demographics & Equity | Wait time and satisfaction by race, gender, and age band |
| Satisfaction Analysis | Wait time vs. satisfaction correlation, response rate context |

##  Repository Structure

├── Hospital_ER_Data_Cleaned.xlsx     # Cleaned, enriched fact table
├── DateTable.xlsx                     # Date dimension for time intelligence
├── DAX_Measures.txt                   # All DAX formulas, grouped by category
├── Hospital_ER_PowerBI_Build_Spec.docx # Full step-by-step build documentation
└── README.md

##  How to Reproduce

1. Open Power BI Desktop and import `Hospital_ER_Data_Cleaned.xlsx` and `DateTable.xlsx`
2. Relate `DateTable[Date]` to `HospitalER[Admission Date]`, and mark `DateTable` as the official Date Table
3. Create a `_Measures` table and paste in the formulas from `DAX_Measures.txt`
4. Build the four report pages per the structure above
5. Apply slicers (date range, department, gender, race, admission flag) for interactivity

Full details in [`Hospital_ER_PowerBI_Build_Spec.docx`](./Hospital_ER_PowerBI_Build_Spec.docx).

## 👤 Author

*Cynthia Akoth*

(https://github.com/santiakoth-hash)
