# 📊 Recruitment Pipeline Performance Dashboard
Power BI | Data Analytics | Recruitment Analytics

![Dashboard Page 1](/Images/Dashboard.png)


## 🧩 Project Summary
An interactive Power BI dashboard that analyzes recruitment pipeline performance, focusing on conversion rates, placements, recruiter performance, and salary insights.  
The dashboard is designed for management-level decision making and supports drill-through analysis by job category and time.

---

## 🎯 Business Questions Answered
- How large is the recruitment pipeline and how efficient is it?
- Where do candidates drop off in the hiring process?
- Which job categories and recruiters drive the most placements?
- How do salaries differ across job categories?
- Are interview and placement targets being met per month?

---

## 🧼 Power Query (Data Preparation)
Power Query was used to clean, transform, and prepare the data before modeling.

- Removing nulls and inconsistencies
- Standardizing data types
- Renaming columns for clarity
- Creating calculated columns
- Merging and shaping tables into a star schema
- Building a Date dimension for time-based analysis



---

## 📈 Visuals & Reporting
- KPI Cards (Pipeline size, Interview %, Placement %)
- Funnel Chart (Candidate drop-off by stage)
- Bar Charts (Placements by job category & recruiter)
- Column Chart (Average monthly salary per job category)
- Target vs Actual KPI visuals
- Drill-through detail pages per job category
- Slicers for month and sales representative

### 🔍 Drill-Through Pages
The report includes dedicated drill-through pages that allow users to analyze performance at a more granular level.

- Drill-through by **Job Category**
- Monthly interviews vs targets
- Monthly placements vs targets
- Candidate distribution by age group
- Placements by experience level

![Dashboard Page 2](/Images/Dashboardp2.png)

This enables focused analysis without cluttering the main dashboard.

---

## 🧮 DAX & Calculations
- Conversion rate measures (Interviewed %, Placement %)
- Target vs actual performance logic
- Monthly aggregations using a Date dimension
- KPI calculations with conditional formatting
- Percentage-based performance indicators

---

## 🗂 Data Model
- Star schema design ⭐
- Fact table: Recruitment Pipeline
- Dimension tables:
  - Date
  - Job
  - Candidate
  - Status
  - Sales Representative

Optimized for filtering, drill-through, and time intelligence.

---

## 🛠 Power BI Skills Demonstrated
- Power Query (ETL & data transformation)
- Data modeling & relationships
- DAX measures and KPIs
- Drill-through & filtering
- Funnel analysis
- Target tracking
- Executive dashboard design
- Data storytelling

---

## 🚀 Outcome
This dashboard enables stakeholders to identify bottlenecks in the recruitment pipeline, evaluate recruiter performance, and optimize hiring decisions using data-driven insights.