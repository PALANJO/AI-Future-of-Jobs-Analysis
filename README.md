# AI and the Future of Jobs Analysis

Power BI + Python Dashboard Project | 10 Job Titles | AI Adoption, Automation Risk & Salary Insights

## 📚 Table of Contents

- [Project Overview](#project-overview)
- [Tools & Technologies](#tools--technologies)
- [Python for Data Cleaning & Pre-Processing](#python-for-data-cleaning--pre-processing)
- [Dataset Breakdown](#dataset-breakdown)
- [Data Transformation](#data-transformation)
- [Power BI Dashboard](#power-bi-dashboard)
- [Insights & Findings](#insights--findings)
- [Recommendations](#recommendations)
- [Future Work](#future-work)

## Project Overview

This project explores 500 job records to study how AI adoption, automation risk, salary and job growth vary across roles and industries, using Python for analysis and Power BI for the dashboard.

The goal is to extract insights into:

- Average salaries
- AI adoption and automation risk
- Job growth outlook
- Required skills

Across 10 job titles, 10 industries and 10 cities.

## Tools & Technologies

- Python (pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook
- Microsoft Power BI (dashboard creation)
- Power Query (loading data into Power BI)
- DAX (measures and KPIs)

## Python for Data Cleaning & Pre-Processing

- Checked for missing values and duplicates (none found)
- Standardized column names to lowercase with underscores
- Explored the data with summary statistics and charts
- Exported the cleaned data as `Jobs_Cleaned.csv`

The full steps are in `job.ipynb`.

## Dataset Breakdown

The dataset used for this analysis includes:

- Job title
- Industry
- Company size (Small, Medium, Large)
- Location
- AI adoption level (Low, Medium, High)
- Automation risk (Low, Medium, High)
- Required skill
- Annual salary (currency not stated)
- Job type (Remote, Full Time)
- Job growth (Growth, Stable, Decline)

## Data Transformation

Power Query loads the CSV and sets the data types. DAX measures calculate the KPIs.

Job count

```DAX
JOB COUNT = COUNTROWS(Jobs_Cleaned)
```

Average salary

```DAX
Average salary = AVERAGE(Jobs_Cleaned[annual_salary])
```

High automation risk percentage

```DAX
High Risk % = DIVIDE(CALCULATE(Jobs_Cleaned[JOB COUNT], Jobs_Cleaned[automation_risk] = "High"), Jobs_Cleaned[JOB COUNT])
```

High AI adoption percentage

```DAX
High AI adoption jobs = DIVIDE(CALCULATE(COUNTROWS(Jobs_Cleaned), Jobs_Cleaned[ai_adoption_level] = "High"), COUNTROWS(Jobs_Cleaned))
```

Job growth percentage

```DAX
Growth % = DIVIDE(CALCULATE(Jobs_Cleaned[JOB COUNT], Jobs_Cleaned[job_growth] = "Growth"), [JOB COUNT])
```

Remote job percentage

```DAX
Remote % = DIVIDE(CALCULATE(Jobs_Cleaned[JOB COUNT], Jobs_Cleaned[job_type] = "Remote"), [JOB COUNT])
```

## Power BI Dashboard

The dashboard, *Evolution of Tech and Ai Adoption*, features:

- Cards: Job Count, High Risk %, High AI Adoption %, Growth %
- Most In-Demand Skills
- Skills Linked to Job Growth
- AI Adoption Across Industries
- Jobs at Risk of Automation
- Filters: job type, industry, job title, location, company size

To open it, load `ABRA4.pbit` in Power BI Desktop and point the data source to your copy of `Jobs_Cleaned.csv`.

<!-- Add your dashboard screenshot: drag the image into this spot in GitHub's editor -->

## Insights & Findings

- About a third of records (33.8%) have high automation risk, and 29.4% show high AI adoption.
- Operations Manager has the highest average salary (96,937) and Software Engineer the lowest (84,491).
- Transportation has the highest share of high-risk records (48.7%).
- Healthcare has the highest share of high AI adoption (40.5%).
- Machine Learning has the highest share of records marked Growth (46.2%).
- Project Management and Python are the most listed skills (60 records each).

These differences come from small groups and are weak evidence. The data source is not documented and the data may be synthetic.

## Recommendations

1. 🔍 **Verify the data source**
Confirm where the data came from and how risk and adoption were rated.

2. 📊 **Fix the job growth visual**
"Skills Linked to Job Growth" currently counts all records. Break it down by `job_growth`.

3. 🎓 **Pilot upskilling**
Test training in Machine Learning and UX/UI Design on a small scale and measure results.

4. ⚠️ **Review exposed roles**
Look closely at the 55 records that combine high automation risk with declining growth.

